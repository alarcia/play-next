# Backlog: play-next

Ideas pendientes, de más a menos prioritaria. El MVP llega hasta «Plataformas y servicios de suscripción».

### Hoja de ruta única
- Qué: quitar la «Hoja de ruta» de `docs/product.md` y hacer que `AGENTS.md` apunte a `docs/backlog.md`.
- Tamaño: cambio pequeño.
- Aplazar: caro, porque las dos listas divergen.

### Documentación en inglés y reglas de idioma
- Qué: traducir la documentación y enmendar el principio 6: documentación en inglés e interfaz multiidioma con `__()`.
- Tamaño: cambio pequeño.
- Aplazar: caro, porque lo que hay que traducir crece con cada spec y las pantallas dependen de la regla.
- Notas: el MVP se publica en español.

### Logo de la aplicación
- Qué: crear un logo y usarlo en la aplicación, el favicon y el README.
- Tamaño: cambio pequeño.
- Aplazar: barato, porque se añade o se sustituye sin rehacer nada.

### Plataformas que tienes
- Qué: marcar las plataformas en posesión, partiendo de un catálogo precargado.
- Tamaño: rebanada.
- Aplazar: caro, porque los ejemplares dependen de ellas.
- Notas: el dato pertenece a un usuario desde el principio, aunque solo haya uno.

### Alta de juegos
- Qué: crear y editar juegos con sus metadatos, duración, estilo, géneros y horas estimadas.
- Tamaño: rebanada.
- Aplazar: caro, porque es la base del modelo.
- Notas: los catálogos tienen un nombre por idioma desde su creación.

### Alta de ejemplares
- Qué: añadir y editar ejemplares y ver qué se tiene y en qué plataforma.
- Tamaño: rebanada.
- Aplazar: caro, porque el sugeridor y las estadísticas dependen de ella.
- Notas: incluye dueño, estado y fechas de inicio y fin. El glosario dice «Completado» y la referencia de datos `platinum`; prevalece el glosario.

### Suscripciones
- Qué: registrar suscripciones y usarlas como acceso de un ejemplar.
- Tamaño: rebanada.
- Aplazar: barato, porque se añade sin rehacer lo anterior.

### Sugeridor v1
- Qué: proponer juegos del backlog según las plataformas disponibles, el tiempo y el estilo de juego.
- Tamaño: rebanada.
- Aplazar: caro, porque los demás criterios dependen de él.
- Notas: propuesta para la duración: con T minutos encajan las categorías de duración menor o igual que T, y la categoría sin duración solo cuando no hay límite. Falta decidir qué hacer con los juegos sin duración o sin estilo.

### Biblioteca con filtros y ordenación
- Qué: filtrar y ordenar el listado de ejemplares.
- Tamaño: rebanada.
- Aplazar: barato.

### Catálogos de juego
- Qué: gestionar duraciones, estilos, géneros y etiquetas, con su nombre en cada idioma.
- Tamaño: rebanada.
- Aplazar: barato, porque hay seeders.

### Plataformas y servicios de suscripción
- Qué: gestionar ambos catálogos y retirar o reactivar servicios sin borrar suscripciones.
- Tamaño: rebanada.
- Aplazar: barato, porque hay seeders.

### Importación desde formato propio
- Qué: importar la biblioteca desde un JSON y ofrecer un prompt para que una IA lo genere.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: el formato es un contrato público.

### Autocompletar juegos
- Qué: obtener y actualizar metadatos desde una fuente externa.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: fuente por decidir; la actualización debe respetar las correcciones manuales.

### Portada
- Qué: una imagen por juego.
- Tamaño: rebanada.
- Aplazar: barato.

### Horas de HLTB
- Qué: obtener automáticamente las horas estimadas.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: falta comprobar que exista una vía de acceso permitida.

### Archivar y no recomendar
- Qué: archivar y restaurar ejemplares y excluir de las sugerencias los no recomendables.
- Tamaño: rebanada.
- Aplazar: barato.

### Cercanía a terminar o completar
- Qué: registrar el progreso y priorizar lo que está cerca de terminarse o completarse.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: las horas restantes no se guardan, se calculan. Falta decidir qué pasa si faltan datos o si las jugadas superan las estimadas.

### Prioridad manual
- Qué: prioridad de 1 a 3 que pesa mucho en el sugeridor.
- Tamaño: rebanada.
- Aplazar: barato.

### Suscripciones que caducan
- Qué: priorizar los juegos de suscripciones próximas a terminar.
- Tamaño: cambio pequeño.
- Aplazar: barato.
- Notas: las suscripciones sin fecha de fin no cuentan. Falta decidir qué hacer con los ejemplares de una suscripción caducada.

### Físicos para vender
- Qué: marcar los físicos que se quieren vender y priorizar los más recientes, que se suponen más valiosos.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: los vendidos no se proponen, pero cuentan para las estadísticas.

### Inglés y selector de idioma
- Qué: traducir la interfaz y los catálogos de serie y permitir elegir idioma.
- Tamaño: rebanada.
- Aplazar: barato, con los textos ya en `__()`.

### Principio de seguridad y operación
- Qué: añadirlo a la constitución antes de abrir la aplicación a más personas.
- Tamaño: cambio pequeño.
- Aplazar: caro, porque el inicio de sesión depende de él.

### Inicio de sesión
- Qué: acceso autenticado.
- Tamaño: rebanada.
- Aplazar: barato.

### Varios usuarios y roles
- Qué: datos propios por usuario y permisos de administrador.
- Tamaño: rebanada.
- Aplazar: barato, con el dueño del dato ya guardado.

### Antigüedad de la compra y novedad
- Qué: priorizar las compras antiguas, con la novedad como criterio opcional.
- Tamaño: cambio pequeño.
- Aplazar: barato.
- Notas: propuesta: novedad desactivada por defecto. Usa la fecha de lanzamiento (año y, si lo hay, mes) y la de compra.

### Landing
- Qué: página pública que explica el producto.
- Tamaño: cambio pequeño.
- Aplazar: barato.

### Tutorial
- Qué: guía de primeros pasos para un usuario nuevo.
- Tamaño: rebanada.
- Aplazar: barato.

### Auditoría
- Qué: registrar quién cambió qué y cuándo.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: necesita usuarios. Lo anterior a su puesta en marcha no queda registrado.

### Estadísticas de juego
- Qué: juegos terminados desde que se usa play-next y otros datos y valoraciones del historial.
- Tamaño: rebanada.
- Aplazar: barato.

### Colecciones
- Qué: juegos que contienen otros, con ejemplares que comparten los datos de compra.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: la colección no tiene ejemplar propio; se llega a ella desde el ejemplar del juego.

### Colecciones en el sugeridor
- Qué: indicar qué colección abrir y a qué juego de dentro jugar.
- Tamaño: cambio pequeño.
- Aplazar: barato.

### Pesos configurables
- Qué: ajustar los criterios según el tipo de jugador; por ejemplo, jugar en portátil salvo para terminar algo que solo se tiene en PS5.
- Tamaño: rebanada.
- Aplazar: barato.

### Importación desde otras páginas
- Qué: importar la biblioteca desde servicios externos.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: páginas por decidir; cada una puede ser una entrada.

### Catálogo de cada suscripción
- Qué: cargar los juegos de cada suscripción desde una fuente externa.
- Tamaño: rebanada.
- Aplazar: barato.

### Varias portadas
- Qué: portadas por plataforma o idioma.
- Tamaño: rebanada.
- Aplazar: barato.
- Notas: choca con «no gestiona ediciones»; habrá que actualizar `docs/product.md`.
