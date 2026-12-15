On Mind uses Room 3 and SQLite as its local persistence foundation. The persistence infrastructure is located within the shared Kotlin Multiplatform module.

The initial implementation focuses on Android while keeping database definitions and persistence logic platform-independent where possible.

## Technologies

| Technology | Purpose |
|---|---|
| Room 3 | Database abstraction and object mapping |
| SQLite | Local relational database |
| Bundled SQLite Driver | SQLite implementation for Android |
| KSP | Compile-time code generation |
| Kotlin Coroutines | Asynchronous database operations |
| JUnit | Automated persistence testing |

## Architecture

```mermaid
flowchart TD
    UI["UI / ViewModel"] --> Repository["Repository"]
    Repository --> DAO["DAO"]
    DAO --> SQLite["Room / SQLite"]
```

Presentation components interact with repositories instead of accessing DAOs or the database directly.

### Database Initialization

Database initialization is separated into platform-specific and shared components.

```mermaid
flowchart TD
    subgraph Android["androidMain"]
        Provider["DatabaseProvider"]
        Builder["getDatabaseBuilder()"]
        Provider --> Builder
    end

    subgraph Shared["commonMain"]
        Factory["getRoomDatabase()"]
        Database["OnMindDatabase"]
        DAO["ExampleDao"]

        Factory --> Database
        Database -->|provides| DAO
    end

    Builder --> Factory
```

The Android database builder configures the database location and SQLite driver. The shared database function creates the database instance.

The DatabaseProvider manages a centralized database instance to prevent unnecessary database initialization.

## Project Structure

```text
shared/
├── schemas/
└── src/
    ├── commonMain/
    │   └── kotlin/com/onmind/app/
    │       └── data/
    │           ├── local/
    │           │   ├── dao/
    │           │   │   └── ExampleDao.kt
    │           │   ├── entity/
    │           │   │   └── ExampleEntity.kt
    │           │   ├── Database.kt
    │           │   └── OnMindDatabase.kt
    │           └── repository/
    │               └── ExampleRepository.kt
    ├── androidMain/
    │   └── kotlin/com/onmind/app/
    │       └── data/
    │           └── local/
    │               └── Database.android.kt
    └── androidDeviceTest/
        └── kotlin/com/onmind/app/
            └── data/
                └── local/
                    └── PersistenceTest.kt
```

## Components

| Component | Responsibility |
|---|---|
| Entity | Defines the structure of a database table. |
| DAO | Defines database operations and queries. |
| Repository | Separates data access from presentation logic. |
| OnMindDatabase | Provides centralized access to registered DAOs. |
| Database.kt | Handles shared database creation and configuration. |
| Database.android.kt | Handles Android-specific database configuration. |
| DatabaseProvider | Manages a centralized Android database instance. |
| PersistenceTest | Verifies database initialization and persistent storage. |

## Development Conventions

- Entity classes use the `Entity` suffix.
- Data access interfaces use the `Dao` suffix.
- Repository classes use the `Repository` suffix.
- Database tables use plural snake_case names.
- Presentation components must not access DAOs directly.
- Database operations use suspend functions or reactive streams where appropriate.
- Platform-specific database configuration belongs in the corresponding platform source set.
- Exported database schemas must be tracked in version control.

## Database Schema

Room database schemas are exported to `shared/schemas/`. The default Android database file is named `onmind.db`.

## Testing

Persistence tests are located in `shared/src/androidDeviceTest/`.

The persistence test verifies that data can be written, retrieved and retained after closing and reopening the database.

```mermaid
flowchart TD
    A["Initialize test database"]
    B["Insert entity"]
    C["Read and verify entity"]
    D["Close database"]
    E["Reopen database"]
    F["Verify persisted entity"]
    G["Close and delete test database"]

    A --> B --> C --> D --> E --> F --> G
```

Each test uses a separate database file to avoid modifying application data.

### Running the Tests

A running Android emulator or a connected Android device is required.

**Windows:**

```powershell
.\gradlew.bat :shared:connectedAndroidDeviceTest
```

**Linux / macOS:**

```bash
./gradlew :shared:connectedAndroidDeviceTest
```

The persistence test supports the Persistence requirement (NF04) defined in the [Definition of Done](https://github.com/akuumaa/mse_project/wiki/Local-Persistence/Definition-of-Done).

## References

- [[Room Kotlin Multiplatform](https://developer.android.com/kotlin/multiplatform/room)](https://developer.android.com/kotlin/multiplatform/room)
- [[Room 3 Release Notes](https://developer.android.com/jetpack/androidx/releases/room3)](https://developer.android.com/jetpack/androidx/releases/room3)