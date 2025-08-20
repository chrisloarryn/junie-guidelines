# Moleculer Coding Guidelines

> **Propósito**  
> Establecer una base concisa y opinada para escribir, documentar, probar y revisar backends en **Moleculer**. Puedes adaptar cualquier regla según las necesidades de tu equipo.

---

## 1 — Lenguaje y Estándares

- **Runtime objetivo:** Node 18 LTS o superior.  
- **TypeScript:** Siempre usar la última versión estable soportada por Moleculer.  
- **ECMAScript moderno:** Preferir sintaxis actual (`??`, `?.`, `Array.at`, `for…of`). Evitar constructos heredados (`var`, callbacks anidados, `require`) y usar equivalentes modernos (`let`/`const`, `async/await`, `import`).  
- **Strict mode:** Mantener `"strict": true` en *tsconfig.json*.  
- **Principios SOLID, YAGNI y KISS:**
- **SOLID:** Diseñar servicios y utilidades respetando responsabilidad única, apertura/cierre, sustitución de Liskov, segregación de interfaces e inversión de dependencias.
- **YAGNI (You Aren't Gonna Need It):** No implementar funcionalidades que no se necesitan actualmente.
- **KISS (Keep It Simple, Stupid):** Mantener el código lo más simple posible, evitando complejidad innecesaria.  
- **Capa de persistencia:** Acceder a la base de datos solo a través de **repositorios** o **mixins** específicos de datos. Ningún servicio debe usar queries crudas directamente.

---

## 2 — Convenciones de Nombres

| Elemento            | Estilo                    | Ejemplo                           |
| ------------------- | ------------------------- | ---------------------------------- |
| Variables           | **camelCase**             | `totalCost`, `userEmail`          |
| Funciones / Métodos | **camelCase**             | `calculateTax()`, `findById()`    |
| Clases y Enums      | **PascalCase**            | `UserService`, `OrderStatus`      |
| Constantes          | **UPPER_SNAKE_CASE**      | `DEFAULT_TIMEOUT_MS`              |
| Interfaces / DTOs   | **PascalCase** + sufijo   | `CreateUserDto`                   |
| Archivos            | **kebab-case**            | `user.service.ts`                 |
| Directorios         | **kebab-case (English)**  | `user-management/`                |

**Reglas generales**  

1. **Solo en inglés** para nombres, comentarios y commits.  
2. **Descriptivo y conciso.** Ej: `currentExchangeRate` en vez de `cer`.  
3. **Booleans** comienzan con `is`, `has`, `can`, `should`.  
4. **Errores ortográficos o nombres en español** se corrigen en revisión.  

**Enumeraciones**  

- Usar **Enums TypeScript** o *literal unions* en vez de strings sueltas.  
- Convertir cualquier string externa a enum tan pronto como entre en el sistema.  

---

## 3 — Estructura de Proyecto

```
src/
├── services/
│   ├── user.service.ts       # Servicio Moleculer por feature
│   └── order.service.ts
├── mixins/                   # Reutilizables (DB, logs…)
├── utils/                    # Utilidades puras
├── types/                    # Tipos y DTOs
├── config/                   # Configuración Moleculer
└── index.ts                  # Bootstrap del broker
```

- Organizar **por servicio (feature)** primero, luego por tipo de artefacto.
- Nada de lógica de negocio en `utils/` o `mixins/` salvo que sea realmente reutilizable.

---

## 4 — Comentarios y Documentación

- Documentar **cada símbolo exportado** con **TSDoc/JSDoc**.
- Un resumen de una línea, luego línea en blanco, luego detalles de params, retorno y ejemplos.
- Comentarios inline solo para aclarar lógica no obvia.
- Mantener la cantidad de comentarios en el código al mínimo necesario para disimular el uso de IA; priorizar claridad en el propio código antes que explicaciones extensas.

---

## 5 — Manejo de Errores

- Usar `Moleculer.Errors.MoleculerError` o derivados (`ValidationError`, `ServiceNotFoundError`).
- Mapear errores de bajo nivel a errores de dominio en los límites del servicio.
- No silenciar errores; loguear con el `this.logger` del servicio.
- Evitar *magic strings* usando enums o tipos literales.

---

## 6 — Código Asíncrono

- Preferir `async/await` sobre `.then()`.
- Usar `Promise.allSettled()` para tareas en paralelo que permitan fallos parciales.
- Evitar bloqueos del event loop en handlers.

---

## 7 — Estrategia de Testing

| Capa         | Herramientas             | Objetivo                                    |
| ------------ | ------------------------ | ------------------------------------------- |
| Unit         | Jest o Vitest            | Cobertura ≥ 90 % por módulo                 |
| Integración  | Broker de Moleculer de prueba | Probar servicios y mixins en conjunto |
| E2E          | Bruno / Postman / Karate | Validar flujos completos vía API Gateway    |

> **Tip:** Usar un broker aislado para pruebas; resetear estado entre suites.

---

## 8 — Lint y Formato

- **ESLint** (`@typescript-eslint` y reglas Moleculer personalizadas).
- **Prettier** con configuración fija y `lint-staged` como *pre-commit hook*.
- El pipeline debe fallar ante cualquier error de lint o formato.

---

## 9 — Flujo de Git

1. **Conventional Commits** (`feat:`, `fix:`, `docs:` …).
2. Ramas cortas desde `develop` para features.
3. PR con al menos **1 aprobación** y CI en verde.

---

## 10 — CI/CD

- Pipeline: `npm ci` → `npm run lint` → `npm run test`.
- Deploy automático a **staging**; **producción** requiere aprobación manual.

---

## 11 — Gestión de Dependencias

- Versiones con caret (`^`); lockfile en el repo.
- Ejecutar `npm audit --production` semanalmente.

---

## 12 — Rendimiento

- Mover tareas pesadas a *jobs* asincrónicos o colas (p. ej. Bull, Agenda).
- Cachear consultas costosas con Redis u otro store.
- Monitorear latencia de acciones con métricas de Moleculer (`metrics: true`).

---

## 13 — Checklist de Seguridad

| Área         | Recomendación                                |
| ------------ | -------------------------------------------- |
| Validación   | DTOs + `class-validator` o librerías schema  |
| AuthN/AuthZ  | Middleware de autenticación/autorización     |
| HTTPS        | En producción obligatoriamente               |
| Headers      | Configurar `helmet` o similar en API Gateway |
| Rate limit   | Limitar en el Gateway o a nivel de servicio  |
| Secrets      | Variables de entorno seguras; nunca en logs  |

---

## 14 — Checklist de Code Review

- **Funcionalidad:** Cumple criterios de aceptación; cubre casos límite.
- **Legibilidad:** Nombres claros; funciones pequeñas y enfocadas.
- **SOLID:** Responsabilidad única, buenas abstracciones, inyección de dependencias.
- **Modernización:** Sin `var` ni callbacks antiguos.
- **Pruebas:** Unitarias e integración suficientes; pasan en CI.
- **Errores:** Bien tipados; sin silencios.
- **Rendimiento y seguridad:** Sin cuellos evidentes; entradas validadas; secretos protegidos.

---

**Última actualización:** 2025-08-19

*Mantén este documento vivo: actualízalo a medida que evoluciona el equipo.*
