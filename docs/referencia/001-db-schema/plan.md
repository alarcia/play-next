# 001 · Esquema de datos — Plan

- **Estado:** referencia: análisis del dominio; no se implementa en bloque, cada spec toma de aquí solo lo que necesita
- **Fecha:** 2026-11-02
- **Spec:** [spec.md](spec.md), revisión 5 (aprobada)

Cada parte indica entre corchetes los RF o CA que cubre. El §7 resume la cobertura completa.

## 0. Resumen

- Dos migraciones nuevas: una crea 15 tablas y añade `is_admin` a `users`; la otra hace la carga inicial. [RF-1 a RF-14]
- La capa de negocio vive en `app/Catalog`, `app/Games`, `app/Library` y `app/Shared`, sin `Illuminate\Http`. Esta spec no tiene controladores, rutas ni vistas. [principio 3]
- Cada operación es atómica y, si rechaza, lanza `RuleViolation` con el dato y la regla. [RF-0]
- 117 CA → al menos 117 tests PHPUnit contra la capa de negocio. [principio 4, RNF-8]
- Sin dependencias nuevas ni extensiones de PHP nuevas. [principio 1]

## 1. Estructura de módulos

### 1.1 Ficheros

```text
app/
├── Shared/
│   ├── Input.php            limpieza, validación de formato y clave normalizada   [RF-0, CA-1.2, CA-8.11]
│   └── RuleViolation.php    rechazo con dato y regla                              [CA-0.8, RNF-5]
├── Catalog/
│   └── Catalogs.php         plataformas, categorías de duración, estilos,         [RF-1, RF-2, RF-4, RF-5, RF-6,
│                            géneros, etiquetas y servicios: alta, edición,         RF-7 (servicios), RF-11]
│                            borrado, retirada y reactivación
├── Games/
│   └── Games.php            juegos, portada, géneros, etiquetas y contenido       [RF-6, RF-8, RF-11, RF-14]
│                            de las colecciones
├── Library/
│   ├── Access.php           enum physical | digital | subscription                [RF-9]
│   ├── Status.php           enum pending | playing | … | sold                     [RF-10]
│   ├── OwnedPlatforms.php   marcar y desmarcar plataformas                        [RF-3]
│   ├── Subscriptions.php    suscripciones y si están activas                      [RF-7, RF-11]
│   └── Copies.php           ejemplares, progreso, archivado, biblioteca y         [RF-9, RF-10, RF-13, RF-14]
│                            datos de compra compartidos
└── Models/                  User (cambia) y 10 modelos nuevos (§1.2)
config/app.php               timezone → Europe/Madrid                              [CA-0.4]
database/migrations/
├── <fecha>_create_play_next_tables.php   15 tablas + users.is_admin              [RF-1 a RF-14, RNF-6]
└── <fecha>_load_initial_data.php         carga inicial                           [RF-12]
database/seeders/DatabaseSeeder.php       se vacía (spec §10)
tests/Unit/InputTest.php                  §6
tests/Feature/DbSchema/                   Fixtures.php + Rf00…Rf14 (§6)
```

### 1.2 Modelos

| Modelo                | Tabla                   | Relaciones                                                                                                                                         | Cubre                    |
| --------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `User` (ya existe)    | `users` + `is_admin`    | `ownedPlatforms`, `subscriptions`, `copies`                                                                                                        | RF-3, RF-12, RNF-2       |
| `Platform`            | `platforms`             | `subscriptionServices`                                                                                                                             | RF-2                     |
| `SessionLength`       | `session_lengths`       | `games`                                                                                                                                            | RF-4                     |
| `PlayStyle`           | `play_styles`           | `games`                                                                                                                                            | RF-5                     |
| `Genre`, `Tag`        | `genres`, `tags`        | `games`                                                                                                                                            | RF-6                     |
| `SubscriptionService` | `subscription_services` | `platforms`, `subscriptions`                                                                                                                       | RF-7                     |
| `Subscription`        | `subscriptions`         | `user`, `subscriptionService`, `copies`                                                                                                            | RF-7                     |
| `Game`                | `games`                 | `sessionLength`, `playStyle`, `originalPlatform`, `genres`, `tags`, `cover`, `contents` (juegos que contiene), `collections` (las que lo contienen), `copies` | RF-8, RF-14              |
| `GameCover`           | `game_covers`           | `game`                                                                                                                                             | CA-8.13                  |
| `Copy`                | `copies`                | `user`, `game`, `platform`, `subscription`, `collection`                                                                                           | RF-9, RF-10, RF-13, RF-14 |

Los modelos solo declaran casts (sí/no → boolean, fechas → date, horas → float, `access` y `status` → sus enums), valores por defecto y relaciones; ninguna regla de negocio. Las relaciones muchos a muchos usan `withTimestamps()` (RNF-6).

### 1.3 Términos

| Producto (es)                                         | Código (en)                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------------------- |
| Juego / colección                                     | `Game` (colección = juego con `contents`)                                 |
| Ejemplar                                              | `Copy`                                                                    |
| Plataforma / plataforma en posesión                   | `Platform` / `ownedPlatforms` (tabla `owned_platforms`)                   |
| Plataforma original                                   | `original_platform_id`                                                    |
| Necesita TV / portátil                                | `needs_tv` / `portable`                                                   |
| Categoría de duración de sesión / duración            | `SessionLength` / `minutes`                                               |
| Estilo de juego / posición                            | `PlayStyle` / `position`                                                  |
| Género / etiqueta                                     | `Genre` / `Tag`                                                           |
| Servicio de suscripción / fecha de baja del servicio  | `SubscriptionService` / `retired_on`                                      |
| Suscripción / fecha de inicio / fecha de fin          | `Subscription` / `starts_on` / `ends_on`                                  |
| Acceso: físico, digital, suscripción                  | `Access`: `physical`, `digital`, `subscription`                           |
| Estado: Pendiente, Jugando, Terminado, Platinado, Abandonado, Vendido | `Status`: `pending`, `playing`, `finished`, `platinum`, `abandoned`, `sold` |
| Fecha de compra / quiere venderlo / recomendable      | `purchased_on` / `wants_to_sell` / `recommendable`                        |
| Prioridad manual / nota / puntuación                  | `priority` / `note` / `rating`                                            |
| Horas jugadas / porcentaje de compleción              | `hours_played` / `completion_percent`                                     |
| Quiere el platino / porcentaje de platino             | `wants_platinum` / `platinum_percent`                                     |
| Fechas de inicio, de terminado y de platino           | `started_on`, `finished_on`, `platinum_on`                                |
| Horas estimadas hasta los créditos / hasta el platino | `hours_to_finish` / `hours_to_platinum`                                   |
| Fecha de baja del ejemplar (archivado)                | `archived_on`                                                             |
| Archivar / restaurar; retirar / reactivar             | `archive` / `restore`; `retire` / `reactivate`                            |

### 1.4 Reglas de dependencia

- `app/<Módulo>/` no importa `Illuminate\Http` ni renderiza vistas. [principio 3]
- Los módulos no se llaman entre sí: solo comparten `app/Models` y `app/Shared`. Por ejemplo, `Games` consulta el modelo `Copy` para CA-14.5 y CA-14.7 sin pasar por `Copies`.
- Las clases de negocio no tienen estado; la futura pantalla las recibirá por inyección.

## 2. Modelo de datos

### 2.1 Esquema

```json
{
  "_leyenda": {
    "todas las tablas": "id (clave primaria que no cambia) + created_at y updated_at (RNF-6, CA-0.9)",
    "?": "admite null; vacío es 'sin informar', no 0",
    "= v": "valor por defecto; los sí/no son NOT NULL (CA-0.3)",
    "fecha": "día sin hora, de 1950-01-01 a hoy; ends_on puede ser futura (CA-0.5)",
    "→ t [restrict|cascade]": "clave foránea a t y qué pasa al borrar la fila de t (RF-11)",
    "_unique": "índices únicos: la BD refuerza la unicidad (RNF-3)",
    "*_key": "clave normalizada del texto, sin mayúsculas ni tildes (A2)"
  },
  "users": {
    "_rf": "RF-12 (CA-12.8), RNF-2. Tabla del esqueleto: solo se añade is_admin",
    "is_admin": "bool = false"
  },
  "platforms": {
    "_rf": "RF-1, RF-2",
    "_unique": [["name_key"]],
    "name": "texto ≤100",
    "name_key": "texto",
    "needs_tv": "bool = false",
    "portable": "bool = false"
  },
  "session_lengths": {
    "_rf": "RF-1, RF-4",
    "_unique": [["name_key"], ["minutes"]],
    "name": "texto ≤100",
    "name_key": "texto",
    "minutes": "entero ≥1 ? (null = sin duración; como mucho una fila)"
  },
  "play_styles": {
    "_rf": "RF-1, RF-5",
    "_unique": [["name_key"]],
    "name": "texto ≤100",
    "name_key": "texto",
    "position": "entero ≥1 (se puede repetir)"
  },
  "genres": {
    "_rf": "RF-1, RF-6",
    "_unique": [["name_key"]],
    "name": "texto ≤100",
    "name_key": "texto"
  },
  "tags": {
    "_rf": "RF-1, RF-6",
    "_unique": [["name_key"]],
    "name": "texto ≤100",
    "name_key": "texto"
  },
  "subscription_services": {
    "_rf": "RF-1, RF-7",
    "_unique": [["name_key"]],
    "name": "texto ≤100",
    "name_key": "texto",
    "retired_on": "fecha ? (con fecha = retirado)"
  },
  "platform_subscription_service": {
    "_rf": "RF-7 (CA-7.7 a CA-7.9), RF-11",
    "_unique": [["platform_id", "subscription_service_id"]],
    "platform_id": "→ platforms [restrict]",
    "subscription_service_id": "→ subscription_services [cascade]"
  },
  "games": {
    "_rf": "RF-8, RF-11, RF-14",
    "_unique": [["title_key", "release_year"]],
    "title": "texto ≤200",
    "title_key": "texto",
    "session_length_id": "→ session_lengths [restrict] ?",
    "play_style_id": "→ play_styles [restrict] ?",
    "original_platform_id": "→ platforms [restrict] ?",
    "developer": "texto ≤100 ?",
    "publisher": "texto ≤100 ?",
    "release_year": "entero de 1950 al año actual ?",
    "release_month": "entero 1-12 ? (exige año)",
    "description": "texto ≤5000 ?",
    "hours_to_finish": "decimal >0 y ≤999, un decimal ?",
    "hours_to_platinum": "decimal >0 y ≤999, un decimal ? (≥ hours_to_finish)"
  },
  "game_covers": {
    "_rf": "RF-8 (CA-8.13), RF-11",
    "_unique": [["game_id"]],
    "game_id": "→ games [cascade]",
    "mime_type": "image/jpeg | image/png | image/webp",
    "data": "binario ≤2 MiB"
  },
  "game_genre": {
    "_rf": "RF-6, RF-11",
    "_unique": [["game_id", "genre_id"]],
    "game_id": "→ games [cascade]",
    "genre_id": "→ genres [restrict]"
  },
  "game_tag": {
    "_rf": "RF-6, RF-11",
    "_unique": [["game_id", "tag_id"]],
    "game_id": "→ games [cascade]",
    "tag_id": "→ tags [restrict]"
  },
  "collection_game": {
    "_rf": "RF-14, RF-11",
    "_unique": [["collection_id", "game_id"]],
    "collection_id": "→ games [cascade] (la colección)",
    "game_id": "→ games [restrict] (el juego que contiene)"
  },
  "owned_platforms": {
    "_rf": "RF-3, RF-11",
    "_unique": [["user_id", "platform_id"]],
    "user_id": "→ users [restrict]",
    "platform_id": "→ platforms [restrict]"
  },
  "subscriptions": {
    "_rf": "RF-7, RF-11",
    "_unique": [["user_id", "subscription_service_id"]],
    "user_id": "→ users [restrict]",
    "subscription_service_id": "→ subscription_services [restrict]",
    "starts_on": "fecha ?",
    "ends_on": "fecha ? (puede ser futura; null = no caduca)"
  },
  "copies": {
    "_rf": "RF-9, RF-10, RF-13, RF-14",
    "_unique": [["user_id", "game_id"]],
    "user_id": "→ users [restrict]",
    "game_id": "→ games [restrict]",
    "platform_id": "→ platforms [restrict]",
    "access": "enum physical | digital | subscription",
    "subscription_id": "→ subscriptions [restrict] ? (solo y siempre con access = subscription)",
    "collection_id": "→ games [restrict] ? (colección por la que se juega)",
    "purchased_on": "fecha ? (nunca con access = subscription)",
    "wants_to_sell": "bool = false (solo physical)",
    "recommendable": "bool = true",
    "priority": "entero 1-3 ?",
    "note": "texto ≤500 ?",
    "rating": "entero 1-5 ?",
    "archived_on": "fecha ? (con fecha = archivado)",
    "status": "enum pending | playing | finished | platinum | abandoned | sold = pending",
    "hours_played": "decimal de 0 a 999, un decimal ?",
    "completion_percent": "entero 0-100 ?",
    "wants_platinum": "bool = false",
    "platinum_percent": "entero 0-100 ?",
    "started_on": "fecha ?",
    "finished_on": "fecha ? (≥ started_on)",
    "platinum_on": "fecha ? (≥ started_on y ≥ finished_on)"
  }
}
```

### 2.2 Ejemplo

Estado tras usar la aplicación un tiempo. Se omiten las fechas `created_at` y `updated_at`, y de los catálogos solo aparecen las filas a las que se hace referencia, con los ids de la carga inicial. Las asociaciones (`platform_ids`, `genre_ids`, `tag_ids` y `contained_game_ids`) se muestran como listas de ids; en la base de datos son filas de las tablas pivote, cada una con su id y sus fechas. En los juegos 3 a 6, los campos que no aparecen valen null o están vacíos.

```json
{
  "_hoy": "2026-11-02",
  "users": [
    { "id": 1, "name": "Administrador", "email": "admin@play-next.local", "is_admin": true }
  ],
  "platforms": [
    { "id": 8, "name": "Nintendo Switch", "name_key": "nintendo switch", "needs_tv": false, "portable": true },
    { "id": 9, "name": "Nintendo Switch 2", "name_key": "nintendo switch 2", "needs_tv": false, "portable": true },
    { "id": 14, "name": "Game Boy Advance", "name_key": "game boy advance", "needs_tv": false, "portable": true }
  ],
  "session_lengths": [
    { "id": 2, "name": "Rápida", "name_key": "rapida", "minutes": 10 },
    { "id": 3, "name": "Corta", "name_key": "corta", "minutes": 30 },
    { "id": 5, "name": "Muy larga", "name_key": "muy larga", "minutes": null }
  ],
  "play_styles": [
    { "id": 1, "name": "Tranquilo", "name_key": "tranquilo", "position": 1 },
    { "id": 2, "name": "Moderado", "name_key": "moderado", "position": 2 }
  ],
  "genres": [
    { "id": 1, "name": "Acción", "name_key": "accion" },
    { "id": 2, "name": "Aventura", "name_key": "aventura" },
    { "id": 4, "name": "Plataformas", "name_key": "plataformas" }
  ],
  "tags": [
    { "id": 1, "name": "Pixel art", "name_key": "pixel art" }
  ],
  "subscription_services": [
    { "id": 1, "name": "Nintendo Switch Online", "name_key": "nintendo switch online", "retired_on": null, "platform_ids": [8, 9] }
  ],
  "owned_platforms": [
    { "id": 1, "user_id": 1, "platform_id": 9 },
    { "id": 2, "user_id": 1, "platform_id": 14 }
  ],
  "subscriptions": [
    { "id": 1, "user_id": 1, "subscription_service_id": 1, "starts_on": "2026-01-15", "ends_on": "2027-01-14" }
  ],
  "games": [
    {
      "id": 1, "title": "Castlevania Advance Collection", "title_key": "castlevania advance collection",
      "session_length_id": null, "play_style_id": null, "original_platform_id": null,
      "developer": "M2", "publisher": "Konami", "release_year": 2021, "release_month": 9, "description": null,
      "hours_to_finish": null, "hours_to_platinum": null,
      "genre_ids": [], "tag_ids": [], "contained_game_ids": [2, 3, 4, 5]
    },
    {
      "id": 2, "title": "Castlevania: Aria of Sorrow", "title_key": "castlevania: aria of sorrow",
      "session_length_id": 3, "play_style_id": 2, "original_platform_id": 14,
      "developer": "Konami", "publisher": "Konami", "release_year": 2003, "release_month": 5, "description": null,
      "hours_to_finish": 9.5, "hours_to_platinum": 14.5,
      "genre_ids": [1, 2], "tag_ids": [1], "contained_game_ids": []
    },
    {
      "id": 3, "title": "Castlevania: Harmony of Dissonance", "title_key": "castlevania: harmony of dissonance",
      "session_length_id": 3, "play_style_id": 2, "original_platform_id": 14, "release_year": 2002,
      "hours_to_finish": 7, "hours_to_platinum": 11, "genre_ids": [1, 2]
    },
    { "id": 4, "title": "Castlevania: Circle of the Moon", "title_key": "castlevania: circle of the moon", "original_platform_id": 14, "release_year": 2001 },
    { "id": 5, "title": "Castlevania: Dracula X", "title_key": "castlevania: dracula x", "release_year": 1995 },
    {
      "id": 6, "title": "Yoshi's Island: Super Mario Advance 3", "title_key": "yoshi's island: super mario advance 3",
      "session_length_id": 2, "play_style_id": 1, "original_platform_id": 14, "release_year": 2002,
      "hours_to_finish": 9, "hours_to_platinum": 14, "genre_ids": [4]
    }
  ],
  "game_covers": [
    { "id": 1, "game_id": 2, "mime_type": "image/webp", "data": "(bytes de la imagen, ≤2 MiB)" }
  ],
  "copies": [
    {
      "id": 1, "user_id": 1, "game_id": 2, "platform_id": 9, "access": "physical", "subscription_id": null,
      "collection_id": 1, "purchased_on": "2025-12-20", "wants_to_sell": true, "recommendable": true,
      "priority": 3, "note": "Conseguir todas las almas", "rating": null, "archived_on": null,
      "status": "playing", "hours_played": 4.5, "completion_percent": 40, "wants_platinum": true,
      "platinum_percent": 35, "started_on": "2026-10-25", "finished_on": null, "platinum_on": null
    },
    {
      "id": 2, "user_id": 1, "game_id": 3, "platform_id": 9, "access": "physical", "subscription_id": null,
      "collection_id": 1, "purchased_on": "2025-12-20", "wants_to_sell": true, "recommendable": true,
      "priority": null, "note": null, "rating": 4, "archived_on": null,
      "status": "finished", "hours_played": 7.2, "completion_percent": 92, "wants_platinum": false,
      "platinum_percent": null, "started_on": "2026-01-02", "finished_on": "2026-01-20", "platinum_on": null
    },
    {
      "id": 3, "user_id": 1, "game_id": 6, "platform_id": 9, "access": "subscription", "subscription_id": 1,
      "collection_id": null, "purchased_on": null, "wants_to_sell": false, "recommendable": true,
      "priority": 2, "note": null, "rating": null, "archived_on": null,
      "status": "pending", "hours_played": null, "completion_percent": null, "wants_platinum": false,
      "platinum_percent": null, "started_on": null, "finished_on": null, "platinum_on": null
    }
  ],
  "_derivados_no_se_guardan": {
    "el juego 1 es una colección (contiene juegos)": true,
    "la suscripción 1 está activa (hoy ≤ ends_on)": true,
    "biblioteca del usuario 1": [1, 2, 3],
    "archivados del usuario 1": []
  }
}
```

Qué muestra: Aria y Harmony se juegan a través de la colección 1 y comparten los datos de compra (Switch 2, físico, misma fecha, "quiere venderlo") [RF-14]; Yoshi's Island es de GBA, pero se juega en la Switch 2 con Nintendo Switch Online, que incluye esa plataforma [CA-9.15, CA-9.16]; Harmony está Terminado con un 92 % [CA-10.9]; el catálogo incluye la Switch, que el usuario no tiene [RF-3].

## 3. Algoritmos

Pseudocódigo. `rechazar(campo, regla)` lanza `RuleViolation` (§4.1). Los códigos de regla están en el §4.5. Las horas restantes no se calculan aquí: las definirá la spec del sugeridor (spec, RF-10).

```text
A1 · Escritura común                                              [RF-0, RNF-4, RNF-5]

Input::validate(entrada, reglas, parcial):
    para cada campo con la regla string cuyo valor sea texto:
        valor ← Str::trim(valor)                   # también espacios Unicode       CA-0.1
        si valor = "" → valor ← null
    si parcial → añadir sometimes a cada campo     # solo se valida lo enviado
    v ← Validator(entrada, reglas)
    si v falla → rechazar(primer campo de v.failed(), su regla en snake_case)        CA-0.2, CA-0.8
    devolver v.validated()                         # solo los campos que tienen regla

guardar(modelo, entrada, reglas):                  # forma de todo create y update
    datos ← Input::validate(entrada, reglas, parcial = el modelo ya existe)
    cada campo con valor por defecto (sí/no, status) que llega a null
        ← su valor por defecto                                                         CA-0.3
    rellenar el modelo con datos                   # previo = valores guardados (getOriginal)
    comprobar las reglas propias de la entidad sobre el modelo completo
    transacción:                                                                       CA-0.7
        guardar el modelo y lo que cambie con él (pivotes, portada, otros ejemplares)
        # Eloquent pone created_at y updated_at, también en los pivotes                CA-0.9
```

```text
A2 · Clave normalizada                                            [CA-1.2, CA-8.11]

clave(texto) = minúsculas(Str::transliterate(texto))

    "Acción", "ACCION"           → "accion"
    "PS5", "ps5"                 → "ps5"
    "ファイナルファンタジー VII"   → "huainaruhuantazi vii"
```

```text
A3 · Hoy y orden de fechas                                        [CA-0.4 a CA-0.6, CA-7.3, CA-10.8]

hoy = today()                         # zona de la aplicación: Europe/Madrid
fecha válida: 1950-01-01 ≤ f ≤ hoy; ends_on solo exige ≥ 1950-01-01

ordenFechas(pares):
    para cada (antes, después, campo) de pares:
        si antes ≠ null y después ≠ null y antes > después → rechazar(campo, date_order)
    # si falta una de las dos fechas, se acepta                                       CA-0.6
```

```text
A4 · Catálogos                          [RF-1, RF-2, RF-4, RF-5, RF-6, CA-7.7 a CA-7.9, CA-7.13, CA-7.15]

Catalogs::create(clase, datos)       = guardarCatálogo(nuevo de clase, datos)
Catalogs::update(elemento, cambios)  = guardarCatálogo(elemento, cambios)

guardarCatálogo(e, entrada):
    si e es un servicio y la entrada trae platform_ids → quitar repetidos
    guardar(e, entrada, reglas de su clase en §4.3) con estas reglas propias:
        e.name_key ← clave(e.name)
        si otro elemento de la clase tiene esa name_key → rechazar(name, duplicate_name)   CA-1.2
        si e es SessionLength y otra tiene los mismos minutes (null cuenta como valor)
            → rechazar(minutes, duplicate_minutes)                                       CA-4.3, CA-4.4
        si e es un servicio:
            quitadas ← plataformas actuales − platform_ids
            si algún ejemplar, de cualquier usuario y archivado o no, se juega con una
               suscripción a e en una de las quitadas → rechazar(platform_ids, platform_in_use)   CA-7.9
            sincronizar sus plataformas                                                  CA-7.7
    # las asociaciones apuntan al id: renombrar o cambiar minutes no las toca           CA-1.3, CA-4.5

Catalogs::sessionLengths() = categorías ordenadas por (minutes es null, minutes)        CA-4.2
Catalogs::retire(s)         : s.retired_on ← hoy; las suscripciones no cambian          CA-7.13
Catalogs::reactivate(s)     : s.retired_on ← null                                       CA-7.15
```

```text
A5 · Juegos                                                       [RF-6, RF-8]

Games::create(datos) / Games::update(juego, cambios):
    quitar repetidos de genre_ids, tag_ids y contained_game_ids                      CA-6.3, CA-14.4
    guardar(juego, entrada, reglas de juegos en §4.3) con estas reglas propias:
        si release_month ≠ null y release_year = null
            → rechazar(release_year, month_without_year)                               CA-8.7
        si release_year > año(hoy) → rechazar(release_year, future_release)             CA-8.9
        si release_year = año(hoy) y release_month > mes(hoy) → rechazar(release_month, future_release)
        juego.title_key ← clave(juego.title)
        si otro juego g tiene la misma title_key y
           (g.release_year = juego.release_year o alguno de los dos años es null)
            → rechazar(title, duplicate_title)                                         CA-8.10, CA-8.11
        si las dos horas ≠ null y hours_to_platinum < hours_to_finish
            → rechazar(hours_to_platinum, platinum_below_finish)                       CA-8.12
        si la entrada trae cover ≠ null:
            si ocupa más de 2 MiB → rechazar(cover, cover_too_large)                   CA-8.13
            si finfo(cover) ∉ {image/jpeg, image/png, image/webp} → rechazar(cover, cover_type)
        si la entrada trae contained_game_ids → comprobarContenido(juego, ids)          A6
    al guardar:
        sincronizar géneros, etiquetas y contenido que traiga la entrada               CA-6.1, CA-6.2, CA-14.1
        cover con bytes → crear o actualizar su fila de game_covers (conserva el id)
        cover = null → borrar la fila; sin cover en la entrada → no se toca
```

```text
A6 · Contenido de las colecciones                                 [CA-14.1 a CA-14.7]

comprobarContenido(juego, ids):
    actuales ← juegos que contiene (ninguno si el juego es nuevo)
    añadidos ← ids − actuales;  quitados ← actuales − ids
    si añadidos ≠ ∅:
        si juego ∈ añadidos → rechazar(contained_game_ids, self_contained)             CA-14.6
        si juego está dentro de alguna colección → rechazar(contained_game_ids, nested_collection)
        si algún añadido contiene juegos → rechazar(contained_game_ids, nested_collection)
        si juego tiene ejemplares → rechazar(contained_game_ids, game_has_copies)       CA-14.7
    si algún ejemplar, archivado o no, se juega a través de juego con game_id ∈ quitados
        → rechazar(contained_game_ids, played_through_collection)                      CA-14.5
    # no se comprueba que un juego esté en otras colecciones                           CA-14.2
```

```text
A7 · Plataformas en posesión                                      [RF-3]

OwnedPlatforms::own(usuario, p)    : añadir (usuario, p) a owned_platforms si no está   CA-3.1
OwnedPlatforms::disown(usuario, p) : quitar esa fila; los ejemplares no cambian         CA-3.3
# una plataforma nueva no la tiene nadie hasta que se marca                            CA-3.2
# la posesión solo se exige al crear un ejemplar o cambiarlo de plataforma (A9)       CA-3.4
```

```text
A8 · Suscripciones                                                [RF-7]

Subscriptions::create(usuario, datos) / Subscriptions::update(s, cambios):
    guardar(s, entrada, reglas de suscripciones en §4.3) con estas reglas propias:
        ordenFechas([(starts_on, ends_on, starts_on)])                                  CA-7.3
        si el usuario tiene otra suscripción al mismo servicio
            → rechazar(subscription_service_id, duplicate_subscription)                 CA-7.4
        si s es nueva o cambia de servicio:
            si el servicio está retirado → rechazar(subscription_service_id, service_retired)   CA-7.14
            si s ya existía y tiene ejemplares
                → rechazar(subscription_service_id, subscription_has_copies)            CA-7.10
    # cambiar las fechas no toca los ejemplares, que apuntan al id                     CA-7.11

Subscriptions::isActive(s) = s.ends_on = null o hoy ≤ s.ends_on                         CA-7.5, CA-7.6, CA-7.12
```

```text
A9 · Ejemplares                                                   [RF-9, RF-10, CA-14.7 a CA-14.10]

Copies::create(usuario, datos)     = guardarEjemplar(usuario, nuevo ejemplar del usuario, datos)
Copies::update(ejemplar, cambios)  = guardarEjemplar(su usuario, ejemplar, cambios)

DATOS_DE_COMPRA = platform_id, access, subscription_id, purchased_on, wants_to_sell

guardarEjemplar(usuario, ejemplar, entrada):
    guardar(ejemplar, entrada, reglas de ejemplares en §4.3) con estas reglas propias:
        comprobarEjemplar(usuario, ejemplar)
        hermanos ← otros ejemplares del usuario con el mismo collection_id, archivados incluidos
        si ejemplar.collection_id ≠ null y hermanos ≠ ∅:
            si el ejemplar es nuevo o cambia de colección:
                campo ← primer dato de compra en que difiere de hermanos[0]
                si hay campo → rechazar(campo, purchase_mismatch)                       CA-14.8
            para cada h de hermanos:
                copiar en h los DATOS_DE_COMPRA del ejemplar                            CA-14.9
                si el ejemplar pasa a sold → h.status ← sold                            CA-14.10
                comprobarEjemplar(usuario, h)        # si un hermano falla, se rechaza todo
    # los hermanos cambiados se guardan en la misma transacción                        CA-0.7

comprobarEjemplar(usuario, c):        # previo = valores guardados de c; nada si es nuevo
    si el juego de c contiene juegos → rechazar(game_id, copy_of_collection)                 CA-14.7
    si el usuario tiene otro ejemplar de ese juego, archivado o no
        → rechazar(game_id, duplicate_copy)                                                  CA-9.5
    si c es nuevo o cambia de plataforma:
        si el usuario no tiene la plataforma → rechazar(platform_id, platform_not_owned)     CA-9.13, CA-3.4, CA-13.6
    si c.access = subscription:
        si c.subscription_id = null → rechazar(subscription_id, subscription_required)        CA-9.6
        si c.purchased_on ≠ null → rechazar(purchased_on, purchase_date_not_allowed)          CA-9.19
        si la plataforma no está entre las del servicio de la suscripción
            → rechazar(platform_id, platform_not_in_service)                                  CA-9.15
    si no, si c.subscription_id ≠ null → rechazar(subscription_id, subscription_not_allowed) CA-9.7
    si c.access ≠ physical:
        si c.wants_to_sell → rechazar(wants_to_sell, sell_requires_physical)                 CA-9.8
        si c.status = sold → rechazar(status, sold_requires_physical)                         CA-10.4
    si c.collection_id ≠ null y la colección no contiene el juego
        → rechazar(collection_id, collection_lacks_game)                                      CA-9.17
    ordenFechas([(started_on, finished_on, finished_on),
                 (started_on, platinum_on, platinum_on),
                 (finished_on, platinum_on, platinum_on)])                                    CA-10.8
    si c.status = sold:
        si c.wants_to_sell y previo.status = sold → rechazar(wants_to_sell, already_sold)     CA-10.13
        c.wants_to_sell ← false                                                               CA-10.12
    # nada más: vale cualquier combinación de estado y progreso (CA-10.9, CA-10.11), el
    # platino se conserva al desmarcar wants_platinum (CA-10.10), la plataforma puede no ser
    # la original (CA-9.16) y la suscripción puede estar caducada (CA-9.14)
```

```text
A10 · Archivado y biblioteca                                      [RF-13]

Copies::archive(c) : si c.archived_on ≠ null → rechazar(archived_on, already_archived)   CA-13.4
                     c.archived_on ← hoy; el resto no cambia                              CA-13.1
Copies::restore(c) : si c.archived_on = null → rechazar(archived_on, not_archived)       CA-13.4
                     c.archived_on ← null, sin comprobar la posesión                       CA-13.2, CA-13.6
Copies::library(u)  = ejemplares de u con archived_on = null,
                      recomendables o no y vendidos o no                                   CA-13.3, CA-13.7
Copies::archived(u) = ejemplares de u con archived_on ≠ null                               CA-13.3
```

```text
A11 · Borrados                                                    [RF-11, CA-13.5]

borrar(e):              # Catalogs::delete, Games::delete, Subscriptions::delete
    e está en uso si hay alguna fila, archivados incluidos, en:
        Genre, Tag             game_genre, game_tag
        SessionLength          games.session_length_id
        PlayStyle              games.play_style_id
        Platform               games.original_platform_id, copies.platform_id,
                               platform_subscription_service, owned_platforms
        SubscriptionService    subscriptions
        Subscription           copies.subscription_id
        Game                   copies.game_id, copies.collection_id, collection_game.game_id
    si está en uso → rechazar(id, in_use)                                                 CA-11.1
    borrar e; las FK en cascada borran su portada y sus pivotes                          CA-11.2
    # las FK restrict impiden lo mismo en la BD si algo se salta la capa de negocio
```

```text
A12 · Carga inicial (migración)                                   [RF-12]

up():
    si users o cualquier tabla del §2.1 tiene filas → lanzar una excepción               CA-12.7
        # se comprueba antes de escribir, así que no añade, cambia ni borra nada
    transacción:      # en SQLite, Laravel no envuelve las migraciones en una
        crear con modelos Eloquent, con name_key ← clave(name):
            las 14 plataformas con needs_tv y portable                                    CA-12.1
            las 5 categorías; "Muy larga" sin minutes                                    CA-12.2
            los 3 estilos con su posición                                                 CA-12.3
            los 13 géneros                                                                CA-12.4
            los 8 servicios con sus plataformas                                           CA-12.5
            el usuario del MVP con is_admin = true                                        CA-12.8
    no crea etiquetas, juegos, posesiones ni datos personales                             CA-12.6
down(): no hace nada
```

## 4. Contratos

### 4.1 Rechazo [CA-0.7, CA-0.8, RNF-4, RNF-5]

- `App\Shared\RuleViolation` extiende `Illuminate\Validation\ValidationException`.
- Expone `field`, el dato afectado (una columna, un elemento de una lista como `genre_ids.2`, o `id` en los borrados), y `rule`, el código estable de la regla: la de Laravel en snake_case (§4.3) o uno propio (§4.5).
- `errors()` devuelve `{field: [mensaje]}`, con el mensaje del Validator o `__('rules.<rule>')`.
- Se lanza antes de escribir; si algo falla después, la transacción lo deshace todo.

```json
{ "field": "platform_id", "rule": "platform_not_owned", "errors": { "platform_id": ["rules.platform_not_owned"] } }
```

### 4.2 Entrada [RF-0]

- Las claves son las columnas del §2.1. Las asociaciones van como listas de ids: `genre_ids`, `tag_ids` y `contained_game_ids` en los juegos, y `platform_ids` en los servicios. Una lista enviada sustituye a la actual.
- `create`: lo que se omite toma su valor por defecto o queda vacío. `update`: solo cambia lo enviado; null vacía el dato, salvo en los sí/no y en `status`, que vuelven a su valor por defecto.
- `user_id`, `archived_on`, `retired_on`, `name_key` y `title_key` nunca se aceptan en la entrada: los pone la capa de negocio.
- Fechas: texto `AAAA-MM-DD` o fecha de Carbon. Horas: número con un decimal como máximo.
- `cover`: bytes de la imagen; null la quita; si no se envía, no cambia.
- Todas las escrituras devuelven el modelo Eloquent guardado.

### 4.3 Formatos (Validator de Laravel)

Solo reglas de un campo; lo que relaciona varios campos o entidades va en el §4.5.

| Campos                                                                       | Reglas                                                              | Cubre                                     |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------- |
| `name` (catálogos)                                                           | required, string, max:100                                           | CA-1.1, CA-0.2                            |
| `needs_tv`, `portable`, `wants_to_sell`, `recommendable`, `wants_platinum`   | nullable, boolean (null → valor por defecto)                        | CA-0.3, CA-2.2, CA-9.2, CA-10.2           |
| `minutes`                                                                    | nullable, integer, min:1                                            | CA-4.1, CA-0.2                            |
| `position`                                                                   | required, integer, min:1                                            | CA-5.1, CA-0.2                            |
| `platform_ids` (servicios)                                                   | required, array, min:1; cada id: exists en platforms                | CA-7.8                                    |
| `title`                                                                      | required, string, max:200                                           | CA-8.2, CA-0.2                            |
| `developer`, `publisher`                                                     | nullable, string, max:100                                           | CA-0.2                                    |
| `description`                                                                | nullable, string, max:5000                                          | CA-0.2                                    |
| `session_length_id`, `play_style_id`, `original_platform_id`                 | nullable, exists                                                    | CA-8.3, CA-8.4                            |
| `release_year` / `release_month`                                             | nullable, integer, min:1950 / nullable, integer, between:1,12       | CA-8.8                                    |
| `hours_to_finish`, `hours_to_platinum`                                       | nullable, numeric, gt:0, max:999, decimal:0,1                       | CA-8.5, CA-8.6, CA-0.2                    |
| `genre_ids` / `tag_ids` / `contained_game_ids`                               | array (géneros: max:2); cada id: exists                             | CA-6.1, CA-6.2, CA-6.4, CA-8.4, CA-14.3   |
| `cover`                                                                      | nullable; sin string, porque son bytes y no se recortan             | CA-8.13                                   |
| `subscription_service_id`                                                    | required, exists                                                    | CA-7.1, CA-7.2                            |
| `starts_on`, `purchased_on`, `started_on`, `finished_on`, `platinum_on`      | nullable, date, after_or_equal:1950-01-01, before_or_equal:today    | CA-0.5, CA-9.9, CA-10.7                   |
| `ends_on`                                                                    | nullable, date, after_or_equal:1950-01-01                           | CA-0.5, CA-7.6, CA-7.12                   |
| `game_id`, `platform_id`                                                     | required, exists                                                    | CA-9.3, CA-9.4                            |
| `access`                                                                     | required, enum `Access`                                             | CA-9.3                                    |
| `subscription_id`                                                            | nullable, exists solo entre las suscripciones del usuario           | CA-9.4, CA-9.18                           |
| `collection_id`                                                              | nullable, exists en games                                           | CA-9.4                                    |
| `priority` / `rating`                                                        | nullable, integer, between:1,3 / between:1,5                        | CA-9.10                                   |
| `note`                                                                       | nullable, string, max:500                                           | CA-9.11                                   |
| `status`                                                                     | nullable (null → pending), enum `Status`                            | CA-10.2, CA-10.3                          |
| `hours_played`                                                               | nullable, numeric, between:0,999, decimal:0,1                       | CA-10.5, CA-0.2                           |
| `completion_percent`, `platinum_percent`                                     | nullable, integer, between:0,100                                    | CA-10.6, CA-0.2                           |

### 4.4 Operaciones

| Operación                                                       | Entrada                                                                  | Devuelve                                                  | Rechaza con                                                                                                                                                                                                                                      | Cubre                                          |
| --------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| `Catalogs::create(clase, datos)`                                | uno de los seis catálogos; `name` y los campos de su tabla; servicios: `platform_ids` | el elemento                                    | formatos, `duplicate_name`, `duplicate_minutes`                                                                                                                                                                                                  | RF-1, RF-2, RF-4, RF-5, RF-6, CA-7.7, CA-7.8   |
| `Catalogs::update(elemento, cambios)`                           | cambios parciales                                                        | el elemento                                               | lo anterior y `platform_in_use`                                                                                                                                                                                                                  | CA-1.3, CA-4.5, CA-7.9                         |
| `Catalogs::delete(elemento)`                                    | —                                                                        | —                                                         | `in_use`                                                                                                                                                                                                                                         | RF-11                                          |
| `Catalogs::retire(servicio)`, `Catalogs::reactivate(servicio)`  | —                                                                        | el servicio                                               | —                                                                                                                                                                                                                                                | CA-7.13, CA-7.15                               |
| `Catalogs::sessionLengths()`                                    | —                                                                        | las categorías en orden                                   | —                                                                                                                                                                                                                                                | CA-4.2                                         |
| `Games::create(datos)`, `Games::update(juego, cambios)`         | campos de `games`, `genre_ids`, `tag_ids`, `contained_game_ids`, `cover` | el juego                                                  | formatos, `month_without_year`, `future_release`, `duplicate_title`, `platinum_below_finish`, `cover_type`, `cover_too_large`, `self_contained`, `nested_collection`, `game_has_copies`, `played_through_collection`                                   | RF-6, RF-8, RF-14                              |
| `Games::delete(juego)`                                          | —                                                                        | —                                                         | `in_use`                                                                                                                                                                                                                                         | RF-11                                          |
| `OwnedPlatforms::own(usuario, plataforma)`, `disown(…)`         | —                                                                        | —                                                         | nunca rechaza                                                                                                                                                                                                                                    | RF-3                                           |
| `Subscriptions::create(usuario, datos)`, `update(s, cambios)`   | `subscription_service_id`, `starts_on`, `ends_on`                        | la suscripción                                            | formatos, `date_order`, `duplicate_subscription`, `service_retired`, `subscription_has_copies`                                                                                                                                                   | RF-7                                           |
| `Subscriptions::delete(s)`                                      | —                                                                        | —                                                         | `in_use`                                                                                                                                                                                                                                         | RF-11                                          |
| `Subscriptions::isActive(s)`                                    | —                                                                        | sí o no                                                   | —                                                                                                                                                                                                                                                | CA-7.5, CA-7.6, CA-7.12                        |
| `Copies::create(usuario, datos)`, `update(ejemplar, cambios)`   | campos de `copies` salvo `user_id` y `archived_on`                       | el ejemplar; los demás de su colección quedan actualizados | formatos, `copy_of_collection`, `duplicate_copy`, `platform_not_owned`, `subscription_required`, `subscription_not_allowed`, `purchase_date_not_allowed`, `platform_not_in_service`, `sell_requires_physical`, `sold_requires_physical`, `collection_lacks_game`, `date_order`, `already_sold`, `purchase_mismatch` | RF-9, RF-10, CA-14.7 a CA-14.10                |
| `Copies::archive(ejemplar)`, `Copies::restore(ejemplar)`        | —                                                                        | el ejemplar                                               | `already_archived`, `not_archived`                                                                                                                                                                                                               | RF-13                                          |
| `Copies::library(usuario)`, `Copies::archived(usuario)`         | —                                                                        | lista de ejemplares                                       | —                                                                                                                                                                                                                                                | CA-13.3, CA-13.7                               |
| `Input::validate(entrada, reglas, parcial)`                     | —                                                                        | datos validados y recortados                              | formatos                                                                                                                                                                                                                                         | CA-0.1, CA-0.2                                 |
| `Input::key(texto)`                                             | —                                                                        | clave normalizada                                         | —                                                                                                                                                                                                                                                | CA-1.2, CA-8.11                                |

### 4.5 Códigos de regla propios

| Código                      | Campo                                         | Cuándo                                                                  | Cubre             |
| --------------------------- | --------------------------------------------- | ----------------------------------------------------------------------- | ----------------- |
| `duplicate_name`            | `name`                                        | otro elemento del catálogo tiene la misma clave                         | CA-1.2            |
| `duplicate_minutes`         | `minutes`                                     | otra categoría con esa duración, o ya hay una sin duración              | CA-4.3, CA-4.4    |
| `platform_in_use`           | `platform_ids`                                | se quita una plataforma que usa un ejemplar por suscripción al servicio | CA-7.9            |
| `date_order`                | `starts_on`, `finished_on`, `platinum_on`     | una fecha queda antes de la que debe precederla                         | CA-7.3, CA-10.8   |
| `duplicate_subscription`    | `subscription_service_id`                     | el usuario ya tiene una suscripción a ese servicio                      | CA-7.4            |
| `subscription_has_copies`   | `subscription_service_id`                     | cambio de servicio de una suscripción con ejemplares                    | CA-7.10           |
| `service_retired`           | `subscription_service_id`                     | crear una suscripción a un servicio retirado o pasarla a uno            | CA-7.14           |
| `month_without_year`        | `release_year`                                | mes de lanzamiento sin año                                              | CA-8.7            |
| `future_release`            | `release_year`, `release_month`               | lanzamiento posterior al año o al mes actual                            | CA-8.9            |
| `duplicate_title`           | `title`                                       | misma clave de título y mismo año, o sin año en alguno de los dos       | CA-8.11           |
| `platinum_below_finish`     | `hours_to_platinum`                           | menos horas para el platino que para los créditos                       | CA-8.12           |
| `cover_type`                | `cover`                                       | no es JPEG, PNG ni WebP                                                 | CA-8.13           |
| `cover_too_large`           | `cover`                                       | ocupa más de 2 MiB                                                      | CA-8.13           |
| `duplicate_copy`            | `game_id`                                     | el usuario ya tiene un ejemplar del juego, aunque esté archivado        | CA-9.5            |
| `subscription_required`     | `subscription_id`                             | acceso por suscripción sin suscripción                                  | CA-9.6            |
| `subscription_not_allowed`  | `subscription_id`                             | suscripción con acceso físico o digital                                 | CA-9.7            |
| `sell_requires_physical`    | `wants_to_sell`                               | "quiere venderlo" sin acceso físico                                     | CA-9.8            |
| `platform_not_owned`        | `platform_id`                                 | plataforma no poseída al crear el ejemplar o al cambiarla               | CA-9.13           |
| `platform_not_in_service`   | `platform_id`                                 | plataforma que no está entre las del servicio de la suscripción         | CA-9.15           |
| `collection_lacks_game`     | `collection_id`                               | la colección no contiene el juego del ejemplar                          | CA-9.17           |
| `purchase_date_not_allowed` | `purchased_on`                                | fecha de compra con acceso por suscripción                              | CA-9.19           |
| `sold_requires_physical`    | `status`                                      | Vendido sin acceso físico                                               | CA-10.4           |
| `already_sold`              | `wants_to_sell`                               | "quiere venderlo" en un ejemplar que ya estaba Vendido                  | CA-10.13          |
| `in_use`                    | `id`                                          | borrar un elemento en uso                                               | CA-11.1, CA-13.5  |
| `already_archived`          | `archived_on`                                 | archivar un ejemplar archivado                                          | CA-13.4           |
| `not_archived`              | `archived_on`                                 | restaurar un ejemplar que no está archivado                             | CA-13.4           |
| `played_through_collection` | `contained_game_ids`                          | quitar un juego cuyo ejemplar se juega a través de la colección         | CA-14.5           |
| `self_contained`            | `contained_game_ids`                          | añadir un juego a sí mismo                                              | CA-14.6           |
| `nested_collection`         | `contained_game_ids`                          | añadir una colección, o añadir juegos a uno que está en una colección   | CA-14.6           |
| `copy_of_collection`        | `game_id`                                     | ejemplar de una colección                                               | CA-14.7           |
| `game_has_copies`           | `contained_game_ids`                          | añadir juegos a un juego que tiene ejemplares                           | CA-14.7           |
| `purchase_mismatch`         | el primer dato de compra distinto             | datos de compra distintos de los de otro ejemplar de la colección       | CA-14.8           |

## 5. Decisiones

### 5.1 Técnicas

| #   | Decisión                                                                                                                       | Por qué                                                                                                                                                                                         | Alternativa descartada                                                                                                                                                              | Cubre                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| D1  | Una clase sin estado por agregado (`Catalogs`, `Games`, `OwnedPlatforms`, `Subscriptions`, `Copies`), con un método por operación | Las reglas de cada agregado quedan juntas y se prueban sin HTTP, con cinco ficheros                                                                                                             | Una clase por caso de uso (unas 20, sin ganancia); observers o eventos de Eloquent (reglas escondidas en `app/Models`, difíciles de convertir en un rechazo explicable)              | Principio 3, RNF-3, RNF-8   |
| D2  | `Validator` de Laravel para el formato de cada campo; código propio para las reglas entre campos o entidades, sobre el modelo ya rellenado | El Validator viene con el framework y resuelve bien los límites (decimales, fechas, longitud multibyte); las reglas cruzadas necesitan el estado completo, que el Validator no ve en un update parcial | `FormRequest` (vive en `Illuminate\Http` y solo existe en peticiones HTTP); reglas cruzadas del Validator como `required_with` o `prohibited_if`, que fallan en un update parcial     | RF-0, RNF-3                 |
| D3  | Todo rechazo es `RuleViolation`, subclase de `ValidationException`, con `field` y `rule`                                         | Una sola forma de rechazar; la futura pantalla recibe `$errors` de Laravel sin código extra; los tests comprueban el código de la regla, no el texto                                            | Excepción propia sin heredar (la pantalla tendría que traducirla); comprobar mensajes en los tests (se rompen al cambiar la redacción)                                                | CA-0.8, RNF-5               |
| D4  | Mensajes como `__('rules.<código>')`; los textos en español los aporta la spec de la pantalla                                   | RNF-5 deja la presentación a esa spec, y ponerlos ya obliga a cambiar `APP_LOCALE` en `.env` (hoy `en`), que no se toca sin petición                                                             | Redactarlos ya en español                                                                                                                                                           | RNF-5, principio 6          |
| D5  | Columnas `name_key` y `title_key` = minúsculas de `Str::transliterate(texto)`, con índice único                                 | Es del framework, no necesita `intl` (verificado: solo lo usa en modo estricto) y conserva los alfabetos no latinos. Techo: también iguala otros alfabetos y la ñ ("Мир" = "Mir", "Año" = "Ano"); si llega a molestar, `Normalizer` con `intl` | `Normalizer` de `intl` (las imágenes oficiales de PHP, base de `dunglas/frankenphp`, no la traen: habría que añadirla al `Dockerfile`); `Str::ascii` (borra lo no latino: "ファイナルファンタジー VII" y "ドラゴンクエスト VII" dan " vii"); `COLLATE NOCASE` (solo ASCII) | CA-1.2, CA-8.11             |
| D6  | Borrado: comprobación previa en la capa de negocio y FK `restrict` o `cascade`                                                  | Decidido en la spec (§10): rechazo explicable y la BD como red                                                                                                                                  | Capturar el error de FK de SQLite (no dice qué uso bloquea el borrado)                                                                                                               | RF-11                       |
| D7  | Zona `Europe/Madrid` en `config/app.php` y `today()` de Laravel; los tests congelan el tiempo con `travelTo`                    | Zona decidida en la spec (§10); Laravel ya sabe congelar el reloj                                                                                                                               | Una clase de reloj propia                                                                                                                                                           | CA-0.4, CA-0.5              |
| D8  | La carga inicial crea las filas con modelos Eloquent dentro de la migración                                                    | Principio 5 ("mediante Eloquent") y rellena `created_at` y `updated_at` sola (RNF-6)                                                                                                             | `DB::table()->insert` (no le afectarían cambios futuros de los modelos, pero exige poner las fechas a mano y no es Eloquent); seeders (descartados en la spec, §10)                    | RF-12                       |
| D9  | Acceso y estado como enums de PHP con valor de texto y columna `enum` (en SQLite, un `CHECK`)                                   | Son listas fijas con reglas (spec §1) y la BD rechaza los valores fuera de la lista                                                                                                              | Tablas de catálogo                                                                                                                                                                  | RF-9, RF-10, RNF-3          |
| D10 | Una colección es un juego con filas en `collection_game`; que es colección se deduce                                            | La spec define la colección como un juego que "sin juegos es un juego normal"; un indicador aparte podría desincronizarse                                                                        | Tabla `collections` o columna `is_collection`                                                                                                                                       | RF-14                       |
| D11 | Portada en `game_covers` (spec §10): entra como bytes, el tipo se detecta por el contenido con `finfo` y 2 MB = 2 MiB             | La capa de negocio no puede recibir un `UploadedFile` (`Illuminate\Http`), y `finfo` no se fía de la extensión ni de lo que diga el navegador                                                     | Regla `mimes` del Validator sobre un `UploadedFile`                                                                                                                                  | CA-8.13                     |
| D12 | `update` parcial: solo cambia lo enviado (regla `sometimes`) y las reglas propias miran el modelo completo                       | Permite cambiar un dato sin reenviar el resto, y las reglas cruzadas siguen viendo el estado final                                                                                              | Reemplazo completo (un campo omitido se vaciaría)                                                                                                                                   | RF-0, CA-9.12               |
| D13 | Pivotes con `id` y fechas (`withTimestamps`)                                                                                    | RNF-6 lo exige también para las asociaciones                                                                                                                                                    | Pivote con clave compuesta (lo habitual en Laravel)                                                                                                                                 | RNF-6, CA-0.9               |
| D14 | Las operaciones con datos personales reciben el `User`                                                                          | RNF-2 sin login en el MVP                                                                                                                                                                       | `Auth::user()` dentro de la capa (no hay sesión y la ataría al HTTP)                                                                                                                  | RNF-2                       |
| D15 | Modelos con `#[Unguarded]`; la capa solo les pasa lo que devuelve `validated()`                                                  | El Validator ya define qué campos entran; `user_id`, `archived_on` y las claves no tienen regla, así que no se pueden colar                                                                       | `$fillable` en cada modelo (repite esa lista)                                                                                                                                       | RNF-3                       |
| D16 | Horas en columna decimal (REAL en SQLite), leídas como `float`                                                                  | Con un decimal y hasta 999 no hay error visible, y el sugeridor operará con números                                                                                                              | Entero en décimas (exacto, pero incómodo en cada lectura)                                                                                                                           | CA-0.2, RF-8, RF-10         |
| D17 | La BD refuerza NOT NULL, FK, índices únicos y el `CHECK` de los enums; rangos y longitudes, solo la capa de negocio               | RNF-3 pide a la BD solo lo estructural; SQLite no aplica longitudes y el Blueprint de Laravel no crea `CHECK` de rango                                                                            | `CHECK` o triggers escritos a mano                                                                                                                                                   | RNF-3                       |
| D18 | Tests contra la capa de negocio con `RefreshDatabase`, datos creados con la propia capa y el CA en el nombre del test             | Cada test parte de la carga inicial (spec §10), los datos de prueba cumplen las reglas y la trazabilidad CA → test se comprueba con grep                                                         | Factorías para cada modelo (se saltan las reglas); tests HTTP (no hay pantallas)                                                                                                    | Principio 4, RNF-8          |

### 5.2 De interpretación

Ambigüedades de la spec resueltas sin cambiarla. Si alguna no encaja, se corrige aquí antes de escribir `tasks.md`.

- **I1.** En un `update`, lo no enviado no cambia; un sí/no o `status` enviado a null vuelve a su valor por defecto (CA-0.3). La pantalla deberá enviar siempre el valor de cada casilla.
- **I2.** Retirar un servicio ya retirado vuelve a poner la fecha de hoy, y reactivar uno activo no hace nada: la spec no pide rechazarlo, a diferencia de CA-13.4.
- **I3.** Marcar una plataforma ya poseída, o desmarcar una que no lo está, no hace nada.
- **I4.** CA-10.12 se aplica también al crear un ejemplar Vendido. CA-10.13 solo rechaza si el ejemplar ya era Vendido antes de la operación y lo sigue siendo, así que se puede deshacer un Vendido y marcar "quiere venderlo" a la vez.
- **I5.** CA-14.10 se aplica siempre que el ejemplar pasa a Vendido, también si se crea Vendido en una colección donde ya hay ejemplares.
- **I6.** "Los demás ejemplares del usuario en esa colección" incluyen los archivados. Si alguno incumple una regla tras propagar el cambio (por ejemplo, uno Vendido recibiría "quiere venderlo"), se rechaza la operación entera.
- **I7.** CA-14.8 se comprueba al crear el ejemplar o al cambiarlo a una colección; si ya estaba en ella, el cambio se propaga (CA-14.9).
- **I8.** La suscripción de otro usuario (CA-9.18) se rechaza con la regla `exists`, como si no existiera, para no revelar datos ajenos.
- **I9.** CA-9.5, CA-9.15, CA-9.17 y la parte de CA-14.7 sobre ejemplares de colecciones se comprueban en cada guardado, porque CA-7.9, CA-14.5 y CA-14.7 impiden que dejen de cumplirse. La posesión (CA-9.13) solo se comprueba al crear o al cambiar de plataforma (CA-3.4, CA-13.6). Se puede cambiar el juego de un ejemplar, con esas mismas comprobaciones.
- **I10.** Usuario del MVP: nombre "Administrador", correo `admin@play-next.local` y una contraseña aleatoria, que no sirve para nada hasta la spec de usuarios.
- **I11.** CA-12.7 cuenta también la tabla `users`. El `down()` de la carga no hace nada; para repetirla se usa `migrate:fresh`.

## 6. Estrategia de tests

### 6.1 Niveles [principio 4, RNF-8]

- **Feature** (`tests/Feature/DbSchema/`): llaman a la capa de negocio sobre SQLite en memoria (ya configurada en `phpunit.xml`), sin HTTP. Son casi todos.
- **Unit** (`tests/Unit/InputTest.php`): `Input::key` y el recorte de textos, sin base de datos.
- Ni tests HTTP ni de navegador: esta spec no tiene pantallas.

### 6.2 Organización

Un fichero por RF; cada método se llama `test_ca_<rf>_<n>_<qué comprueba>`, por ejemplo `test_ca_9_13_rejects_copy_on_platform_not_owned`.

| Fichero                         | CA                  | Notas                                                                 |
| ------------------------------- | ------------------- | --------------------------------------------------------------------- |
| `Rf00GeneralRulesTest`          | CA-0.1 a CA-0.9     | data provider con un caso por fila de la tabla de formatos de CA-0.2  |
| `Rf01CatalogRulesTest`          | CA-1.1 a CA-1.3     | data provider con los seis catálogos                                  |
| `Rf02PlatformsTest`             | CA-2.1 a CA-2.3     | las cuatro combinaciones de atributos                                 |
| `Rf03OwnedPlatformsTest`        | CA-3.1 a CA-3.4     |                                                                       |
| `Rf04SessionLengthsTest`        | CA-4.1 a CA-4.5     |                                                                       |
| `Rf05PlayStylesTest`            | CA-5.1 y CA-5.2     |                                                                       |
| `Rf06GenresAndTagsTest`         | CA-6.1 a CA-6.4     |                                                                       |
| `Rf07SubscriptionsTest`         | CA-7.1 a CA-7.15    | segundo usuario en CA-7.4                                             |
| `Rf08GamesTest`                 | CA-8.1 a CA-8.13    | imágenes de prueba en base64                                          |
| `Rf09CopyDataTest`              | CA-9.1 a CA-9.19    | segundo usuario en CA-9.5 y CA-9.18                                   |
| `Rf10CopyProgressTest`          | CA-10.1 a CA-10.13  |                                                                       |
| `Rf11DeletionsTest`             | CA-11.1 y CA-11.2   | data provider con cada fila de la tabla de RF-11                      |
| `Rf12InitialDataTest`           | CA-12.1 a CA-12.8   | lee lo que dejó la migración, sin preparar nada                       |
| `Rf13ArchiveTest`               | CA-13.1 a CA-13.7   |                                                                       |
| `Rf14CollectionsTest`           | CA-14.1 a CA-14.10  |                                                                       |
| `Fixtures` (trait)              | —                   | creación de datos y aserciones comunes                                |

### 6.3 Preparación

- `RefreshDatabase`: cada test parte de la carga inicial, porque es una migración (spec §10).
- Trait `Fixtures`: `admin()` (el usuario de la carga), `otherUser()` (con la `UserFactory` que ya existe), `platform('PlayStation 5')` (busca en la carga), `own()`, `game()`, `subscription()` y `copy()`. Todos crean los datos con la capa de negocio, así que los datos de prueba cumplen las reglas.
- Reloj congelado en `setUp` (por ejemplo, 2026-06-15 12:00 en Madrid) para que "hoy" sea siempre el mismo.

### 6.4 Rechazos

`assertRejected(operación, campo, regla)` espera una `RuleViolation` con ese `field` y esa `rule`, y compara una foto de todas las tablas del §2.1 antes y después: todo test de rechazo comprueba también que no queda nada a medias (CA-0.7, RNF-4). Comprobar la regla, y no solo el campo, evita falsos positivos; por ejemplo, que CA-9.15 pase porque en realidad saltó CA-9.13.

### 6.5 Casos que necesitan preparación especial

- **CA-0.4:** a las 23:30 UTC del 1 de marzo de 2026, hoy es 2 de marzo: una compra de ese día se acepta y una del 3 se rechaza.
- **CA-0.7:** cambio en un ejemplar de colección cuyo hermano está Vendido y recibiría "quiere venderlo": no se guarda ni el ejemplar editado.
- **CA-0.9:** `travelTo` y una edición: cambia `updated_at`, también en una fila pivote.
- **CA-8.13:** JPEG, PNG y WebP mínimos en base64, un GIF para el rechazo de tipo y una cabecera PNG rellenada hasta 2 MiB + 1 byte; los bytes leídos son idénticos a los guardados.
- **CA-12.7:** con la carga ya hecha, ejecutar otra vez `up()` de su migración: lanza la excepción y las tablas no cambian.
- **RNF-2:** un segundo usuario puede suscribirse al mismo servicio (CA-7.4) y tener un ejemplar del mismo juego (CA-9.5).

### 6.6 Cierre

- Antes de cerrar, se cruzan los 117 `CA-x.y` de `spec.md` con los métodos `test_ca_x_y_*`: no puede faltar ninguno.
- Las comprobaciones de AGENTS.md: `php artisan test` en verde, `vendor/bin/pint --test` sin errores, ningún `Illuminate\Http` fuera de `app/Http` y `declare(strict_types=1);` en cada fichero PHP nuevo, también en migraciones y tests. No hace falta `npm run build`: no se tocan vistas ni assets.

## 7. Cobertura

### 7.1 Requisitos funcionales

| RF    | Clases                                     | Tablas (§2.1)                                                            | Algoritmos (§3)      | Contratos (§4)          | Tests          |
| ----- | ------------------------------------------ | ------------------------------------------------------------------------ | -------------------- | ----------------------- | -------------- |
| RF-0  | `Input`, `RuleViolation`; todas            | todas                                                                    | A1, A2, A3           | 4.1, 4.2, 4.3           | Rf00, Unit     |
| RF-1  | `Catalogs`, `Input`                        | los seis catálogos (`name`, `name_key`)                                  | A2, A4               | 4.3, 4.4, 4.5           | Rf01           |
| RF-2  | `Catalogs`                                 | `platforms`                                                              | A4                   | 4.3, 4.4                | Rf02           |
| RF-3  | `OwnedPlatforms`, `Copies`                 | `owned_platforms`                                                        | A7, A9               | 4.4                     | Rf03           |
| RF-4  | `Catalogs`                                 | `session_lengths`                                                        | A4                   | 4.3, 4.4, 4.5           | Rf04           |
| RF-5  | `Catalogs`                                 | `play_styles`                                                            | A4                   | 4.3, 4.4                | Rf05           |
| RF-6  | `Games`                                    | `genres`, `tags`, `game_genre`, `game_tag`                               | A5                   | 4.3, 4.4                | Rf06           |
| RF-7  | `Catalogs` (servicios), `Subscriptions`    | `subscription_services`, `platform_subscription_service`, `subscriptions` | A3, A4, A8          | 4.3, 4.4, 4.5           | Rf07           |
| RF-8  | `Games`                                    | `games`, `game_covers`                                                   | A2, A5               | 4.3, 4.4, 4.5           | Rf08           |
| RF-9  | `Copies`, `Access`                         | `copies`                                                                 | A9                   | 4.3, 4.4, 4.5           | Rf09           |
| RF-10 | `Copies`, `Status`                         | `copies`                                                                 | A3, A9               | 4.3, 4.4, 4.5           | Rf10           |
| RF-11 | `Catalogs`, `Games`, `Subscriptions`       | FK de todas las tablas                                                   | A11                  | 4.4, 4.5                | Rf11           |
| RF-12 | migración de carga                         | todas                                                                    | A12                  | —                       | Rf12           |
| RF-13 | `Copies`                                   | `copies.archived_on`                                                     | A10                  | 4.4, 4.5                | Rf13           |
| RF-14 | `Games`, `Copies`                          | `collection_game`, `copies.collection_id`                                | A6, A9               | 4.4, 4.5                | Rf14           |

### 7.2 Requisitos no funcionales

| RNF   | Cómo se cumple                                                                                                    |
| ----- | ----------------------------------------------------------------------------------------------------------------- |
| RNF-1 | Los catálogos son tablas: añadir, renombrar o borrar es cambiar filas (A4, A11).                                   |
| RNF-2 | `user_id` en `owned_platforms`, `subscriptions` y `copies`; la capa recibe el `User` (D14); tests con dos usuarios. |
| RNF-3 | Reglas en la capa de negocio (§3); la BD refuerza NOT NULL, FK, índices únicos y enums (D17).                       |
| RNF-4 | Se valida antes de escribir y cada operación es una transacción (A1); `assertRejected` compara la BD (§6.4).        |
| RNF-5 | `RuleViolation` con `field` y `rule` (§4.1).                                                                       |
| RNF-6 | `id`, `created_at` y `updated_at` en todas las tablas, pivotes incluidos (D13).                                    |
| RNF-7 | La carga usa los valores de la spec tal cual (A12).                                                                |
| RNF-8 | Tests Feature contra la capa de negocio, sin HTTP (§6).                                                            |

### 7.3 Constitución

| Principio               | Cómo se cumple                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. Stack mínimo y fijo  | Solo Laravel 13 (Eloquent, Validator, `Str`) y PHP 8.5 con extensiones que ya trae la imagen (`fileinfo`, `mbstring`, `pdo_sqlite`); nada nuevo (D5). |
| 2. La spec manda        | Todo deriva de la spec 001; las ambigüedades resueltas están en el §5.2 y no hay desviaciones.                                                          |
| 3. Lógica separada      | Reglas en `app/<Módulo>/`, sin `Illuminate\Http`: por eso la portada entra como bytes y no se usan `FormRequest` (D2, D11).                             |
| 4. Todo criterio tiene test | 117 CA → al menos 117 tests `test_ca_*`, cruzados al cerrar (§6.6).                                                                                |
| 5. Una sola persistencia | SQLite con Eloquent; dos migraciones nuevas y las existentes, intactas.                                                                              |
| 6. Idioma               | Identificadores en inglés (§1.3); documentación y valores de la carga, en español.                                                                      |

## 8. Fuera de este plan

- **Pantalla de gestión:** controladores, vistas, los textos en español de los rechazos (`lang/es`) y de los valores de acceso y estado, y cómo se muestran (RNF-5).
- **Sugeridor:** las horas restantes y cualquier otro cálculo de la recomendación.
- **Infraestructura** (fuera de las specs, principio 2): hoy la SQLite vive dentro del contenedor y el despliegue no ejecuta migraciones. Antes de desplegar esta spec hacen falta un volumen para la base de datos y `php artisan migrate --force` en el despliegue, como anticipa el comentario `ponytail:` del `Dockerfile`.
