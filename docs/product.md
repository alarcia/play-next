# Producto: play-next

## Propósito

play-next recomienda qué juego de tu biblioteca jugar en cada momento con un fin: **reducir el backlog**. Eso significa terminar lo empezado, dar salida a las compras antiguas, aprovechar las suscripciones antes de que caduquen, vender pronto los juegos físicos que ya no quieres y, de paso, comprar menos. Para elegir tiene en cuenta las plataformas que tienes a mano, el tiempo disponible, el estilo de juego que te apetece, lo cerca que estás de terminarlo o completarlo, tu prioridad, las suscripciones que caducan, los físicos por vender, la antigüedad de la compra y, si quieres, la novedad. **No es una herramienta de coleccionismo ni una lista de deseos:** no gestiona ediciones ni precios, ni juegos sin publicar.

## Identidad visual

El logo combina un triángulo de reproducción con bloques ascendentes: elegir qué jugar y avanzar en el backlog. La paleta usa azul profundo (`#274760`) y arena cálida (`#B98B5A`), con formas geométricas planas; usa el logo bicolor sobre fondos claros y la variante monocroma arena sobre fondos oscuros. La interfaz usa actualmente Instrument Sans.

## Usuarios

- **Ahora (MVP):** un único usuario, que también es el administrador, sin registro ni inicio de sesión.
- **Más adelante:** unos pocos usuarios, cada uno con sus datos. El **administrador** da de alta y edita los juegos (también las colecciones) y gestiona los catálogos; cada **usuario** gestiona su biblioteca, sus suscripciones y sus plataformas, y su puntuación de cada juego es privada.

## Principios de producto

- **Solo juegos que ya tienes.** No hay lista de deseos ni juegos sin publicar: uno de los objetivos es comprar menos.
- **Catálogos editables, listas fijas donde hay reglas.** Plataformas, categorías de duración, estilos, géneros, etiquetas y servicios de suscripción son datos editables; el acceso y el estado de un ejemplar son listas fijas, porque hay reglas que dependen de sus valores.
- **La disponibilidad se indica en el momento.** Al pedir una recomendación se dice qué plataformas hay a mano; no se guardan escenarios, porque hay demasiadas combinaciones.
- **Se confía en el usuario, con dos comprobaciones.** Solo se comprueba que tenga la plataforma y que la suscripción se pueda usar en ella; no que el juego esté de verdad en la suscripción ni que funcione en esa plataforma.
- **Nada de tu biblioteca se pierde.** Quitar un ejemplar es archivarlo, y se puede restaurar. Un elemento de catálogo solo se borra si ningún dato depende de él.

## Glosario

- **Juego** (`Game`): la obra en sí, con los datos comunes a cualquiera: título, metadatos, clasificación y horas estimadas.
- **Colección** (`Game` con `contents`): juego que contiene otros y se compra y ejecuta como uno solo, como la Castlevania Advance Collection. Cada juego de dentro tiene su propio ejemplar, que indica la colección por la que se juega.
- **Ejemplar** (`Copy`): tu relación con un juego: en qué plataforma lo juegas, cómo accedes a él, su estado, tu progreso, tu prioridad, tu nota y tu puntuación.
- **Biblioteca:** tus ejemplares no archivados.
- **Backlog:** ejemplares recomendables de tu biblioteca en estado Pendiente o Jugando, más los Terminados que quieres completar.
- **Partida:** una sesión de juego. No es lo mismo que un ejemplar.
- **Acceso** (`Access`): cómo tienes un ejemplar: físico, digital o por suscripción, uno solo. Si lo tienes en propiedad, la suscripción da igual. Solo el físico se puede vender.
- **Plataforma** (`Platform`): dispositivo en el que se juega. Puede necesitar TV (`needs_tv`, como la PS5), ser portátil (`portable`, como la Switch) o ninguna de las dos (PC de sobremesa).
- **Plataforma original** (`original_platform_id`): plataforma para la que salió el juego. Es informativa: Yoshi's Island es de GBA y puedes jugarlo en la Miyoo Mini Plus.
- **Plataforma en posesión** (`ownedPlatforms`): plataforma que tienes. Solo puedes añadir ejemplares en plataformas que tienes.
- **Plataforma disponible:** plataforma que tienes y puedes usar ahora. Con la TV ocupada no cuentan las que la necesitan; fuera de casa, solo las portátiles que llevas encima.
- **Servicio de suscripción** (`SubscriptionService`): Nintendo Switch Online, PlayStation Plus, Game Pass… Se usa en unas plataformas concretas; si cierra, se retira sin borrar las suscripciones.
- **Suscripción** (`Subscription`): tu alta en un servicio. Está activa hasta su fecha de fin (`ends_on`); si no tiene, no caduca.
- **Categoría de duración de sesión** (`SessionLength`): tiempo mínimo que merece la pena dedicar a una partida: flash, rápida, corta, larga o muy larga.
- **Estilo de juego** (`PlayStyle`): cuánto te activa un juego, de tranquilo a intenso.
- **Género** (`Genre`): tipo de juego (plataformas, rol, terror…). Como mucho dos por juego; es un metadato y no decide qué jugar.
- **Etiqueta** (`Tag`): rasgo que no cubren el estilo, la duración ni el género (cooperativo, difícil, centrado en la historia…), como las etiquetas de Steam.
- **Estado** (`Status`): Pendiente, Jugando, Terminado (has visto los créditos), Completado (al 100 %, tenga o no trofeos o logros; en PlayStation, el platino), Abandonado o Vendido.
- **Prioridad manual** (`priority`): de 1 a 3, cuánto quieres jugar un juego ahora. Pesa mucho.
- **Recomendable** (`recommendable`): ejemplar que el sugeridor puede proponer. El no recomendable sigue en tu biblioteca, pero no se propone.
- **Archivado** (`archived_on`): ejemplar dado de baja. Sale de tu biblioteca, conserva sus datos y se puede restaurar.
- **HLTB:** HowLongToBeat, de donde salen las horas estimadas hasta los créditos (`hours_to_finish`) y hasta completarlo (`hours_to_complete`).

## Hoja de ruta

### MVP

1. **Biblioteca mínima:** tus plataformas, alta y edición de juegos y ejemplares, y un listado: «lo que tengo y en qué plataforma».
2. **Sugeridor v1:** propone qué jugar del backlog según las plataformas disponibles, el tiempo y el estilo de juego.
   - Duración (propuesta): con T minutos encajan las categorías de duración menor o igual que T, y la categoría sin duración solo cuando no hay límite de tiempo. Falta decidir qué hacer con los juegos sin categoría o sin estilo.
3. **Biblioteca con filtros y ordenación.**
4. **Gestión de catálogos** desde la aplicación: plataformas, categorías de duración, estilos, géneros, etiquetas y servicios de suscripción.
   - Hasta esta rebanada, los catálogos se cargan con seeders (`php artisan db:seed`).

### Después

- **Archivar y restaurar ejemplares, y marcarlos como no recomendables.**
- **Prioridad manual** en el sugeridor.
- **Cercanía a terminar o completar**, con el progreso del ejemplar y las horas estimadas.
  - Las horas restantes no se guardan: se calculan con las horas estimadas (hasta los créditos o, si quieres completarlo, hasta el 100 %) y las horas jugadas o el porcentaje. Falta decidir qué pasa si falta un dato o si las jugadas superan las estimadas.
- **Suscripciones que caducan.**
  - Las que no tienen fecha de fin no cuentan para este criterio. Falta decidir qué hacer con los ejemplares de una suscripción caducada.
- **Físicos para vender:** se priorizan los más recientes, que se suponen más valiosos.
  - Los vendidos no se proponen, pero cuentan para las estadísticas.
- **Antigüedad de la compra y novedad.**
  - La novedad se activa o desactiva (propuesta: desactivada por defecto) y usa la fecha de lanzamiento (año y, si lo hay, mes) y la de compra. Va contra terminar lo empezado, pero a veces conviene: para estar en la conversación, vender un físico antes de que pierda valor o desatascar la decisión.
- **Colecciones en el sugeridor:** propone la colección y, dentro, el juego: «Abre la Castlevania Dominus Collection y juega a Castlevania: Dawn of Sorrow».
  - La colección no tiene ejemplar propio; se llega a ella desde el ejemplar del juego.
- **Pesos configurables** según el tipo de jugador; por ejemplo, jugar siempre en portátil salvo para terminar algo que solo tienes en PS5.
- **Varios usuarios** con roles de administrador y usuario.
  - Antes de su spec: principio de seguridad y operación en la constitución (nivel 3) y un alojamiento más estable y seguro que la Pi (VPS o hosting).
- **Auditoría:** quién cambió qué y cuándo. Necesita los usuarios.
- **Estadísticas y valoraciones** a partir del historial.

### Ideas sin fecha

- Obtener automáticamente los datos de HLTB.
- Autocompletar juegos desde una fuente externa.
- Cargar el catálogo de cada suscripción desde una fuente externa.
