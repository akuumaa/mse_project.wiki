On Mind uses Room 3 and SQLite as its local persistence foundation. The persistence infrastructure is located within the shared Kotlin Multiplatform module.

The initial implementation focuses on Android while keeping database definitions and persistence logic platform-independent where possible.

## Technologies

| Technology | Purpose |
|---|---|
| Room 3 | Database abstraction and object mapping |
| SQLite | Local relational database |
| KSP | Compile-time code generation |
| Kotlin Coroutines | Asynchronous database operations |

## Architecture

```mermaid
flowchart TD
    UI["UI / ViewModel"] --> Repository["Repository"]
    Repository --> DAO["DAO"]
    DAO --> SQLite["Room / SQLite"]
```

Presentation components interact with repositories instead of accessing DAOs or the database directly.

## Project Structure

```text
shared/src/
├── commonMain/
│   └── kotlin/com/onmind/app/
│       └── data/
│           ├── local/
│           │   ├── dao/
│           │   ├── entity/
│           │   └── OnMindDatabase.kt
│           └── repository/
└── androidMain/
    └── kotlin/com/onmind/app/
        └── data/
            └── local/
                └── DatabaseFactory.kt
```

## Components

| Component | Responsibility |
|---|---|
| Entity | Defines the structure of a database table. |
| DAO | Defines database operations and queries. |
| Repository | Separates data access from presentation logic. |
| OnMindDatabase | Provides centralized access to registered DAOs. |
| DatabaseFactory | Handles platform-specific database initialization. |

## Development Conventions

- Entity classes use the `Entity` suffix.
- Data access interfaces use the `Dao` suffix.
- Repository classes use the `Repository` suffix.
- Database tables use plural snake_case names.
- Presentation components must not access DAOs directly.

## Database Schema

Room database schemas are exported to `shared/schemas/`.

## References

- [[Room Kotlin Multiplatform](https://developer.android.com/kotlin/multiplatform/room)](https://developer.android.com/kotlin/multiplatform/room)
- [[Room 3 Release Notes](https://developer.android.com/jetpack/androidx/releases/room3)](https://developer.android.com/jetpack/androidx/releases/room3)