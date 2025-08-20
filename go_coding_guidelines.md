# Go Coding Guidelines

> **Propósito**\
> Establecer una base de buenas prácticas —inspiradas principalmente en la [Google Go Style Guide](https://github.com/golang/go/wiki/CodeReviewComments) y complementadas con el *Uber Go Style Guide*— para escribir, documentar, testear y revisar código Go moderno. Ajusta o amplía estas reglas según los requisitos de tu proyecto.

---

## 1 — Versiones y Herramientas

|                     | Recomendación                                                                |
| ------------------- | ---------------------------------------------------------------------------- |
| **Versión mínima**  | Go 1.22 (módulos y genéricos estables)                                       |
| **Gestión módulos** | `go mod` con *Semantic Import Versioning*                                    |
| **Formateo**        | `gofmt -s` o `goimports`; *nunca* formatear manualmente                      |
| **Lint estático**   | `golangci-lint` (incluye `govet`, `staticcheck`, `errcheck`, `revive`, etc.) |
| **Cobertura**       | `go test -cover ./...` → objetivo ≥ 80 % branches                            |
| **CI básico**       | `go vet ./...  && go test -race -shuffle=on ./...  && golangci-lint run`     |

---

## 2 — Principios SOLID (versión Go)

| Principio           | Adaptación en Go                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **S**ingle Respons. | Paquetes pequeños y cohesivos; cada struct ofrece una responsabilidad clara.                                       |
| **O**pen/Closed     | Extiende comportamiento mediante composición e interfaces, no editando structs existentes.                         |
| **L**iskov          | Diseña interfaces pequeñas (≤ 3 métodos) para que las implementaciones puedan sustituirse sin romper invariantes.  |
| **I**nterface‑Seg.  | Expón varias interfaces estrechas en lugar de una gigante; importa interfaces, no structs.                         |
| **D**ependency Inv. | Inyecta dependencias por interfaz (constructor o *provider*); evita referenciar paquetes concretos en capas altas. |

---

## 3 — Nomenclatura

- **Inglés solamente** para nombres de paquetes, archivos, variables y comentarios.
- **Paquetes**: cortos, sin guiones ni mayúsculas (`httpclient`). Evita sufijos redundantes (`util`, `common`).
- **Archivos**: `snake_case.go` si el paquete tiene muchos; de lo contrario, agrupa por feature (`server.go`, `handler.go`).
- **Exportados**: `PascalCase`. El comentario previo debe empezar con el identificador exportado.
- **Variables**: `camelCase`. Parece ok usar acrónimos mayúscula completa (`HTTPClient`).
- **Constantes**: `PascalCase` si son exportadas, `camelCase` si no.
- **Errores sentinela**: prefijo `Err` (`var ErrNotFound = errors.New("not found")`).

> *Tip Google*: evitar **stutter** → `package cache` ya implica `cache.Cache`, mejor `cache.Store`.

---

## 4 — Estructura de Proyecto

```
myservice/
├── cmd/                 # Entrypoints (main packages)
│   └── myservice/
│       └── main.go
├── internal/            # Código privado al repo
│   ├── app/             # Lógica de negocio (casos de uso)
│   ├── domain/          # Entidades + interfaces repositorios
│   ├── infra/           # Implementaciones: DB, HTTP, MQ, etc.
│   └── platform/        # Observabilidad (zap, prometheus, opentelemetry)
├── pkg/                 # APIs públicas exportables (opcional)
├── api/                 # Protos, OpenAPI, GraphQL, etc.
└── test/                # Helpers de testing reutilizables
```

- `` impide que otros módulos importen código no soportado públicamente.
- Cada paquete debe poder compilarse y testearse de forma aislada.

---

## 5 — Documentación y Comentarios

- Usa **Godoc**: toda declaración exportada debe tener un comentario empezando con su nombre.
- Provee ejemplos ejecutables con la forma `func ExampleFoo() { … }`.
- Comentarios de línea: sólo para aclarar intenciones complejas; elimina ruido.

```go
// AddTax returns the gross amount (net + VAT).
func AddTax(net int64, rate float64) int64 {
    return int64(math.Round(float64(net) * (1 + rate)))
}
```

---

## 6 — Manejo de Errores

- Devuelve `error`, no `panic`, excepto en `main()` o código de init irrecuperable.
- Envuelve con contexto: `fmt.Errorf("parsing config: %w", err)`.
- Usa errores sentinela o `errors.Is/As` para control de flujo.
- No uses `log.Fatal` en librerías; propaga el error.

---

## 7 — Concurrencia y Contexto

- Acepta `context.Context` como primer parámetro en funciones públicas que puedan bloquear (I/O).
- **Cancela siempre** goroutines hijas cuando el contexto termina.
- Evita fugas: sincroniza con `errgroup.Group` o semáforos.
- Limita paralelismo con `worker pools` o canales con buffer.

---

## 8 — Logging & Observabilidad

- Usa **zap** o **zerolog** para logs estructurados (`logger.Info("starting", zap.String("version", v))`).
- Agrega **tracing** (OpenTelemetry) y **métricas** (Prometheus) desde el arranque.
- No loguear secretos o datos sensibles.

---

## 9 — Tests

| Tipo    | Herramienta                            | Práctica                                                 |
| ------- | -------------------------------------- | -------------------------------------------------------- |
| Unit    | `testing` + `gomock`/`testify/mock`    | *Table‑driven tests*; usar mocks con interfaces pequeñas |
| Integr. | `docker-compose` + `testcontainers-go` | Levantar dependencias externas efímeras                  |
| E2E     | `go run` + Postman/k6                  | Validar flujos completos contra build *release*          |

- Nombra test files `foo_test.go` y funciones `TestXxx`.
- Usa `t.Parallel()` en tests *puros*; sincroniza recursos compartidos.

---

## 10 — Linting y Formato

- Rechazar PRs sin `gofmt` limpio (`gofmt -s -w .`).
- `golangci-lint run` debe pasar (incluye reglas de Google y Uber *revive*). Ajusta `.golangci.yml` según equipo.

---

## 11 — Gestión de Dependencias

- Módulos *privados*: configura `GOPRIVATE`.
- Actualiza con `go get -u=patch ./...` semanal; revisa *changelogs*.
- Usa `replace` solo en forks controlados; evita *vendoring* salvo envs aislados.

---

## 12 — Deploy & Entorno de Ejecución

- Binarios estáticos (`-trimpath -ldflags "-s -w"`); inyecta versión con `-X main.version=$(git rev-parse --short HEAD)`.
- Configuración via variables de entorno + archivo opcional (Viper, envconfig).
- Docker multi‑stage: `FROM golang:1.22-alpine AS builder` → `FROM distroless/static`.

---

## 13 — Checklist de Code Review

-

---

**Última actualización:** 2025‑06‑16

*Mantén este documento vivo; actualízalo con las lecciones del equipo.*

