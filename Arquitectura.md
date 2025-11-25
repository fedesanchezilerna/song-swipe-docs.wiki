# Estructura de la Arquitectura

Se implementará toda la lógica en el frontend Android, sin backend propio.

**Justificación**:
- Equipo con nivel técnico inicial → Menor curva de aprendizaje
- Spotify API + Supabase proveen toda la funcionalidad necesaria
- Desarrollo más rápido → Un solo lenguaje (Kotlin)
- Sin costos de infraestructura backend
- Clean Architecture se mantiene para buenas prácticas

## Arquitectura Clean Architecture + MVVM

## Estructura de Carpetas

```
song-swipe-frontend/
  app/src/main/java/org/ilerna/song_swipe_frontend/
    │
    ├── core/                                           # Infraestructura transversal y configuraciones globales
    │   ├── config/                                     # Configuraciones de APIs externas
    │   │   ├── AppConfig.kt                            # Configuración general de la aplicación
    │   │   └── SupabaseConfig.kt                       # Credenciales y setup de Supabase
    │   ├── network/                                    # Manejo de respuestas HTTP y red
    │   │   ├── ApiResponse.kt                          # Wrapper genérico para respuestas de API
    │   │   ├── NetworkResult.kt                        # Sealed class para estados de red (Success, Error, Loading)
    │   │   └── interceptors/                           # Interceptores de Retrofit
    │   │       ├── SpotifyAuthInterceptor.kt           # Inyecta token de Spotify en requests
    │   │       └── ErrorInterceptor.kt                 # Manejo centralizado de errores HTTP
    │   └── utils/                                      # Utilidades y funciones helper
    │       ├── Constants.kt                            # Constantes globales (URLs, keys, etc.)
    │       └── Extensions.kt                           # Extensiones de Kotlin para tipos comunes\
    │
    ├── data/                                           # Gestión de fuentes de datos y repositorios
    │   ├── datasource/                                 # Fuentes de datos locales y remotas
    │   │   ├── local/                                  # Acceso a datos locales
    │   │   │   ├── dao/                                # Data Access Objects de Room
    │   │   │   ├── database/                           # Configuración de Room Database
    │   │   │   └── preferences/                        # SharedPreferences y DataStore
    │   │   └── remote/                                 # Acceso a APIs remotas
    │   │       ├── api/                                # Interfaces de Retrofit
    │   │       │   ├── SpotifyApi.kt                   # Endpoints de Spotify Web API
    │   │       │   └── SupabaseClient.kt               # Cliente de Supabase
    │   │       └── dto/                                # Data Transfer Objects (respuestas de API)
    │   │           ├── spotify/                        # DTOs de Spotify (tracks, albums, artists)
    │   │           ├── song/                           # DTOs de canciones
    │   │           └── playlist/                       # DTOs de playlists
    │   ├── local/                                      # Entidades de base de datos local
    │   │   ├── entity/                                 # Entidades de Room (tablas)
    │   │   └── converters/                             # Type converters de Room
    │   ├── remote/                                     # Implementaciones de datasources remotos
    │   │   └── impl/
    │   │       ├── SpotifyDataSourceImpl.kt            # Implementación de llamadas a Spotify API
    │   │       └── SupabaseDataSourceImpl.kt           # Implementación de operaciones con Supabase
    │   └── repository/                                 # Implementaciones de repositorios
    │       ├── impl/                                   # Coordinan fuentes de datos local y remota
    │       │   ├── AuthRepositoryImpl.kt               # Lógica de autenticación con Supabase
    │       │   ├── SongRepositoryImpl.kt               # CRUD de canciones (Room + Spotify)
    │       │   ├── PlaylistRepositoryImpl.kt           # CRUD de playlists (Room + Supabase)
    │       │   ├── UserRepositoryImpl.kt               # Gestión de perfil de usuario
    │       │   └── SwipeRepositoryImpl.kt              # Gestión de swipes (Room + Supabase)
    │       └── mapper/                                 # Conversión entre DTOs y entidades de dominio
    │           ├── SupabaseUserMapper.kt               # SupabaseUser → User
    │           ├── SongMapper.kt                       # SongDTO → Song
    │           ├── PlaylistMapper.kt                   # PlaylistDTO → Playlist
    │           └── UserMapper.kt                       # UserDTO → User
    │
    ├── domain/                                         # Lógica de negocio pura (independiente de frameworks)
    │   ├── model/                                      # Entidades, Value Objects, estados, enums
    │   ├── repository/                                 # Interfaces de repositorio (contratos)
    │   └── usecase/                                    # Casos de uso con lógica de negocio
    │       ├── auth/                                   # Casos de uso de autenticación
    │       │   ├── LoginUseCase.kt                     # Validar y autenticar usuario
    │       │   ├── LogoutUseCase.kt                    # Cerrar sesión y limpiar datos
    │       │   └── GetCurrentUserUseCase.kt            # Obtener usuario autenticado
    │       ├── song/                                   # Casos de uso de canciones
    │       ├── swipe/                                  # Casos de uso de swipes (like/dislike)
    │       ├── playlist/                               # Casos de uso de playlists
    │       └── user/                                   # Casos de uso de perfil de usuario
    │
    ├── presentation/                                   # Interfaz de usuario y estado de UI
    │   ├── components/                                 # Componentes reutilizables de Jetpack Compose
    │   ├── screens/                                    # Pantallas completas de la app
    │   │   ├── auth/                                   # Pantallas de autenticación (login, registro)
    │   │   ├── swipe/                                  # Pantalla de swipe de canciones
    │   │   ├── playlist/                               # Pantallas de gestión de playlists
    │   │   ├── profile/                                # Pantalla de perfil de usuario
    │   │   └── main/                                   # Pantalla principal y navegación
    │   │       └── MainScreen.kt                       # Scaffold principal con bottom nav
    │   └── viewmodels/                                 # ViewModels que gestionan estado de UI
    │
    ├── ui/                                             # Configuración de tema visual
    │   └── theme/                                      # Temas de Material Design
    │
    ├── di/                                             # Inyección de dependencias con Hilt
    │   ├── AppModule.kt                                # Provee dependencias generales de la app
    │   ├── DatabaseModule.kt                           # Provee Room Database y DAOs
    │   ├── NetworkModule.kt                            # Provee Retrofit, OkHttp, interceptores
    │   ├── RepositoryModule.kt                         # Provee implementaciones de repositorios
    │   └── UseCaseModule.kt                            # Provee casos de uso
    │
    └── MainActivity.kt                                 # Activity principal (punto de entrada)
```

---

# Capas de la Arquitectura

## Descripción de Capas

### **1. Core Layer**
Contiene configuraciones, utilidades y componentes transversales que se usan en toda la aplicación.
- **config/**: Configuraciones de la app (Spotify, Supabase, etc.)
- **network/**: Manejo de respuestas HTTP, interceptores de autenticación
- **utils/**: Funciones de utilidad, extensiones, constantes

### **2. Data Layer**
Maneja todas las fuentes de datos (local y remota) y provee datos al dominio.
- **datasource/**: Fuentes de datos (Room, Retrofit APIs)
- **local/**: Base de datos local (Room), DAOs, entidades
- **remote/**: APIs remotas, DTOs
- **repository/**: Implementaciones de repositorios que coordinan local y remoto
- **mapper/**: Conversión de DTOs a entidades de dominio

### **3. Domain Layer**
Núcleo de la lógica de negocio, independiente de frameworks y librerías externas.
- **model/**: Entidades de negocio, Value Objects, estados y enums
- **repository/**: Interfaces de repositorios (contratos)
- **usecase/**: Casos de uso que encapsulan lógica de negocio

### **4. Presentation Layer**
Maneja la UI y la interacción con el usuario.
- **components/**: Componentes reutilizables de Jetpack Compose
- **screens/**: Pantallas completas de la aplicación
- **viewmodels/**: ViewModels que manejan el estado de la UI

### **5. UI Layer**
Configuración de temas y recursos visuales.
- **theme/**: Colores, tipografía, formas del Material Design

---

## Responsabilidades por Capa

### **Core Layer (core/)**
**Propósito**: Proveer infraestructura transversal y configuraciones globales.

**Responsabilidades**:
- ✅ Configurar credenciales de APIs externas (Spotify, Supabase)
- ✅ Definir constantes y valores compartidos en toda la app
- ✅ Implementar interceptores HTTP para autenticación y errores
- ✅ Proveer tipos genéricos para manejo de respuestas de red
- ✅ Ofrecer funciones de extensión y utilidades reutilizables
- ❌ **No debe** contener lógica de negocio
- ❌ **No debe** depender de las capas de dominio o presentación

**Componentes principales**:
- `SupabaseConfig`: Credenciales y configuración de Supabase
- `SpotifyAuthInterceptor`: Inyecta token de Supabase en llamadas a Spotify API
- `NetworkResult<T>`: Wrapper para respuestas HTTP (Success, Error, Loading)
- `Extensions.kt`: Extensiones de Kotlin para tipos comunes

---

### **Data Layer (data/)**
**Propósito**: Gestionar todas las fuentes de datos y proveer implementaciones de repositorios.

**Responsabilidades**:
- ✅ Implementar interfaces de repositorio definidas en Domain
- ✅ Coordinar entre fuentes de datos locales (Room) y remotas (APIs)
- ✅ Mapear DTOs de red a entidades de dominio
- ✅ Gestionar caché local con Room para modo offline
- ✅ Sincronizar datos entre Room y Supabase
- ✅ Manejar errores de red y transformarlos en resultados comprensibles
- ❌ **No debe** contener lógica de negocio compleja
- ❌ **No debe** depender de la capa de presentación

**Componentes principales**:
- `AuthRepositoryImpl`: Implementa autenticación con SupabaseClient
- `SpotifyDataSourceImpl`: Llamadas a Spotify Web API (canciones, playlists)
- `SupabaseDataSourceImpl`: Sincronización de datos con Supabase PostgreSQL
- `SupabaseUserMapper`: Convierte `SupabaseUser` → `User` (entidad de dominio)
- `SongDao`, `UserDao`, `SwipeDao`: Acceso a base de datos Room

---

### **Domain Layer (domain/)**
**Propósito**: Contener la lógica de negocio pura, independiente de frameworks.

**Responsabilidades**:
- ✅ Definir entidades de negocio (User, Song, Playlist, Swipe)
- ✅ Definir interfaces de repositorio (contratos sin implementación)
- ✅ Implementar casos de uso con lógica de negocio específica
- ✅ Validar reglas de negocio (ej: usuario debe tener email válido)
- ✅ Orquestar operaciones entre múltiples repositorios
- ❌ **No debe** depender de Android (Context, Activity, etc.)
- ❌ **No debe** depender de librerías externas (Retrofit, Room, etc.)
- ❌ **No debe** conocer detalles de implementación (APIs, BD)

**Componentes principales**:
- `User`, `Song`, `Playlist`: Entidades de negocio puras (POJOs)
- `AuthRepository`: Interface que define operaciones de autenticación
- `LoginUseCase`: Lógica de negocio para login (validar, autenticar, guardar)
- `SwipeSongUseCase`: Lógica para procesar swipe (guardar, validar duplicados)

---

### **Presentation Layer (presentation/)**
**Propósito**: Manejar la interfaz de usuario y el estado de la UI.

**Responsabilidades**:
- ✅ Renderizar componentes visuales con Jetpack Compose
- ✅ Manejar eventos de usuario (clicks, swipes, inputs)
- ✅ Gestionar estado de UI en ViewModels
- ✅ Invocar casos de uso del dominio
- ✅ Observar cambios de estado y actualizar la UI reactivamente
- ✅ Mostrar mensajes de error y estados de carga
- ❌ **No debe** contener lógica de negocio
- ❌ **No debe** acceder directamente a repositorios (usar use cases)
- ❌ **No debe** hacer llamadas directas a APIs

**Componentes principales**:
- `LoginScreen`: Pantalla de login con formulario y estados
- `LoginViewModel`: Gestiona estado de autenticación y llama a `LoginUseCase`
- `SwipeCard`: Componente reutilizable para mostrar canciones
- `PlaylistViewModel`: Gestiona lista de playlists y operaciones CRUD

---

### **UI Layer (ui/)**
**Propósito**: Definir tema visual y estilos de Material Design.

**Responsabilidades**:
- ✅ Configurar paleta de colores (Light/Dark mode)
- ✅ Definir tipografía y tamaños de texto
- ✅ Configurar formas y elevaciones de componentes
- ❌ **No debe** contener lógica de negocio ni de presentación

**Componentes principales**:
- `Color.kt`: Paleta de colores primarios, secundarios, surface
- `Theme.kt`: Configuración de MaterialTheme
- `Type.kt`: Estilos de tipografía (heading, body, caption)

---

### **DI Layer (di/)**
**Propósito**: Configurar inyección de dependencias con Hilt.

**Responsabilidades**:
- ✅ Proveer instancias singleton de APIs y clientes (Retrofit, Supabase)
- ✅ Proveer instancias de Room Database y DAOs
- ✅ Proveer implementaciones de repositorios
- ✅ Proveer casos de uso con sus dependencias inyectadas
- ✅ Configurar interceptores de red
- ❌ **No debe** contener lógica de negocio

**Componentes principales**:
- `NetworkModule`: Provee SupabaseClient, SpotifyApi, interceptores
- `DatabaseModule`: Provee Room Database y DAOs
- `RepositoryModule`: Provee implementaciones de repositorios
- `UseCaseModule`: Provee casos de uso