# Flutter Coding Guidelines

> **Propósito**  
> Definir buenas prácticas —basadas en las guías oficiales de **Flutter**, **Effective Dart** y recomendaciones internas de Google— para desarrollar aplicaciones móviles y web en Flutter. Incluye adaptaciones de los principios SOLID y sugerencias de arquitectura limpia.

---

## 1 — Versiones y Herramientas

|                           | Recomendación                                                                            |
|---------------------------|------------------------------------------------------------------------------------------|
| **SDK Mínimo**            | Flutter 3.22 (Dart 3)                                                                     |
| **Gestión de paquetes**   | `flutter pub`; bloquea versiones en `pubspec.lock`                                        |
| **Formato**               | `dart format .` (automático en IDE); sin ajustes manuales                                 |
| **Linter**                | `dart analyze` + reglas estrictas de `package:lint` (Google)                              |
| **CI básico**             | `flutter analyze && flutter test --coverage && flutter build apk --debug --split-debug-info=build/debug` |

---

## 2 — Principios SOLID en Flutter

| Principio          | Aplicación Práctica                                                                               |
|--------------------|----------------------------------------------------------------------------------------------------|
| **S**ingle Resp.   | Widgets/Clases enfocadas (una pantalla, un cubit, un repo).                                        |
| **O**pen/Closed    | Extiende comportamiento con _mixins_, herencia o composición; evita modificar widgets base.        |
| **L**iskov         | Diseña abstracciones (p. ej., interfaces repositorio) que puedan reemplazarse sin romper UI lógica. |
| **I**nterface‑Seg. | Divide interfaces grandes (`AuthRepository`) en contratos pequeños (`LoginSource`, `SessionStore`). |
| **D**ependency Inv.| Inyecta dependencias (get_it, Riverpod, Provider); UI no sabe de implementaciones concretas.        |

---

## 3 — Arquitectura Recomendada

```
lib/
├── app.dart            # Root widget & routing
├── core/               # Constantes, temas, utils, error handling
├── features/
│   └── <feature>/
│       ├── data/       # Data sources (APIs, DB) + models (freezed)
│       ├── domain/     # Entidades + repositorios abstractos + casos de uso
│       ├── presentation/
│       │   ├── cubit/  # Bloc/Cubit/Notifier
│       │   └── pages/  # Widgets y rutas
│       └── feature.dart
└── generated/          # Código generado (freezed, json_serializable)
```

- **`core/`** contiene utilidades transversales (theme, localization, networking).  
- **Código generado** nunca se edita; exclúyelo del análisis (`analysis_options.yaml`).

---

## 4 — Nomenclatura y Estilo (Effective Dart)

| Elemento       | Estilo          | Ejemplo                    |
|----------------|-----------------|----------------------------|
| Variables      | `camelCase`     | `totalCost`, `userEmail`   |
| Constantes     | `camelCase`     | `defaultTimeoutMs`         |
| Classes/Enums  | `PascalCase`    | `UserService`, `OrderType` |
| Files          | `snake_case.dart`| `user_service.dart`        |
| Folders        | `snake_case`    | `user_profile/`            |

### Reglas Clave
1. Comentarios y nombres **en inglés**.  
2. Prefiere **final** y **const**; evita `var` salvo en literales anónimas.  
3. Usa `late` sólo cuando sea inevitable (perezoso o inyección circular).  
4. Evita `print`; usa `logger` (e.g. `dart_log` o `flutter_log`) en entornos de debug.

---

## 5 — Manejo de Estado

- Prefiere **Riverpod 2** o **Bloc/Cubit**; evita `setState` en lógicas complejas.  
- Mantén la UI declarativa; los `StateNotifier`/`Cubit` contienen la lógica de negocio.  
- Provee un `ProviderScope` o `BlocProvider` en la raíz de `MaterialApp`.

---

## 6 — Manejo de Errores y Resultados

- Devuelve `Either<Failure, T>` (package:dartz) o `Result<T, Failure>` en casos de uso.  
- Muestra errores mediante `SnackBar`, `Dialog` o vistas dedicadas.  
- Registra excepciones críticas con Sentry/Firebase Crashlytics.

---

## 7 — Pruebas

| Tipo    | Herramienta                  | Buenas Prácticas                               |
|---------|------------------------------|------------------------------------------------|
| Unit    | `flutter_test` + `mocktail`  | Testear cubits/uses-cases con mocks            |
| Widget  | `flutter_test` | Cubrir layout y navegación; usa `pumpWidget`            |
| Integr. | `flutter_test` + `integration_test` | Ejecutar en emulador; mock APIs con `mockito_server` |

- Meta: ≥ 80 % coverage; generada con `flutter test --coverage`.

---

## 8 — Linting y Formato

- Activa `package:lint/analysis_options.yaml` (Google rules + effective_dart).
- `dart format --set-exit-if-changed` en CI.
- CI falla si `dart analyze` reporta errores.

---

## 9 — Dependencias y Código Generado

- Modelos inmutables con **freezed** + **json_serializable**.  
- Añadir `build_runner` como dev‑dependency y generar mediante `dart run build_runner build --delete-conflicting-outputs`.  
- No subas el directorio `generated/` si usas `build.yaml` con _ignore_ en CI (opcional).

---

## 10 — Recursos y Activos

- Declarar assets en `pubspec.yaml`; evita rutas hard‑codeadas.  
- Usa el paquete **flutter_gen** para acceso tipado a imágenes y fonts.

---

## 11 — Seguridad y Privacidad

| Área            | Recomendación                                             |
|-----------------|-----------------------------------------------------------|
| HTTPS           | En APIs y WebSockets (SSL pinning opcional)               |
| Secrets         | `.env` cifrado / `flutter_secure_storage`; no hardcoded   |
| Permisos        | Solicita en contexto; explica propósito al usuario        |
| Analytics Opt‑In| Cumple RGPD/LGPD; explicar y permitir opt‑out             |

---

## 12 — Checklist de Code Review

- [ ] SOLID y arquitectura limpia respetados.  
- [ ] Lógica en cubits/uses‑cases, no en UI.  
- [ ] Sin llamadas `print` ni `debugPrint` en producción.  
- [ ] Widgets de un solo propósito; nombres claros.  
- [ ] Archivos y carpetas en **snake_case** y en inglés.  
- [ ] Tests unitarios y de widgets cubren nuevas rutas.  
- [ ] `dart format`, `dart analyze` sin advertencias.  
- [ ] Strings, colores, tamaños centralizados (no magic numbers).  
- [ ] Manejo de errores user‑friendly y trazas grabadas.

---

**Última actualización:** 2025‑06‑16

*Mantén esta guía viva; ajusta según evolucione el equipo y el ecosistema Flutter.*

