# Producto: play-next

Este documento recoge la visión estable del producto y su vocabulario. Las decisiones concretas se toman en las specs. Si una spec cambia algo de lo que dice este documento, hay que actualizarlo en la misma tarea.

## Propósito

play-next recomienda qué juego jugar en cada momento con un fin: **reducir el backlog**. Eso significa terminar los juegos empezados, dar salida a las compras antiguas, aprovechar las suscripciones antes de que caduquen, vender cuanto antes los juegos físicos que ya no se quieren y, de paso, comprar menos juegos.

play-next **no es un gestor de colecciones**. Puedes guardar un juego solo por tenerlo, marcándolo como no recomendable, pero la aplicación no gestiona copias, ediciones ni precios.

## Usuarios

- **MVP:** un único usuario con todos los permisos, que también es el administrador.
- **Futuro (spec propia):**
  - El **administrador** añade los juegos (también las colecciones), es el único que edita su información y gestiona los catálogos: plataformas, categorías de duración, estilos de juego, géneros, etiquetas y servicios de suscripción.
  - El **usuario** añade ejemplares a su biblioteca y los edita, registra sus suscripciones y marca qué plataformas tiene. Su puntuación de cada juego es privada.

## Cómo se elige un juego

Estos son los criterios que tiene en cuenta la recomendación, sin orden de importancia. Cómo se combinan lo define la spec del sugeridor, con pesos configurables según el tipo de jugador; por ejemplo, alguien que prefiere jugar siempre en portátil, salvo que quiera terminar un juego que solo tiene en PS5. Nunca se proponen los ejemplares archivados, los vendidos ni los marcados como no recomendables. Un juego que se juega a través de una colección se propone indicando qué colección abrir.

1. **Plataformas disponibles.** De las que tienes, cuáles puedes usar ahora. Si la TV está ocupada, se descartan las que la necesitan; fuera de casa, solo cuentan las portátiles que llevas encima. A veces solo hay una, como el Mac en un descanso del trabajo.
2. **Tiempo disponible.** Los juegos se clasifican en categorías de duración de sesión.
3. **Estilo de juego.** Por la noche o en la cama apetece algo tranquilo, no un shooter intenso.
4. **Cercanía a terminarlo o platinarlo.** Se priorizan los juegos a los que les quedan pocas horas hasta los créditos, o hasta el platino si lo quieres, según las horas estimadas y las jugadas o el porcentaje.
5. **Prioridad manual.** Lo que te apetece o te quieres obligar a jugar. Pesa mucho.
6. **Suscripciones que caducan.** Los juegos a los que solo accedes por una suscripción, antes de que esta termine.
7. **Juegos físicos para vender.** Pierden valor cada día que pasa. Se supone que los más recientes valen más.
8. **Antigüedad de la compra.** Los juegos comprados hace tiempo.
9. **Novedad.** Se puede activar o desactivar. Priorizar lo recién lanzado o recién comprado va contra la idea de terminar lo empezado, pero a veces conviene: para estar en la conversación, para vender un juego físico antes de que pierda valor o para probar algo distinto que desatasque la decisión.

## Principios de producto

- **Solo juegos que ya tienes.** No hay lista de deseos ni juegos sin publicar: uno de los objetivos es comprar menos.
- **Catálogos editables, listas fijas donde hay reglas.** Plataformas, categorías de duración, estilos, géneros, etiquetas y servicios de suscripción se editan como datos. El acceso y el estado de un ejemplar son listas fijas, porque hay reglas que dependen de sus valores.
- **La disponibilidad se indica en el momento.** Al pedir una recomendación se dice qué plataformas hay a mano. No se guardan escenarios, porque hay demasiadas combinaciones.
- **Se confía en el usuario, con dos comprobaciones.** No se comprueba que un juego esté de verdad incluido en una suscripción ni que funcione en la plataforma elegida (retrocompatibilidad, emulación). Solo se comprueba que el usuario tenga la plataforma y que la suscripción se pueda usar en ella.
- **Nada de tu biblioteca se pierde.** Quitar un ejemplar de la biblioteca es archivarlo, y se puede restaurar. Los elementos de catálogo sí se pueden borrar para corregir errores, si ningún dato depende de ellos.

## Glosario

- **Backlog:** ejemplares recomendables de tu biblioteca en estado Pendiente o Jugando, más los Terminados que quieres platinar.
- **Biblioteca:** tus ejemplares no archivados.
- **Juego:** la obra en sí, con los datos comunes a cualquiera (título, metadatos, clasificación y horas estimadas). Lo da de alta y lo edita el administrador.
- **Ejemplar:** tu relación con un juego: en qué plataforma lo juegas, cómo accedes a él, su estado, tu progreso, tu prioridad, tu nota y tu puntuación.
- **Colección:** juego que contiene otros juegos: un recopilatorio que se compra y se ejecuta como un solo producto, como la Castlevania Advance Collection. Cada juego de dentro sigue siendo un juego, con su propio ejemplar, que indica la colección por la que se juega.
- **Partida:** una sesión de juego. No es lo mismo que un ejemplar.
- **Acceso:** cómo tienes un ejemplar: físico, digital o por suscripción, uno solo. Si lo tienes para siempre, la suscripción da igual. El físico es el único que se puede vender.
- **Plataforma:** dispositivo en el que se juega. Puede necesitar TV (PS5), ser portátil (Switch) o ninguna de las dos cosas (PC de sobremesa).
- **Plataforma original:** plataforma para la que salió el juego. Es un dato informativo; por ejemplo, Yoshi's Island es de GBA y puedes jugarlo en la Miyoo Mini Plus.
- **Plataforma en posesión:** plataforma que tienes. Solo puedes añadir ejemplares en plataformas que tienes.
- **Plataforma disponible:** plataforma que tienes y puedes usar en este momento.
- **Servicio de suscripción:** Nintendo Switch Online, PlayStation Plus, Game Pass… Cada servicio se usa en unas plataformas concretas. Si cierra o deja de mantenerse, se retira sin borrar las suscripciones.
- **Suscripción:** tu alta en un servicio. Está activa hasta su fecha de fin; si no tiene, no caduca.
- **Categoría de duración de sesión:** categoría orientativa con el tiempo mínimo que merece la pena dedicar a una partida (flash, rápida, corta, larga, muy larga).
- **Estilo de juego:** cuánto te activa un juego, de tranquilo a intenso.
- **Género:** tipo de juego (plataformas, rol, terror…). Un juego tiene como mucho dos. Es un metadato y no decide qué jugar.
- **Etiqueta:** rasgo descriptivo del juego que no cubren ni el estilo, ni la duración, ni el género (cooperativo, difícil, centrado en la historia…), como las etiquetas de Steam.
- **Estado:** situación de un ejemplar: Pendiente, Jugando, Terminado, Platinado, Abandonado o Vendido.
- **Terminado:** has visto los créditos.
- **Platino:** completar un juego al 100 %, tenga o no trofeos o logros.
- **Prioridad manual:** de 1 a 3, cuánto quieres jugar un juego ahora.
- **Recomendable:** ejemplar que el sugeridor puede proponer. Si lo marcas como no recomendable, sigue en tu biblioteca, pero no se te propone.
- **Archivado:** ejemplar dado de baja. Sale de tu biblioteca, conserva sus datos y se puede restaurar.
- **HLTB:** HowLongToBeat, de donde salen las horas estimadas hasta los créditos y hasta el platino.

## Recorrido previsto

- **MVP:** esquema de datos, pantalla de gestión y sugeridor.
- **Después:** varios usuarios con roles y permisos; luego, la auditoría de todos los cambios; estadísticas y valoraciones a partir del historial.
- **Ideas sin fecha:** obtener automáticamente los datos de HLTB; autocompletar juegos y cargar el catálogo de cada suscripción desde una fuente externa.
