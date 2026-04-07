# Go Web App — Boilerplate & Reference Architecture

> This document describes architectural and implementation patterns for Go web applications
> on the following stack. It serves as a template for new projects.
>
> **Stack:** Go + Gin + GORM + Zerolog + Viper + Go HTML Templates + Bootstrap

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Dependencies](#dependencies)
3. [Entry Point (main.go)](#entry-point)
4. [Configuration](#configuration)
5. [Logging](#logging)
6. [Database Layer](#database-layer)
7. [Models](#models)
8. [Router & Middleware](#router--middleware)
9. [API Handlers](#api-handlers)
10. [Frontend Handlers](#frontend-handlers)
11. [Template Engine](#template-engine)
12. [Error Handling](#error-handling)
13. [Authentication](#authentication)
14. [Background Processes](#background-processes)
15. [Database Migrations](#database-migrations)
16. [Design Principles](#design-principles)
17. [Checklist for New Projects](#checklist-for-new-projects)

---

## Project Structure

```
app/
├── cmd/
│   └── server/
│       └── main.go                  # Entry point
├── api/
│   ├── auth/                        # Login, Signup, Logout
│   ├── onboarding/                  # Setup flow (first start, optional)
│   ├── common/                      # Shared API utilities (response helpers)
│   └── v1/                          # Versioned REST endpoints
│       ├── <resource>.go            # One handler file per resource
│       └── <resource>_test.go
├── controllers/
│   └── database/
│       ├── databasecontroller.go    # All DB operations (implementation)
│       ├── database_interface.go    # Interface definition
│       └── engine.go                # DB connection setup
├── models/
│   ├── authentication/              # User struct, Login DTO, Signup DTO
│   ├── configuration/               # Config structs + Validate() methods
│   ├── database/                    # GORM models (one file per entity)
│   ├── api/                         # Request/Response DTOs per resource
│   └── external/                    # Models for external APIs (optional)
├── router/
│   ├── router.go                    # Route definitions
│   └── middleware.go                # Logging, Auth, Injection middleware
├── templates/
│   ├── template.go                  # Template engine setup (embed.FS + cache)
│   ├── web/
│   │   ├── layout/
│   │   │   ├── base.tmpl            # Main layout (Nav, Footer, Scripts)
│   │   │   └── baseAuth.tmpl        # Layout for login/register pages
│   │   ├── pages/                   # One .tmpl per page
│   │   └── partials/                # Reusable snippets
│   └── notification/                # Email templates (optional)
├── web/
│   └── frontend.go                  # Frontend page handlers
├── migrations/
│   └── migrations.go                # Explicit, versioned DB migrations
├── logging/
│   └── logging.go                   # Zerolog-GORM adapter
├── errors/
│   └── errors.go                    # App-specific error types as constants
├── assets/                          # Static files (CSS, JS, Icons) via embed
├── go.mod
├── go.sum
└── config.yaml                      # Mounted as a volume (never in Git)
```

---

## Dependencies

```go
// go.mod — core dependencies
module github.com/<organisation>/<appname>

go 1.25

require (
    github.com/gin-gonic/gin          // Web framework + router
    github.com/gin-contrib/cors       // CORS middleware
    github.com/appleboy/gin-jwt/v2    // JWT middleware (login + token validation)
    gorm.io/gorm                      // ORM
    gorm.io/driver/mysql              // MariaDB/MySQL driver
    gorm.io/driver/sqlite             // SQLite driver (development / single-user)
    github.com/rs/zerolog             // Structured logging
    github.com/spf13/viper            // Configuration (YAML + ENV override)
    golang.org/x/crypto               // bcrypt for password hashing
    gopkg.in/mail.v2                  // Email sending (optional)
)
```

---

## Entry Point

```go
// cmd/server/main.go
// Fixed initialization order: Config → Log → DB → Migrate → Templates → Server

import (
    "fmt"
    "github.com/<organisation>/<appname>/controllers/database"
    "github.com/<organisation>/<appname>/migrations"
    "github.com/<organisation>/<appname>/router"
    "github.com/<organisation>/<appname>/templates"
)

func main() {
    // 1. Load and validate configuration (aborts on invalid config)
    cfg := setupConfig()

    // 2. Initialize logger — must be ready before any other component
    log := setupLogging(cfg)

    // 3. Establish database connection (engine from config: mariadb | sqlite)
    db := setupDatabase(cfg, log)

    // 4. Run breaking migrations — before server start, blocking
    migrations.RunBreakingMigrations(log, db)

    // 5. Build template cache (embed.FS → map[string]*template.Template)
    templateCache := templates.NewTemplateCache()

    // 6. Initialize controller (dependency injection)
    dbController := database.NewDatabaseController(db, log)

    // 7. Optional: start background services (e.g., notifications, cleanup)
    // bgController := controllers.NewBackgroundController(cfg, dbController, log)
    // go bgController.Run()

    // 8. Start HTTP server
    r := router.New(cfg, log, dbController, templateCache)
    r.Run(fmt.Sprintf(":%d", cfg.Server.Port))
}
```

---

## Configuration

```go
// models/configuration/configuration.go
// Hierarchical structs — each section has its own Validate() method

import (
    "errors"
    "github.com/spf13/viper"
    "strings"
)

type AppConfiguration struct {
    Database DatabaseConfiguration
    Server   ServerConfiguration
    Logging  LoggingConfiguration
    // additional sections depending on the app
}

type ServerConfiguration struct {
    Port           int
    BaseURL        string
    Authentication AuthConfiguration
    CORS           CORSConfiguration
}

type AuthConfiguration struct {
    TokenPassword string
    TokenLifetime int // hours
}

type DatabaseConfiguration struct {
    Engine  string // "mariadb" | "sqlite"
    SQLite  SQLiteConfiguration
    MariaDB MariaDBConfiguration
}

// Each section validates itself
func (c *DatabaseConfiguration) Validate() error {
    if c.Engine != "mariadb" && c.Engine != "sqlite" {
        return errors.New("database.engine must be 'mariadb' or 'sqlite'")
    }
    return nil
}

func (c *AppConfiguration) Validate() error {
    if err := c.Database.Validate(); err != nil { return err }
    if err := c.Server.Validate(); err != nil { return err }
    return nil
}
```

```go
// Loading in cmd/server/main.go
func setupConfig() *AppConfiguration {
    viper.SetConfigName("config")
    viper.SetConfigType("yaml")
    viper.AddConfigPath("/data")  // Production (Docker Volume)
    viper.AddConfigPath(".")      // Development

    // ENV override: APP_DATABASE_ENGINE overrides database.engine
    viper.SetEnvPrefix("APP")
    viper.AutomaticEnv()
    viper.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))

    viper.ReadInConfig()

    var cfg AppConfiguration
    viper.Unmarshal(&cfg)

    if err := cfg.Validate(); err != nil {
        // Logger not yet available → fmt.Fprintf + os.Exit
        fmt.Fprintf(os.Stderr, "invalid configuration: %v\n", err)
        os.Exit(1)
    }
    return &cfg
}
```

```yaml
# config.yaml — Template (never check in passwords, override via ENV)
server:
  port: 8080
  base_url: "http://localhost:8080"
  authentication:
    token_password: "change-me-in-production"  # ENV: APP_SERVER_AUTHENTICATION_TOKENPASSWORD
    token_lifetime: 24  # hours

database:
  engine: sqlite           # mariadb | sqlite
  sqlite:
    filepath: /data/app.db
  mariadb:
    host: db
    port: 3306
    name: appdb
    user: appuser
    password: ""           # ENV: APP_DATABASE_MARIADB_PASSWORD

logging:
  file: ""  # empty = stdout
```

---

## Logging

```go
// logging/logging.go
// Zerolog adapter for GORM — forwards all SQL queries structured to Zerolog

import (
    "context"
    "time"
    "github.com/rs/zerolog"
    gormlogger "gorm.io/gorm/logger"
)

type ZerologAdapter struct {
    logger zerolog.Logger
    level  gormlogger.LogLevel
}

func NewZerologAdapter(logger zerolog.Logger) *ZerologAdapter {
    return &ZerologAdapter{
        logger: logger.With().Str("component", "gorm").Logger(),
        level:  gormlogger.Info,
    }
}

// Implements gorm/logger.Interface
func (z *ZerologAdapter) LogMode(level gormlogger.LogLevel) gormlogger.Interface {
    z.level = level
    return z
}
func (z *ZerologAdapter) Info(ctx context.Context, msg string, args ...interface{}) {
    z.logger.Info().Msgf(msg, args...)
}
func (z *ZerologAdapter) Warn(ctx context.Context, msg string, args ...interface{}) {
    z.logger.Warn().Msgf(msg, args...)
}
func (z *ZerologAdapter) Error(ctx context.Context, msg string, args ...interface{}) {
    z.logger.Error().Msgf(msg, args...)
}
func (z *ZerologAdapter) Trace(ctx context.Context, begin time.Time, fc func() (string, int64), err error) {
    sql, rows := fc()
    z.logger.Trace().
        Str("sql", sql).
        Int64("rows", rows).
        Dur("elapsed", time.Since(begin)).
        Err(err).
        Msg("[GORM]")
}
```

```go
// Initialization in cmd/server/main.go
func setupLogging(cfg *AppConfiguration) zerolog.Logger {
    zerolog.TimeFieldFormat = zerolog.TimeFormatUnix

    var output io.Writer = zerolog.ConsoleWriter{Out: os.Stdout}
    if cfg.Logging.File != "" {
        f, _ := os.OpenFile(cfg.Logging.File, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
        output = f
    }

    return zerolog.New(output).With().Timestamp().Logger()
}
```

---

## Database Layer

### Packages & Files

```
controllers/database/
├── database_interface.go   // Interface — all DB operations as a contract
├── databasecontroller.go   // Implementation with gorm.DB
└── engine.go               // Connection setup, AutoMigrate, engine switch
```

### Interface Definition

```go
// controllers/database/database_interface.go
// All DB access behind an interface → handlers are testable, DB is replaceable

import (
    "github.com/<organisation>/<appname>/models/authentication"
    // dbmodels "github.com/<organisation>/<appname>/models/database"
)

type DatabaseControllerInterface interface {
    // --- Authentication (always present) ---
    GetUserByID(id uint) (*authentication.User, error)
    GetUserByUsername(username string) (*authentication.User, error)
    CreateUser(user *authentication.User) error

    // --- CRUD per resource (schema, adapt to app) ---
    // GetResourceByID(id uint, ownerID uint) (*dbmodels.Resource, error)
    // GetResourcesByOwner(ownerID uint) ([]dbmodels.Resource, error)
    // CreateResource(r *dbmodels.Resource) error
    // UpdateResource(r *dbmodels.Resource) error
    // DeleteResource(id uint, ownerID uint) error

    // --- Background processes (optional) ---
    // GetResourcesPendingAction() ([]dbmodels.Resource, error)
    // SetResourceProcessed(id uint) error
}
```

### Controller Struct & Constructor

```go
// controllers/database/databasecontroller.go

import (
    "github.com/rs/zerolog"
    "gorm.io/gorm"
    "github.com/<organisation>/<appname>/models/authentication"
)

type DatabaseController struct {
    db  *gorm.DB
    log zerolog.Logger
}

func NewDatabaseController(db *gorm.DB, log zerolog.Logger) *DatabaseController {
    return &DatabaseController{db: db, log: log}
}

// Pattern for each CRUD method:
// - ownerID as second parameter for tenant isolation
// - errors.Is(result.Error, gorm.ErrRecordNotFound) for 404 differentiation
// - Soft delete automatic if gorm.DeletedAt is present in the model

func (c *DatabaseController) GetUserByID(id uint) (*authentication.User, error) {
    var user authentication.User
    if err := c.db.First(&user, id).Error; err != nil {
        return nil, err
    }
    return &user, nil
}

// Example with owner scope:
// func (c *DatabaseController) GetResourceByID(id uint, ownerID uint) (*dbmodels.Resource, error) {
//     var r dbmodels.Resource
//     if err := c.db.Where("id = ? AND owner_id = ?", id, ownerID).First(&r).Error; err != nil {
//         return nil, err
//     }
//     return &r, nil
// }

// Soft Delete (gorm.DeletedAt in model → GORM filters automatically):
// func (c *DatabaseController) DeleteResource(id uint, ownerID uint) error {
//     return c.db.Where("id = ? AND owner_id = ?", id, ownerID).Delete(&dbmodels.Resource{}).Error
// }
```

### DB Connection Setup

```go
// controllers/database/engine.go

import (
    "fmt"
    "github.com/rs/zerolog"
    "gorm.io/driver/mysql"
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
    "github.com/<organisation>/<appname>/logging"
    "github.com/<organisation>/<appname>/models/authentication"
    // dbmodels "github.com/<organisation>/<appname>/models/database"
)

func setupDatabase(cfg *AppConfiguration, log zerolog.Logger) *gorm.DB {
    gormCfg := &gorm.Config{Logger: logging.NewZerologAdapter(log)}

    var (db *gorm.DB; err error)
    switch cfg.Database.Engine {
    case "mariadb":
        dsn := fmt.Sprintf("%s:%s@tcp(%s:%d)/%s?charset=utf8mb4&parseTime=True",
            cfg.Database.MariaDB.User, cfg.Database.MariaDB.Password,
            cfg.Database.MariaDB.Host, cfg.Database.MariaDB.Port,
            cfg.Database.MariaDB.Name,
        )
        db, err = gorm.Open(mysql.Open(dsn), gormCfg)
    case "sqlite":
        db, err = gorm.Open(sqlite.Open(cfg.Database.SQLite.Filepath), gormCfg)
    }
    if err != nil {
        log.Fatal().Err(err).Msg("Failed to connect to database")
    }

    // AutoMigrate: register all GORM models here
    db.AutoMigrate(
        &authentication.User{},
        // &dbmodels.Resource{},
    )
    return db
}
```

---

## Models

### GORM Model Pattern

```go
// models/database/<resource>.go
// One file per entity

import (
    "gorm.io/gorm"  // provides gorm.Model: ID, CreatedAt, UpdatedAt, DeletedAt
)

type Resource struct {
    gorm.Model
    // --- App-specific fields ---
    // Name    string `gorm:"not null"`
    // OwnerID uint   `gorm:"not null;index"`  // Tenant isolation, always indexed
    // Owner   Owner  `gorm:"foreignKey:OwnerID"`
    // Relations: BelongsTo via foreignKey tag, HasMany via slice
}
```

### DTO Pattern

```go
// models/api/<resource>.go
// DTOs decouple API contract from DB model

import "time"

// POST — only mandatory fields, no IDs, no internal fields
type ResourceCreateDTO struct {
    // Name string `json:"name" binding:"required"`
}

// PATCH — all fields optional (Pointer: nil = do not change)
type ResourceUpdateDTO struct {
    // Name      *string    `json:"name"`
    // StartAt   *time.Time `json:"start_at"`
}
```

### User Model

```go
// models/authentication/user.go
// Always present — basis for JWT authentication

import (
    "gorm.io/gorm"
    apperrors "github.com/<organisation>/<appname>/errors"
)

type User struct {
    gorm.Model
    Username    string `gorm:"uniqueIndex;not null"`
    MailAddress string `gorm:"uniqueIndex;not null"`
    Password    string `gorm:"not null"`  // bcrypt hash — never store plaintext
}

// Validation directly on the model — returns typed errors from errors/errors.go
func (u *User) IsValid() error {
    if len(u.Username) < 3 {
        return apperrors.ErrUsernameTooShort
    }
    // net/mail.ParseAddress for email validation
    return nil
}

// DTOs for Auth endpoints
type LoginDTO struct {
    Username string `json:"username" binding:"required"`
    Password string `json:"password" binding:"required"`
}

type SignupDTO struct {
    Username    string `json:"username"     binding:"required"`
    MailAddress string `json:"mail_address" binding:"required"`
    Password    string `json:"password"     binding:"required,min=8"`
}
```

---

## Router & Middleware

```go
// router/router.go

import (
    "net/http"
    "github.com/gin-gonic/gin"
    "github.com/rs/zerolog"
    "html/template"
    "github.com/<organisation>/<appname>/api/auth"
    v1 "github.com/<organisation>/<appname>/api/v1"
    "github.com/<organisation>/<appname>/assets"
    "github.com/<organisation>/<appname>/controllers/database"
    "github.com/<organisation>/<appname>/router/middleware"
    "github.com/<organisation>/<appname>/web"
)

func New(
    cfg *config.AppConfiguration,
    log zerolog.Logger,
    db database.DatabaseControllerInterface,
    templateCache map[string]*template.Template,
) *gin.Engine {

    if cfg.Server.IsProduction() {
        gin.SetMode(gin.ReleaseMode)
    }

    r := gin.New()

    // --- Global Middleware (note the order) ---
    r.Use(middleware.ZerologMiddleware(log))   // Request logging
    r.Use(middleware.CORSMiddleware(cfg))      // CORS headers
    r.Use(middleware.InjectDependencies(log, db)) // Logger + DB in Context

    // Static assets (embedded via embed.FS)
    r.StaticFS("/assets", http.FS(assets.Files))

    // Health check (no auth required)
    r.GET("/health", func(ctx *gin.Context) { ctx.Status(http.StatusOK) })

    // --- Public Auth Routes ---
    authGroup := r.Group("/api/auth")
    {
        authGroup.POST("/login", auth.Login(cfg))
        authGroup.POST("/signup", auth.Signup(cfg))
    }

    // --- Protected API Routes (JWT token in Authorization header) ---
    jwtMiddleware := middleware.NewJWTMiddleware(cfg)
    apiGroup := r.Group("/api/v1")
    apiGroup.Use(jwtMiddleware.MiddlewareFunc())
    apiGroup.Use(middleware.AuthorizeUser(db))  // Load user from DB, set in Context
    {
        // Routes depending on app:
        // apiGroup.GET("/resources",      v1.GetResources)
        // apiGroup.GET("/resources/:id",  v1.GetResource)
        // apiGroup.POST("/resources",     v1.CreateResource)
        // apiGroup.PATCH("/resources/:id", v1.UpdateResource)
        // apiGroup.DELETE("/resources/:id", v1.DeleteResource)
        _ = v1.GetResources // Placeholder
    }

    // --- Frontend Routes (JWT via Cookie) ---
    frontend := web.NewFrontend(templateCache)
    webJWT := middleware.NewJWTMiddlewareForFrontend(cfg)
    webGroup := r.Group("/")
    webGroup.Use(webJWT.MiddlewareFunc())
    {
        webGroup.GET("/", frontend.Root)
        // webGroup.GET("/resources", frontend.Resources)
        webGroup.GET("/settings", frontend.Settings)
    }

    return r
}
```

```go
// router/middleware.go

import (
    "time"
    "github.com/gin-gonic/gin"
    "github.com/rs/zerolog"
    "github.com/<organisation>/<appname>/controllers/database"
)

// Request logging with Zerolog
func ZerologMiddleware(log zerolog.Logger) gin.HandlerFunc {
    return func(ctx *gin.Context) {
        start := time.Now()
        ctx.Next()
        log.Info().
            Str("method", ctx.Request.Method).
            Str("path", ctx.Request.URL.Path).
            Int("status", ctx.Writer.Status()).
            Dur("latency", time.Since(start)).
            Str("ip", ctx.ClientIP()).
            Msg("request")
    }
}

// Dependency Injection — insert Logger and DB into each Request Context
func InjectDependencies(log zerolog.Logger, db database.DatabaseControllerInterface) gin.HandlerFunc {
    return func(ctx *gin.Context) {
        ctx.Set("logger", log)
        ctx.Set("db", db)
        ctx.Next()
    }
}

// Helper functions to read from Context — use in all handlers
func GetLogger(ctx *gin.Context) zerolog.Logger {
    return ctx.MustGet("logger").(zerolog.Logger)
}

func GetDB(ctx *gin.Context) database.DatabaseControllerInterface {
    return ctx.MustGet("db").(database.DatabaseControllerInterface)
}

// AuthorizeUser loads the authenticated user from the DB and puts them into the Context.
// Enables handler-internal scoping without repeated DB calls.
func AuthorizeUser(db database.DatabaseControllerInterface) gin.HandlerFunc {
    return func(ctx *gin.Context) {
        claims := jwt.ExtractClaims(ctx)
        userID := uint(claims["id"].(float64))
        user, err := db.GetUserByID(userID)
        if err != nil {
            ctx.AbortWithStatusJSON(http.StatusUnauthorized, common.ErrorResponse("unauthorized"))
            return
        }
        ctx.Set("currentUser", user)
        ctx.Next()
    }
}
```

---

## API Handlers

```go
// api/v1/<resource>.go
// Standard pattern: Logger + DB from Context, read claims, validate, respond

import (
    "net/http"
    "github.com/gin-gonic/gin"
    jwt "github.com/appleboy/gin-jwt/v2"
    "github.com/<organisation>/<appname>/api/common"
    "github.com/<organisation>/<appname>/models/api"
    dbmodels "github.com/<organisation>/<appname>/models/database"
    "github.com/<organisation>/<appname>/router/middleware"
    apperrors "github.com/<organisation>/<appname>/errors"
    "errors"
)

func GetResources(ctx *gin.Context) {
    log := middleware.GetLogger(ctx)
    db := middleware.GetDB(ctx)

    // User was loaded by AuthorizeUser middleware
    user := ctx.MustGet("currentUser").(*authmodels.User)

    resources, err := db.GetResourcesByOwner(user.ID)
    if err != nil {
        log.Error().Err(err).Msg("Failed to get resources")
        ctx.JSON(http.StatusInternalServerError, common.ErrorResponse("Failed to fetch resources"))
        return
    }

    ctx.JSON(http.StatusOK, common.SuccessResponse(resources))
}

func CreateResource(ctx *gin.Context) {
    log := middleware.GetLogger(ctx)
    db := middleware.GetDB(ctx)
    user := ctx.MustGet("currentUser").(*authmodels.User)

    var input apimodels.ResourceCreateDTO
    if err := ctx.ShouldBindJSON(&input); err != nil {
        ctx.JSON(http.StatusBadRequest, common.ErrorResponse(err.Error()))
        return
    }

    resource := &dbmodels.Resource{
        // fill fields from input + set OwnerID
        // OwnerID: user.ID,
    }

    if err := db.CreateResource(resource); err != nil {
        log.Error().Err(err).Msg("Failed to create resource")
        ctx.JSON(http.StatusInternalServerError, common.ErrorResponse("Failed to create resource"))
        return
    }

    ctx.JSON(http.StatusCreated, common.SuccessResponse(resource))
}

func GetResource(ctx *gin.Context) {
    log := middleware.GetLogger(ctx)
    db := middleware.GetDB(ctx)
    user := ctx.MustGet("currentUser").(*authmodels.User)

    id := parseUintParam(ctx, "id") // Helper function, returns 0 on error

    resource, err := db.GetResourceByID(id, user.ID)
    if err != nil {
        if errors.Is(err, gorm.ErrRecordNotFound) {
            ctx.JSON(http.StatusNotFound, common.ErrorResponse("not found"))
        } else {
            log.Error().Err(err).Msg("Failed to get resource")
            ctx.JSON(http.StatusInternalServerError, common.ErrorResponse("internal error"))
        }
        return
    }

    ctx.JSON(http.StatusOK, common.SuccessResponse(resource))
}
```

```go
// api/common/response.go
// Unified response wrapper for all endpoints

type APIResponse struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data,omitempty"`
    Error   string      `json:"error,omitempty"`
}

func SuccessResponse(data interface{}) APIResponse {
    return APIResponse{Success: true, Data: data}
}

func ErrorResponse(message string) APIResponse {
    return APIResponse{Success: false, Error: message}
}
```

---

## Frontend Handlers

```go
// web/frontend.go
// Renders HTML pages via template cache

import (
    "html/template"
    "net/http"
    "github.com/gin-gonic/gin"
    jwt "github.com/appleboy/gin-jwt/v2"
    "github.com/<organisation>/<appname>/router/middleware"
    "github.com/<organisation>/<appname>/templates"
)

type Frontend struct {
    TemplateCache map[string]*template.Template
}

func NewFrontend(cache map[string]*template.Template) *Frontend {
    return &Frontend{TemplateCache: cache}
}

// Pattern for each frontend handler:
// 1. Load user + data
// 2. Assemble gin.H as data map
// 3. Call templates.Render()

func (f *Frontend) Root(ctx *gin.Context) {
    user := ctx.MustGet("currentUser").(*authmodels.User)

    data := gin.H{
        "Title": "Dashboard",
        "User":  user,
        // additional data as needed
    }

    templates.Render(ctx, f.TemplateCache, http.StatusOK, "base", "index", data)
}

// func (f *Frontend) Resources(ctx *gin.Context) {
//     user := ctx.MustGet("currentUser").(*authmodels.User)
//     db := middleware.GetDB(ctx)
//     resources, _ := db.GetResourcesByOwner(user.ID)
//     data := gin.H{"Title": "...", "User": user, "Resources": resources}
//     templates.Render(ctx, f.TemplateCache, http.StatusOK, "base", "resources", data)
// }
```

---

## Template Engine

```go
// templates/template.go

import (
    "embed"
    "html/template"
    "io/fs"
    "net/http"
    "path/filepath"
    "github.com/gin-gonic/gin"
)

//go:embed web notification
var TemplateFiles embed.FS

// templateFunctions: register app-specific functions here
var templateFunctions = template.FuncMap{
    "humanDate":     humanDate,      // time.Time → "02.01.2006"
    "humanDateTime": humanDateTime,  // time.Time → "02.01.2006 15:04"
    "add":           func(a, b int) int { return a + b },
    // additional functions as needed
}

func NewTemplateCache() map[string]*template.Template {
    cache := map[string]*template.Template{}

    // Page templates: base.tmpl + all partials + respective page
    pages, _ := fs.Glob(TemplateFiles, "web/pages/*.tmpl")
    for _, page := range pages {
        name := filepath.Base(page)
        ts := template.Must(
            template.New(name).Funcs(templateFunctions).ParseFS(TemplateFiles,
                "web/layout/base.tmpl",
                "web/partials/*.tmpl",
                page,
            ),
        )
        cache[name] = ts
    }

    // Auth pages with their own slim layout
    authPages, _ := fs.Glob(TemplateFiles, "web/auth/*.tmpl")
    for _, page := range authPages {
        name := filepath.Base(page)
        ts := template.Must(
            template.New(name).Funcs(templateFunctions).ParseFS(TemplateFiles,
                "web/layout/baseAuth.tmpl",
                page,
            ),
        )
        cache[name] = ts
    }

    return cache
}

// Render — central call for all frontend handlers
func Render(ctx *gin.Context, cache map[string]*template.Template, status int, layout, page string, data interface{}) {
    tmpl, ok := cache[page+".tmpl"]
    if !ok {
        ctx.AbortWithStatus(http.StatusInternalServerError)
        return
    }
    ctx.Status(status)
    ctx.Header("Content-Type", "text/html; charset=utf-8")
    tmpl.ExecuteTemplate(ctx.Writer, layout+".tmpl", data)
}

func RenderError(ctx *gin.Context, cache map[string]*template.Template, code int, message string) {
    Render(ctx, cache, code, "base", "error", gin.H{"Error": message, "Code": code})
}
```

```html
<!-- templates/web/layout/base.tmpl -->
<!-- Main Layout: Nav, Content Block, Footer, JS -->
{{define "base.tmpl"}}
<!DOCTYPE html>
<html lang="en" data-bs-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{.Title}} — AppName</title>
    <link rel="stylesheet" href="/assets/css/app.css">
</head>
<body>
    {{template "nav.tmpl" .}}
    <main class="container-fluid py-4">
        {{template "content" .}}
    </main>
    {{template "footer.tmpl" .}}
    <script src="/assets/js/bootstrap.bundle.min.js"></script>
    {{block "scripts" .}}{{end}}
</body>
</html>
{{end}}
```

```html
<!-- templates/web/pages/<page>.tmpl -->
<!-- Each page defines only the "content" block -->
{{template "base.tmpl" .}}

{{define "content"}}
<div class="container">
    <h1>{{.Title}}</h1>
    {{range .Resources}}
    <div class="card mb-2">
        <div class="card-body">
            <!-- app-specific fields -->
        </div>
    </div>
    {{end}}
</div>
{{end}}
```

---

## Error Handling

```go
// errors/errors.go
// All app errors as typed constants — never return raw strings in handlers
// Usage: errors.Is(err, apperrors.ErrNotFound)

package apperrors

import "errors"

var (
    // Authentication
    ErrInvalidCredentials = errors.New("invalid username or password")
    ErrUsernameTooShort   = errors.New("username must be at least 3 characters")
    ErrInvalidMailAddress = errors.New("invalid email address")
    ErrPasswordTooShort   = errors.New("password must be at least 8 characters")
    ErrUserAlreadyExists  = errors.New("username or email already in use")

    // Resources (general)
    ErrNotFound           = errors.New("resource not found")
    ErrForbidden          = errors.New("access denied")
    ErrInvalidInput       = errors.New("invalid input")

    // Add app-specific errors here
)
```

---

## Authentication

```go
// api/auth/login.go
// Delegates login to the JWT middleware

import (
    "github.com/gin-gonic/gin"
    "github.com/<organisation>/<appname>/router/middleware"
)

func Login(cfg *config.AppConfiguration) gin.HandlerFunc {
    return middleware.NewJWTMiddleware(cfg).LoginHandler
}

func Signup(cfg *config.AppConfiguration) gin.HandlerFunc {
    return func(ctx *gin.Context) {
        // 1. Bind + validate input
        // 2. Hash password with bcrypt
        // 3. Create user in DB
        // 4. Return SuccessResponse
    }
}
```

```go
// router/middleware/auth.go
// JWT configuration — Authenticator, PayloadFunc, Unauthorized

import (
    "net/http"
    "strings"
    "time"
    jwt "github.com/appleboy/gin-jwt/v2"
    "github.com/gin-gonic/gin"
    "golang.org/x/crypto/bcrypt"
    "github.com/<organisation>/<appname>/api/common"
    authmodels "github.com/<organisation>/<appname>/models/authentication"
)

func NewJWTMiddleware(cfg *config.AppConfiguration) *jwt.GinJWTMiddleware {
    return jwt.New(&jwt.GinJWTMiddleware{
        Realm:      "app",
        Key:        []byte(cfg.Server.Authentication.TokenPassword),
        Timeout:    time.Duration(cfg.Server.Authentication.TokenLifetime) * time.Hour,
        MaxRefresh: time.Hour,

        // Check credentials → returns user object (passed to PayloadFunc)
        Authenticator: func(ctx *gin.Context) (interface{}, error) {
            var login authmodels.LoginDTO
            if err := ctx.ShouldBindJSON(&login); err != nil {
                return nil, jwt.ErrMissingLoginValues
            }
            db := GetDB(ctx)
            user, err := db.GetUserByUsername(login.Username)
            if err != nil {
                return nil, jwt.ErrFailedAuthentication
            }
            if err := bcrypt.CompareHashAndPassword([]byte(user.Password), []byte(login.Password)); err != nil {
                return nil, jwt.ErrFailedAuthentication
            }
            return user, nil
        },

        // Which data goes into the JWT token
        PayloadFunc: func(data interface{}) jwt.MapClaims {
            user := data.(*authmodels.User)
            return jwt.MapClaims{
                "id":       user.ID,
                "username": user.Username,
                // additional claims as needed
            }
        },

        // Unauthorized: API → JSON, Frontend → Redirect
        Unauthorized: func(ctx *gin.Context, code int, message string) {
            if strings.HasPrefix(ctx.Request.URL.Path, "/api/") {
                ctx.JSON(code, common.ErrorResponse(message))
            } else {
                ctx.Redirect(http.StatusFound, "/auth/login")
            }
        },
    })
}

// Separate middleware instance for frontend (token from cookie instead of header)
func NewJWTMiddlewareForFrontend(cfg *config.AppConfiguration) *jwt.GinJWTMiddleware {
    m := NewJWTMiddleware(cfg)
    m.TokenLookup = "cookie:token"
    return m
}
```

---

## Background Processes

```go
// controllers/<name>controller.go
// Goroutine with ticker — for periodic tasks (cleanup, notifications, sync)

import (
    "time"
    "github.com/rs/zerolog"
    "github.com/<organisation>/<appname>/controllers/database"
)

type BackgroundController struct {
    cfg *config.AppConfiguration
    db  database.DatabaseControllerInterface
    log zerolog.Logger
}

func NewBackgroundController(
    cfg *config.AppConfiguration,
    db database.DatabaseControllerInterface,
    log zerolog.Logger,
) *BackgroundController {
    return &BackgroundController{cfg: cfg, db: db, log: log}
}

// Run is started as a goroutine: go bgController.Run()
func (b *BackgroundController) Run() {
    b.log.Info().Msg("Background controller started")
    ticker := time.NewTicker(time.Duration(b.cfg.Background.IntervalSeconds) * time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            b.runTask()
            // additional tasks here
        }
    }
}

func (b *BackgroundController) runTask() {
    // Database query + processing
    // Log errors, do not return them (goroutine has no caller)
    resources, err := b.db.GetResourcesPendingAction()
    if err != nil {
        b.log.Error().Err(err).Msg("Background task: failed to fetch resources")
        return
    }
    for _, r := range resources {
        // processing...
        b.db.SetResourceProcessed(r.ID)
    }
}
```

---

## Database Migrations

```go
// migrations/migrations.go
// For breaking changes that GORM AutoMigrate does not cover (Rename, Drop, Transform)
// AutoMigrate in engine.go is sufficient for additive changes (new columns, new tables)

import (
    "github.com/rs/zerolog"
    "gorm.io/gorm"
)

// Called in main.go before server start
func RunBreakingMigrations(log zerolog.Logger, db *gorm.DB) {
    log.Info().Msg("Running database migrations")

    // Each function is idempotent (checks if migration was already performed)
    // exampleMigration(log, db)
}

// Pattern for a migration:
// func exampleMigration(log zerolog.Logger, db *gorm.DB) {
//     if db.Migrator().HasColumn(&dbmodels.Resource{}, "new_field") {
//         return // already migrated
//     }
//     if err := db.Migrator().AddColumn(&dbmodels.Resource{}, "new_field"); err != nil {
//         log.Fatal().Err(err).Msg("Migration failed: add new_field to resources")
//     }
//     log.Info().Msg("Migration completed: add new_field to resources")
// }
```

---

## Design Principles

| Principle | Implementation |
|---|---|
| **Dependency Injection** | Pass Logger + DB via Gin Context, never global |
| **Interface-based DB** | `DatabaseControllerInterface` → Handlers testable without real DB |
| **Owner Scoping** | Filter all DB queries by `owner_id` (tenant isolation) |
| **Soft Deletes** | `gorm.DeletedAt` in models → GORM filters automatically |
| **Early Validation** | Validate Config + Models before server start, abort on error |
| **Unified Responses** | Use `common.SuccessResponse()` / `common.ErrorResponse()` everywhere |
| **Template Embedding** | `//go:embed` → a single binary, no external files |
| **Errors as Constants** | `apperrors.ErrNotFound` instead of raw strings |
| **Structured Logging** | Zerolog with fields instead of `fmt.Printf` |
| **Config via ENV** | All config values overridable via ENV (Docker-friendly) |
| **DTO Separation** | DB model and API contract are separate structs |
| **Idempotent Migrations** | Each migration checks beforehand if it has already been performed |

---

## Checklist for New Projects

- [ ] `go mod init github.com/<organisation>/<appname>`
- [ ] Create `config.yaml` template (never check in real values)
- [ ] Define `AppConfiguration` with sections and `Validate()` methods
- [ ] Create GORM models (embed `gorm.Model`, owner scoping with index)
- [ ] Define `DatabaseControllerInterface`, then implement it
- [ ] Integrate `ZerologAdapter` for GORM (`logging/logging.go`)
- [ ] Build router with middleware layering (Logging → CORS → Inject → JWT → AuthorizeUser)
- [ ] Use `common.APIResponse` for all JSON responses
- [ ] Define error types in `errors/errors.go`
- [ ] Build template cache with `embed.FS` (`NewTemplateCache()`)
- [ ] Create `base.tmpl` + `baseAuth.tmpl`
- [ ] `/health` endpoint without auth + `HEALTHCHECK` in Dockerfile
- [ ] Call `RunBreakingMigrations()` in `main.go` before server start
- [ ] Implement background processes as goroutines with ticker (if needed)
- [ ] Create `CLAUDE.md` / `AGENTS.md` with app-specific conventions

---

*Stack boilerplate for Go + Gin + GORM + Zerolog + Viper*