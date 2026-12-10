# 001 · Esquema de datos

- **Estado:** referencia: análisis del dominio; no se implementa en bloque, cada spec toma de aquí solo lo que necesita
- **Fecha:** 2026-10-22 (revisión 5)

## 1. Contexto y objetivo

El propósito del producto, los criterios de elección y el glosario están en el documento de producto (docs/product.md).

Esta spec define **qué datos guarda play-next y qué reglas de integridad cumplen**, para que las specs posteriores (pantalla de gestión, sugeridor, usuarios y permisos) se apoyen en ellos. No define pantallas, ni qué campos se muestran u ocultan, ni el algoritmo de recomendación.

### Modelo conceptual

Regla de reparto: si dos usuarios pueden tener valores distintos para un dato, el dato es **personal**; si es igual para todos, es **común**.

| Común (igual para todos)                                           | Personal (de cada usuario) |
| ------------------------------------------------------------------ | -------------------------- |
| Juego, incluidas las colecciones                                   | Ejemplar                   |
| Plataforma                                                         | Plataforma en posesión     |
| Servicio de suscripción                                            | Suscripción                |
| Categoría de duración de sesión, estilo de juego, género, etiqueta | —                          |

Hay dos tipos de listas de valores:

- **Catálogos editables:** plataformas, categorías de duración de sesión, estilos de juego, géneros, etiquetas y servicios de suscripción. Se añaden, renombran y borran como datos.
- **Listas fijas:** el acceso y el estado de un ejemplar. No se editan, porque hay reglas que dependen de sus valores. El código identifica sus valores en inglés y la interfaz los muestra en español (RF-9 y RF-10).

## 2. Usuarios

En el MVP hay un único usuario, que además es el administrador y tiene todos los permisos. Lo crea la carga inicial (CA-12.8). No hay registro, inicio de sesión ni soporte para varios usuarios a la vez: llegarán con la spec de usuarios y permisos, que también decidirá quién puede hacer qué (el reparto previsto está en el documento de producto).

Cada dato personal (ejemplar, suscripción y plataforma en posesión) pertenece a un usuario, y las reglas de esta spec que hablan de "el usuario" se aplican por separado a cada uno. Así, el modelo permite añadir usuarios sin reestructurar los datos (RNF-2). Del usuario, esta spec solo añade si es administrador (sí/no; por defecto, no); el resto de sus datos son los de la tabla de usuarios de Laravel.

## 3. Historias de usuario

- **HU-1.** Como usuario, quiero registrar un juego con sus metadatos (plataforma original, desarrolladora, distribuidora, año y mes de lanzamiento, descripción, géneros y portada) para verlo bien presentado.
- **HU-2.** Como usuario, quiero clasificar cada juego por duración de sesión, estilo de juego y etiquetas para elegir según el tiempo que tengo y el momento del día (por ejemplo, algo tranquilo antes de dormir).
- **HU-3.** Como usuario, quiero añadir un juego a mi biblioteca indicando en cuál de mis plataformas lo voy a jugar y cómo accedo a él (físico, digital o suscripción), para que solo se me propongan juegos que puedo jugar.
- **HU-4.** Como usuario, quiero marcar qué plataformas tengo, y saber cuáles necesitan TV y cuáles son portátiles, para descartar grupos enteros cuando la TV está ocupada o estoy fuera de casa.
- **HU-5.** Como usuario, quiero registrar mis suscripciones, con su fecha de fin si la tienen, y asociarles los juegos que me interesan, para jugarlos antes de que caduquen.
- **HU-6.** Como usuario, quiero registrar el estado, las horas jugadas, el porcentaje de compleción y las fechas de cada juego, para priorizar los que tengo casi terminados y conservar un historial.
- **HU-7.** Como usuario, quiero indicar en cualquier momento que quiero platinar un juego y registrar mi progreso hacia el platino, para que se me proponga aunque ya haya visto los créditos.
- **HU-8.** Como usuario, quiero marcar los juegos físicos que quiero vender y, después, marcarlos como vendidos, para priorizarlos antes de que pierdan valor sin perder su historial.
- **HU-9.** Como usuario, quiero dar una prioridad manual a un juego para indicar lo que me apetece o me quiero obligar a jugar.
- **HU-10.** Como usuario, quiero añadir una nota y una puntuación de 1 a 5 estrellas a cada juego de mi biblioteca.
- **HU-11.** Como usuario, quiero editar los catálogos como datos, sin cambios técnicos, para ajustar la clasificación mientras depuro la aplicación.
- **HU-12.** Como usuario, quiero que el sistema me impida borrar un elemento que otro dato está usando.
- **HU-13.** Como usuario, quiero marcar un juego de mi biblioteca como no recomendable, para conservarlo sin que se me proponga.
- **HU-14.** Como usuario, quiero archivar un juego de mi biblioteca y poder restaurarlo, por si lo añadí por error o ya no lo quiero ver.
- **HU-15.** Como usuario, quiero registrar colecciones como juegos que contienen otros juegos (como la Castlevania Advance Collection) e indicar a través de cuál juego cada uno, para que se me pueda recomendar qué colección abrir.
- **HU-16.** Como administrador, quiero retirar un servicio de suscripción que deja de existir o que ya no quiero mantener, sin borrar las suscripciones de los usuarios.

## 4. Requisitos funcionales

Notación EARS:

- **Siempre:** "El sistema deberá…"
- **Evento:** "Cuando…, el sistema deberá…"
- **Estado:** "Mientras…, el sistema deberá…"
- **Situación no deseada:** "Si…, entonces el sistema deberá…"

### RF-0. Reglas generales

Se aplican a todos los datos de esta spec, salvo que un requisito diga otra cosa.

- **CA-0.1.** Cuando se guarde un texto, el sistema deberá quitarle los espacios del principio y del final; si queda vacío, se considera no informado.
- **CA-0.2.** Si se intenta guardar un dato fuera del formato de esta tabla, entonces el sistema deberá rechazarlo.

  | Dato                              | Formato                                |
  | --------------------------------- | -------------------------------------- |
  | Nombre de un elemento de catálogo | Hasta 100 caracteres                   |
  | Título de un juego                | Hasta 200 caracteres                   |
  | Desarrolladora y distribuidora    | Hasta 100 caracteres                   |
  | Descripción                       | Hasta 5.000 caracteres                 |
  | Horas estimadas y horas jugadas   | De 0 a 999, con un decimal como máximo |
  | Porcentajes                       | Entero de 0 a 100                      |
  | Duración de una categoría         | Entero mayor que 0                     |
  | Posición de un estilo             | Entero mayor que 0                     |

- **CA-0.3.** Cuando se guarde un dato sí/no sin indicarlo, el sistema deberá guardar su valor por defecto; nunca queda vacío.
- **CA-0.4.** El sistema deberá calcular el día actual en la zona horaria Europe/Madrid.
- **CA-0.5.** Si se intenta guardar una fecha anterior al 1 de enero de 1950 o posterior al día actual, entonces el sistema deberá rechazarla. La fecha de fin de una suscripción es la única que puede ser futura.
- **CA-0.6.** Cuando falte alguna de las dos fechas que compara una regla (CA-7.3 y CA-10.8), el sistema deberá aceptar el dato.
- **CA-0.7.** Si se rechaza una operación, entonces el sistema no deberá guardar ninguno de sus cambios, tampoco los que haría en otros datos.
- **CA-0.8.** Cuando el sistema rechace una operación, deberá indicar el dato afectado y la regla incumplida.
- **CA-0.9.** Cuando se cree o se modifique un elemento o una asociación, el sistema deberá registrar su fecha de creación y la de su última modificación.

### RF-1. Reglas comunes de los catálogos

Se aplican a plataformas, categorías de duración de sesión, estilos de juego, géneros, etiquetas y servicios de suscripción.

- **CA-1.1.** Si se intenta guardar un elemento de catálogo sin nombre, o con un nombre formado solo por espacios, entonces el sistema deberá rechazarlo.
- **CA-1.2.** Si se intenta guardar un elemento de catálogo con el nombre de otro del mismo catálogo, sin distinguir mayúsculas ni tildes ("PS5" y "ps5", o "Acción" y "ACCION"), entonces el sistema deberá rechazarlo.
- **CA-1.3.** Cuando se renombre un elemento de catálogo, el sistema deberá mantener todas sus asociaciones.

### RF-2. Plataformas

Cada plataforma tiene un nombre y dos atributos independientes: "necesita TV" (sí/no) y "portátil" (sí/no). Por ejemplo, la PS5 necesita TV; la Switch es portátil y se puede jugar en la TV, pero no la necesita; y el PC de sobremesa no es ninguna de las dos cosas.

- **CA-2.1.** El sistema deberá guardar para cada plataforma su nombre, si necesita TV y si es portátil.
- **CA-2.2.** Cuando se cree una plataforma sin indicar sus atributos, el sistema deberá guardar "no" en "necesita TV" y en "portátil".
- **CA-2.3.** El sistema deberá aceptar cualquier combinación de "necesita TV" y "portátil".

### RF-3. Plataformas en posesión

El usuario indica qué plataformas tiene. Es un dato personal. El catálogo puede incluir plataformas que el usuario no tiene, por ejemplo para usarlas como plataforma original de un juego. Solo se pueden crear ejemplares en plataformas poseídas (CA-9.13).

- **CA-3.1.** El sistema deberá guardar qué plataformas del catálogo tiene cada usuario.
- **CA-3.2.** Cuando se cree una plataforma, el sistema deberá considerarla no poseída hasta que el usuario la marque.
- **CA-3.3.** Cuando el usuario desmarque una plataforma, el sistema deberá conservar sin cambios los ejemplares que la usan.
- **CA-3.4.** Cuando se edite un ejemplar cuya plataforma el usuario ya no tiene, sin cambiar la plataforma, el sistema deberá aceptarlo.

### RF-4. Categorías de duración de sesión

Cada categoría tiene un nombre y una **duración** en minutos: el tiempo mínimo que hay que tener para que una partida a ese juego merezca la pena (por ejemplo, dos o tres niveles de un plataformas, unos 10 minutos). Es orientativa y la asigna una persona; no es un intervalo. Como máximo, una categoría puede no tener duración: la de "más de…", que va al final. Cada juego tiene como mucho una categoría.

- **CA-4.1.** El sistema deberá guardar para cada categoría su nombre y su duración en minutos, o que no tiene duración.
- **CA-4.2.** El sistema deberá ordenar las categorías de menor a mayor duración, con la categoría sin duración al final.
- **CA-4.3.** Si se intenta guardar una categoría con la misma duración que otra, entonces el sistema deberá rechazarla.
- **CA-4.4.** Si ya existe una categoría sin duración y se intenta guardar otra sin duración, entonces el sistema deberá rechazarla.
- **CA-4.5.** Cuando se cambie la duración de una categoría, el sistema deberá mantenerla en los juegos que la tienen.

### RF-5. Estilos de juego

El estilo de juego es una escala ordenada, del más tranquilo al más intenso, y expresa cuánto activa un juego. Dos estilos pueden compartir posición si activan lo mismo. Cada juego tiene como mucho un estilo.

- **CA-5.1.** El sistema deberá guardar para cada estilo su nombre y su posición en la escala.
- **CA-5.2.** El sistema deberá aceptar dos estilos con la misma posición.

### RF-6. Géneros y etiquetas

- El **género** es el tipo de juego (plataformas, rol, terror…). Es un metadato y cada juego tiene como mucho dos; por ejemplo, un juego puede ser de terror y de rol.
- Las **etiquetas** describen rasgos que no cubren ni el estilo, ni la duración, ni el género, como "cooperativo", "difícil" o "centrado en la historia", al estilo de las etiquetas de Steam. Describen el juego, no la relación del usuario con él.

- **CA-6.1.** El sistema deberá permitir asignar a un juego ninguno, uno o dos géneros.
- **CA-6.2.** El sistema deberá permitir asignar a un juego ninguna etiqueta, una o varias.
- **CA-6.3.** Si se asigna a un juego un género o una etiqueta que ya tiene, entonces el sistema deberá guardarlo una sola vez.
- **CA-6.4.** Si se intenta asignar a un juego un tercer género, entonces el sistema deberá rechazarlo.

### RF-7. Servicios de suscripción y suscripciones

- Un **servicio de suscripción** (Nintendo Switch Online, Apple Arcade…) es un elemento de catálogo común. Además del nombre, tiene las **plataformas en las que se puede usar**, al menos una. Por ejemplo, Nintendo Switch Online se usa en Switch y en Switch 2, y Apple Arcade en iPhone, iPad y MacBook.
- Un servicio se puede **retirar** cuando deja de existir o el administrador ya no quiere mantenerlo, aunque tenga suscripciones. Un servicio retirado tiene fecha de baja, no admite suscripciones nuevas y conserva las que tenía. Se puede reactivar.
- Una **suscripción** es el alta personal del usuario en un servicio. Tiene un servicio (obligatorio), una fecha de inicio (opcional) y una fecha de fin (opcional). Sin fecha de fin, la suscripción no caduca: es el caso de quien paga Netflix cada mes sin fecha prevista de baja.

Que una suscripción esté activa no se guarda como dato aparte: se deduce de su fecha de fin.

- **CA-7.1.** El sistema deberá guardar para cada suscripción su servicio y, si se indican, sus fechas de inicio y de fin.
- **CA-7.2.** Si se intenta guardar una suscripción sin servicio, entonces el sistema deberá rechazarla.
- **CA-7.3.** Si se intenta guardar una suscripción con una fecha de inicio posterior a la de fin, entonces el sistema deberá rechazarla.
- **CA-7.4.** Si se intenta guardar una suscripción a un servicio en el que el usuario ya tiene otra, entonces el sistema deberá rechazarla.
- **CA-7.5.** Mientras una suscripción no tenga fecha de fin, o el día actual no sea posterior a ella, el sistema deberá considerarla activa.
- **CA-7.6.** El sistema deberá aceptar suscripciones con una fecha de fin ya pasada; se consideran caducadas.
- **CA-7.7.** El sistema deberá guardar para cada servicio de suscripción las plataformas en las que se puede usar.
- **CA-7.8.** Si se intenta guardar un servicio de suscripción sin ninguna plataforma, o con una plataforma que no existe, entonces el sistema deberá rechazarlo.
- **CA-7.9.** Si se intenta quitar de un servicio una plataforma en la que algún ejemplar se juega mediante una suscripción a ese servicio, entonces el sistema deberá rechazarlo.
- **CA-7.10.** Si se intenta cambiar el servicio de una suscripción que tiene ejemplares asociados, entonces el sistema deberá rechazarlo.
- **CA-7.11.** Cuando se cambien las fechas de una suscripción, el sistema deberá mantener sus ejemplares asociados.
- **CA-7.12.** El sistema deberá aceptar suscripciones sin fecha de fin.
- **CA-7.13.** Cuando se retire un servicio, el sistema deberá guardar la fecha actual como su fecha de baja y conservar sus suscripciones y los ejemplares asociados a ellas.
- **CA-7.14.** Si se intenta crear una suscripción a un servicio retirado, o pasar una suscripción a un servicio retirado, entonces el sistema deberá rechazarlo.
- **CA-7.15.** Cuando se reactive un servicio retirado, el sistema deberá vaciar su fecha de baja.

### RF-8. Juegos

Datos de cada juego:

- **Obligatorio:** título.
- **Opcionales:**
  - Categoría de duración de sesión y estilo de juego. Se pueden dejar vacíos en el alta y rellenar después.
  - Plataforma original, elegida del catálogo de plataformas.
  - Desarrolladora y distribuidora, como texto libre.
  - Año y mes de lanzamiento.
  - Descripción.
  - Portada: una imagen JPEG, PNG o WebP de hasta 2 MB, guardada en la base de datos.
  - Horas estimadas hasta los créditos y horas estimadas para el platino.
- **Géneros:** ninguno, uno o dos.
- **Etiquetas:** ninguna, una o varias.
- **Juegos que contiene,** si es una colección (RF-14).

Las horas estimadas proceden de HowLongToBeat (HLTB); en esta spec se introducen a mano.

- **CA-8.1.** El sistema deberá guardar para cada juego los datos anteriores.
- **CA-8.2.** Si se intenta guardar un juego sin título, entonces el sistema deberá rechazarlo.
- **CA-8.3.** Cuando se guarde un juego sin categoría de duración o sin estilo de juego, el sistema deberá aceptarlo y dejar esos datos vacíos.
- **CA-8.4.** Si se intenta asignar a un juego una plataforma, categoría de duración, estilo, género o etiqueta que no existe, entonces el sistema deberá rechazarlo.
- **CA-8.5.** Si se intenta guardar un juego con unas horas estimadas menores o iguales que cero, entonces el sistema deberá rechazarlo.
- **CA-8.6.** Cuando se guarde un juego sin horas estimadas, el sistema deberá aceptarlo y dejarlas vacías.
- **CA-8.7.** Si se intenta guardar un mes de lanzamiento sin año, entonces el sistema deberá rechazarlo.
- **CA-8.8.** Si se intenta guardar un mes fuera del rango de 1 a 12, o un año anterior a 1950, entonces el sistema deberá rechazarlo.
- **CA-8.9.** Si se intenta guardar un año, o un año y mes, de lanzamiento posterior al actual, entonces el sistema deberá rechazarlo.
- **CA-8.10.** Cuando se guarde un juego con el título de otro y distinto año de lanzamiento, el sistema deberá aceptarlo.
- **CA-8.11.** Si se intenta guardar un juego con el título de otro, sin distinguir mayúsculas ni tildes, y con el mismo año de lanzamiento, o sin año en alguno de los dos, entonces el sistema deberá rechazarlo.
- **CA-8.12.** Si se intenta guardar un juego con menos horas estimadas para el platino que para los créditos, entonces el sistema deberá rechazarlo.
- **CA-8.13.** Si se intenta guardar una portada que no sea JPEG, PNG o WebP, o que ocupe más de 2 MB, entonces el sistema deberá rechazarla.

### RF-9. Ejemplares: datos y acceso

Un ejemplar es la relación del usuario con un juego. Sus datos son:

- **Juego** al que pertenece (obligatorio).
- **Plataforma** en la que el usuario lo juega (obligatoria, solo una). Se puede cambiar a otra plataforma que el usuario tenga.
- **Acceso** (obligatorio). Es una lista fija con tres valores:
  - **Físico** (`physical`): lo tienes en formato físico y para siempre. Es el único acceso que permite venderlo.
  - **Digital** (`digital`): lo tienes para siempre.
  - **Suscripción** (`subscription`): lo tienes mientras dure una suscripción.
- **Suscripción** que da acceso al juego. Es obligatoria si el acceso es por suscripción y no se admite con los otros dos.
- **Colección** (opcional): colección (RF-14) a través de la cual se juega el juego, en vez de por separado. Debe contener el juego.
- **Fecha de compra** (opcional). No se admite con acceso por suscripción.
- **Quiere venderlo** (sí/no; por defecto, no).
- **Recomendable** (sí/no; por defecto, sí). Con "no", el ejemplar sigue en la biblioteca, pero no se propone nunca.
- **Prioridad manual** (opcional): 1 baja, 2 media o 3 alta.
- **Nota** (opcional): texto libre de hasta 500 caracteres.
- **Puntuación** (opcional): de 1 a 5 estrellas.
- **Fecha de baja** (opcional): indica que el ejemplar está archivado (RF-13).

Cada usuario tiene como máximo un ejemplar por juego, aunque esté archivado.

El sistema confía en lo que indica el usuario, con dos comprobaciones que hace la capa de negocio aunque la interfaz ya filtre las opciones:

- La plataforma debe ser una que el usuario tiene, en el momento de crear el ejemplar o de cambiarlo de plataforma.
- Si el acceso es por suscripción, la plataforma debe ser una de las del servicio.

No se comprueba que el juego esté de verdad incluido en la suscripción, ni que funcione en la plataforma elegida. Por ejemplo, Bloodborne es de PS4 y se puede añadir en PS5.

- **CA-9.1.** El sistema deberá guardar para cada ejemplar los datos anteriores.
- **CA-9.2.** Cuando se cree un ejemplar sin indicar esos datos, el sistema deberá guardar "no" en "quiere venderlo" y "sí" en "recomendable", y dejar vacías la colección, la fecha de compra, la prioridad, la nota, la puntuación y la fecha de baja.
- **CA-9.3.** Si se intenta guardar un ejemplar sin juego, sin plataforma o sin acceso, entonces el sistema deberá rechazarlo.
- **CA-9.4.** Si se intenta asignar a un ejemplar un juego, una plataforma, una suscripción o una colección que no existe, entonces el sistema deberá rechazarlo.
- **CA-9.5.** Si se intenta guardar un ejemplar de un juego del que el usuario ya tiene otro, aunque esté archivado, entonces el sistema deberá rechazarlo.
- **CA-9.6.** Si se intenta guardar un ejemplar con acceso por suscripción y sin suscripción, entonces el sistema deberá rechazarlo.
- **CA-9.7.** Si se intenta guardar un ejemplar con suscripción y con acceso físico o digital, entonces el sistema deberá rechazarlo.
- **CA-9.8.** Si se intenta guardar un ejemplar con "quiere venderlo" a sí y un acceso distinto de físico, entonces el sistema deberá rechazarlo.
- **CA-9.9.** Si se intenta guardar una fecha de compra posterior al día actual, entonces el sistema deberá rechazarla.
- **CA-9.10.** Si se intenta guardar una prioridad que no sea un entero del 1 al 3, o una puntuación que no sea un entero del 1 al 5, entonces el sistema deberá rechazarla.
- **CA-9.11.** Si se intenta guardar una nota de más de 500 caracteres, entonces el sistema deberá rechazarla.
- **CA-9.12.** Cuando se cambie la plataforma de un ejemplar a otra que el usuario tiene, el sistema deberá conservar el resto de sus datos.
- **CA-9.13.** Si se intenta crear un ejemplar en una plataforma que el usuario no tiene marcada como poseída, o cambiar un ejemplar a una plataforma así, entonces el sistema deberá rechazarlo.
- **CA-9.14.** El sistema deberá aceptar ejemplares asociados a una suscripción caducada.
- **CA-9.15.** Si se intenta guardar un ejemplar con acceso por suscripción en una plataforma que no está entre las del servicio de esa suscripción, entonces el sistema deberá rechazarlo.
- **CA-9.16.** El sistema deberá aceptar un ejemplar en una plataforma poseída distinta de la plataforma original del juego.
- **CA-9.17.** Si se intenta guardar un ejemplar con una colección que no contiene su juego, entonces el sistema deberá rechazarlo.
- **CA-9.18.** Si se intenta asociar a un ejemplar una suscripción de otro usuario, entonces el sistema deberá rechazarlo.
- **CA-9.19.** Si se intenta guardar un ejemplar con acceso por suscripción y con fecha de compra, entonces el sistema deberá rechazarlo.

### RF-10. Ejemplares: estado y progreso

El **estado** es una lista fija:

| Estado     | Identificador | Significado                                                         |
| ---------- | ------------- | ------------------------------------------------------------------- |
| Pendiente  | `pending`     | Aún no lo has empezado o lo has aparcado. Es el estado por defecto. |
| Jugando    | `playing`     | Lo estás jugando.                                                   |
| Terminado  | `finished`    | Has visto los créditos.                                             |
| Platinado  | `platinum`    | Lo has completado al 100 %.                                         |
| Abandonado | `abandoned`   | Lo has dejado sin intención de volver.                              |
| Vendido    | `sold`        | Lo has vendido. Solo para ejemplares físicos.                       |

Datos de **progreso**, todos opcionales salvo "quiere el platino". Vacío significa "sin informar", que no es lo mismo que 0:

- Horas jugadas.
- Porcentaje de compleción.
- Si quiere el platino (sí/no; por defecto, no).
- Porcentaje de platino.
- Fecha de inicio, fecha en que se terminó y fecha en que se platinó.

Las horas restantes no se guardan: las calculará el sugeridor a partir de las horas estimadas y del progreso, y su spec definirá cómo.

- **CA-10.1.** El sistema deberá guardar para cada ejemplar su estado y sus datos de progreso.
- **CA-10.2.** Cuando se cree un ejemplar sin indicar estado ni progreso, el sistema deberá guardar el estado Pendiente y "no" en "quiere el platino", y dejar vacíos las horas, los porcentajes y las fechas.
- **CA-10.3.** Si se intenta guardar un estado que no está en la lista, entonces el sistema deberá rechazarlo.
- **CA-10.4.** Si se intenta guardar un ejemplar Vendido con un acceso distinto de físico, entonces el sistema deberá rechazarlo.
- **CA-10.5.** Si se intenta guardar un número negativo de horas jugadas, entonces el sistema deberá rechazarlo.
- **CA-10.6.** Si se intenta guardar un porcentaje de compleción o de platino fuera del rango de 0 a 100, entonces el sistema deberá rechazarlo.
- **CA-10.7.** Si se intenta guardar una fecha de inicio, de terminado o de platino posterior al día actual, entonces el sistema deberá rechazarla.
- **CA-10.8.** Si se intenta guardar una fecha de terminado o de platino anterior a la de inicio, o una fecha de platino anterior a la de terminado, entonces el sistema deberá rechazarla.
- **CA-10.9.** El sistema deberá aceptar cualquier combinación de estado y progreso. Por ejemplo, un ejemplar Terminado con menos del 100 % o uno Pendiente con horas jugadas.
- **CA-10.10.** Cuando se cambie "quiere el platino" a "no", el sistema deberá conservar el porcentaje y la fecha de platino.
- **CA-10.11.** El sistema deberá aceptar más horas jugadas que las horas estimadas del juego.
- **CA-10.12.** Cuando un ejemplar pase a Vendido, el sistema deberá guardar "no" en "quiere venderlo".
- **CA-10.13.** Si se intenta poner "quiere venderlo" a sí en un ejemplar que ya está Vendido, entonces el sistema deberá rechazarlo.

### RF-11. Borrados

Borrar sirve para corregir errores de alta; no forma parte del uso normal. Regla general: solo se puede borrar un elemento que ningún otro dato usa. Si está en uso, antes hay que quitarlo de donde se usa; por ejemplo, para borrar el género "Miedo", duplicado de "Terror", primero se pasa a "Terror" el juego que lo tiene. Lo que forma parte del elemento se borra con él. Los ejemplares archivados también cuentan como uso, y los ejemplares no se borran: se archivan (RF-13).

| Se borra                       | Está en uso si…                                                                                         | Se borra con él                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Género o etiqueta              | Algún juego lo tiene                                                                                    | —                                                                   |
| Categoría de duración o estilo | Algún juego lo tiene                                                                                    | —                                                                   |
| Plataforma                     | Es la original de algún juego o la de algún ejemplar, está en algún servicio o algún usuario la tiene   | —                                                                   |
| Servicio de suscripción        | Tiene alguna suscripción; en ese caso se puede retirar (RF-7)                                           | Sus asociaciones con plataformas                                    |
| Suscripción                    | Algún ejemplar la usa                                                                                   | —                                                                   |
| Juego, también una colección   | Tiene algún ejemplar, algún ejemplar se juega a través de él o está dentro de una colección              | Su portada y sus asociaciones con géneros, etiquetas y juegos que contiene |

- **CA-11.1.** Si se intenta borrar un elemento que está en uso según la tabla, entonces el sistema deberá rechazar el borrado.
- **CA-11.2.** Cuando se borre un elemento sin uso, el sistema deberá borrar con él lo que indica la tabla y conservar todo lo demás.

### RF-12. Datos iniciales

La carga inicial alimenta la base de datos de una instalación nueva. Es una migración de datos que se ejecuta después de la que crea las tablas.

- **CA-12.1.** Cuando se ejecute la carga inicial, el sistema deberá cargar estas plataformas:

  | Plataforma        | Necesita TV | Portátil |
  | ----------------- | ----------- | -------- |
  | PC Windows        | no          | no       |
  | MacBook           | no          | sí       |
  | Steam Deck        | no          | sí       |
  | PlayStation 4     | sí          | no       |
  | PlayStation 5     | sí          | no       |
  | Xbox Series S     | sí          | no       |
  | Xbox Series X     | sí          | no       |
  | Nintendo Switch   | no          | sí       |
  | Nintendo Switch 2 | no          | sí       |
  | Android           | no          | sí       |
  | iPhone            | no          | sí       |
  | iPad              | no          | sí       |
  | Miyoo Mini Plus   | no          | sí       |
  | Game Boy Advance  | no          | sí       |

- **CA-12.2.** Cuando se ejecute la carga inicial, el sistema deberá cargar estas categorías de duración de sesión:

  | Categoría | Duración                    |
  | --------- | --------------------------- |
  | Flash     | 5 min                       |
  | Rápida    | 10 min                      |
  | Corta     | 30 min                      |
  | Larga     | 60 min                      |
  | Muy larga | sin duración (más de 60 min) |

- **CA-12.3.** Cuando se ejecute la carga inicial, el sistema deberá cargar estos estilos de juego (los ejemplos son orientativos y no se guardan):

  | Posición | Estilo    | Ejemplos                                           |
  | -------- | --------- | -------------------------------------------------- |
  | 1        | Tranquilo | Novelas visuales, juegos de granja, Yoshi's Island |
  | 2        | Moderado  | Aventuras y rol por turnos                         |
  | 3        | Intenso   | Shooters competitivos, juegos de acción exigentes  |

- **CA-12.4.** Cuando se ejecute la carga inicial, el sistema deberá cargar estos géneros: Acción, Aventura, Rol, Plataformas, Disparos, Estrategia, Puzle, Simulación, Deportes, Conducción, Lucha, Terror y Novela visual.
- **CA-12.5.** Cuando se ejecute la carga inicial, el sistema deberá cargar estos servicios de suscripción con sus plataformas:

  | Servicio                 | Plataformas                              |
  | ------------------------ | ---------------------------------------- |
  | Nintendo Switch Online   | Nintendo Switch, Nintendo Switch 2       |
  | PlayStation Plus         | PlayStation 4, PlayStation 5             |
  | Xbox Game Pass Essential | Xbox Series S, Xbox Series X, PC Windows |
  | Xbox Game Pass Premium   | Xbox Series S, Xbox Series X, PC Windows |
  | Xbox Game Pass Ultimate  | Xbox Series S, Xbox Series X, PC Windows |
  | PC Game Pass             | PC Windows                               |
  | Apple Arcade             | iPhone, iPad, MacBook                    |
  | Netflix                  | Android, iPhone, iPad                    |

- **CA-12.6.** Cuando se ejecute la carga inicial, el sistema deberá dejar vacío el catálogo de etiquetas, sin juegos ni datos personales, y ninguna plataforma marcada como poseída.
- **CA-12.7.** Si al ejecutar la carga inicial ya hay algún dato de esta spec, entonces el sistema deberá rechazarla sin añadir, modificar ni borrar nada.
- **CA-12.8.** Cuando se ejecute la carga inicial, el sistema deberá crear el único usuario del MVP, marcado como administrador.

### RF-13. Archivado de ejemplares

Archivar es la forma habitual de quitar un ejemplar de la biblioteca, por ejemplo si se añadió por error o ya no se quiere. La **biblioteca** de un usuario son sus ejemplares no archivados. Un ejemplar está archivado cuando tiene fecha de baja.

Un ejemplar archivado sale de la biblioteca y del sugeridor, pero conserva todos sus datos y sigue siendo un dato válido, para poder restaurarlo: en todas las reglas de esta spec, "ejemplar" incluye los archivados, salvo cuando se habla de la biblioteca. Los ejemplares no se borran definitivamente.

- **CA-13.1.** Cuando se archive un ejemplar, el sistema deberá guardar la fecha actual como fecha de baja y conservar el resto de sus datos.
- **CA-13.2.** Cuando se restaure un ejemplar archivado, el sistema deberá vaciar su fecha de baja y conservar el resto de sus datos.
- **CA-13.3.** Mientras un ejemplar tenga fecha de baja, el sistema deberá excluirlo de la biblioteca del usuario e incluirlo en su lista de ejemplares archivados.
- **CA-13.4.** Si se intenta archivar un ejemplar ya archivado, o restaurar uno que no lo está, entonces el sistema deberá rechazarlo.
- **CA-13.5.** Si se intenta borrar un juego, una plataforma o una suscripción que usa un ejemplar archivado, entonces el sistema deberá rechazar el borrado.
- **CA-13.6.** Cuando se restaure un ejemplar cuya plataforma el usuario ya no tiene, el sistema deberá aceptarlo.
- **CA-13.7.** El sistema deberá incluir en la biblioteca los ejemplares no archivados, sean recomendables o no y estén o no vendidos.

### RF-14. Colecciones

Una **colección** es un juego que contiene otros juegos: un recopilatorio que se compra y se ejecuta como un solo producto, como la Castlevania Advance Collection, con cuatro juegos dentro. Como juego, tiene sus propios datos (título, portada, año…), pero no se juega directamente: cada juego de dentro sigue siendo un juego normal, con su propia clasificación y sus propias horas estimadas, y se juega mediante un ejemplar propio que indica la colección (RF-9). Un juego puede estar en varias colecciones, y una colección no puede estar dentro de otra.

Lo que se vende como un solo juego, aunque contenga varios, como Crash Bandicoot N. Sane Trilogy, se da de alta como un juego normal, que no contiene otros.

Los ejemplares que un usuario juega a través de una misma colección comparten los **datos de compra**: plataforma, acceso, suscripción, fecha de compra y "quiere venderlo". Un juego de la colección que se juega por separado (Aria of Sorrow en el cartucho de GBA o emulado en la Miyoo Mini Plus) no indica la colección y no comparte nada.

- **CA-14.1.** El sistema deberá guardar para cada colección los juegos que contiene.
- **CA-14.2.** El sistema deberá aceptar un juego que está en varias colecciones.
- **CA-14.3.** Si se intenta añadir a una colección un juego que no existe, entonces el sistema deberá rechazarlo.
- **CA-14.4.** Si se añade a una colección un juego que ya contiene, entonces el sistema deberá guardarlo una sola vez.
- **CA-14.5.** Si se intenta quitar de una colección un juego cuyo ejemplar, esté o no archivado, se juega a través de ella, entonces el sistema deberá rechazarlo.
- **CA-14.6.** Si se intenta añadir un juego a sí mismo, añadir una colección a otra o añadir juegos a un juego que está dentro de una colección, entonces el sistema deberá rechazarlo.
- **CA-14.7.** Si se intenta crear un ejemplar de una colección, o añadir juegos a un juego que tiene ejemplares, entonces el sistema deberá rechazarlo.
- **CA-14.8.** Si se intenta guardar un ejemplar con colección cuyos datos de compra no coinciden con los de otro ejemplar del usuario en esa colección, entonces el sistema deberá rechazarlo.
- **CA-14.9.** Cuando se cambie un dato de compra de un ejemplar con colección, el sistema deberá aplicar el mismo cambio a los demás ejemplares del usuario en esa colección.
- **CA-14.10.** Cuando un ejemplar con colección pase a Vendido, el sistema deberá pasar a Vendido los demás ejemplares del usuario en esa colección.

## 5. Requisitos no funcionales

- **RNF-1. Catálogos editables como datos.** Añadir, renombrar o borrar elementos de un catálogo no debe requerir cambiar la estructura de datos ni publicar una versión nueva.
- **RNF-2. Preparado para varios usuarios.** Los datos comunes y los personales están separados según la regla de reparto, y cada dato personal pertenece a un usuario, de modo que, al añadir usuarios, no haya que reestructurar ni duplicar datos.
- **RNF-3. Integridad en la capa de negocio.** Las reglas de esta spec las aplica la lógica de negocio, no la interfaz, sea cual sea la vía de entrada en la aplicación (la pantalla de gestión o los tests). La base de datos refuerza lo estructural: obligatoriedad, tipos, referencias entre datos y unicidad. La carga inicial son datos fijos que comprueban sus propios tests (RF-12).
- **RNF-4. Sin cambios a medias.** Una operación rechazada no deja ningún cambio parcial.
- **RNF-5. Rechazos explicables.** Cada rechazo indica el dato afectado y la regla que incumple. Cómo se muestra lo decide la spec de la pantalla de gestión.
- **RNF-6. Trazabilidad básica.** Cada elemento guardado, incluidas las asociaciones entre elementos (como la de un juego con una etiqueta), tiene un identificador único que no cambia y registra su fecha de creación y la de su última modificación.
- **RNF-7. Idioma.** Los valores iniciales de los catálogos están en español, salvo los nombres propios (plataformas y servicios).
- **RNF-8. Verificable.** Cada criterio de aceptación tiene al menos un test PHPUnit que ejercita la capa de negocio sin pasar por HTTP.

## 6. Casos límite

- **Juego jugado en una plataforma que no es la original:** Yoshi's Island tiene la GBA como plataforma original. Su ejemplar puede estar en la Miyoo Mini Plus (acceso digital) o en la Switch 2 (acceso por suscripción a Nintendo Switch Online), siempre que tengas esa plataforma. Bloodborne es de PS4 y se puede añadir en PS5. En PC se acepta cualquier juego, también los emulados.
- **Ejemplar en una plataforma que no tienes:** se rechaza al crearlo o al cambiarlo a esa plataforma (CA-9.13). Antes hay que marcar la plataforma como poseída.
- **Plataforma que vendes:** se desmarca como poseída en vez de borrarla. Sus ejemplares se conservan y se pueden seguir editando (CA-3.4), pero no se pueden crear otros en ella.
- **Ejemplar por suscripción en una plataforma que el servicio no admite:** se rechaza (CA-9.15). Por ejemplo, un juego de Apple Arcade en la Switch.
- **Ejemplar con una suscripción caducada:** se acepta. El sugeridor decidirá cómo tratarlo.
- **Juego que tienes en propiedad y que además está en una suscripción:** hay un solo ejemplar. Si lo tienes para siempre, el acceso es físico si lo tienes en formato físico, quieras venderlo o no, y digital si no; la suscripción no se indica.
- **Renovar una suscripción:** se actualizan sus fechas y los ejemplares siguen asociados (CA-7.11).
- **Suscripción sin fecha de fin:** se acepta y no caduca, como quien paga Netflix cada mes sin fecha prevista de baja (CA-7.12).
- **Juego de una suscripción que aún no tienes:** no se puede añadir con acceso por suscripción. Antes hay que dar de alta la suscripción, que no puede empezar en el futuro (CA-9.6 y CA-0.5).
- **Servicio que cierra o que ya no se quiere mantener:** se retira en vez de borrarlo. Las suscripciones y sus ejemplares se conservan, pero no se pueden crear suscripciones nuevas (CA-7.13 y CA-7.14).
- **Juego sin clasificar:** se acepta sin categoría de duración ni estilo de juego. El sugeridor decidirá cómo tratarlo.
- **Juego con dos géneros:** se acepta, como uno de terror y de rol. Un tercer género se rechaza.
- **Colección con varios juegos:** la Castlevania Advance Collection es un juego que contiene cuatro juegos, y cada uno tiene su ejemplar, con su estado y su progreso. Cada ejemplar indica esa colección y comparte con los demás los datos de compra (plataforma, acceso, suscripción, fecha de compra y si quieres venderlo): al cambiarlos en uno cambian en todos, y al marcar uno como Vendido se marcan todos (CA-14.8 a CA-14.10).
- **Juego en varias colecciones, o también por separado:** se acepta. Hay un solo ejemplar por juego, y este indica a través de qué colección se juega, o ninguna. Aria of Sorrow se juega en el cartucho de GBA o emulado en la Miyoo Mini Plus (sin colección), o en la colección, pero no de las dos formas a la vez. Si se juega sin colección, no comparte datos con los demás juegos de la colección.
- **Colección sin juegos:** es un juego normal hasta que se le añaden juegos.
- **Recopilatorio que se vende como un solo juego:** Crash Bandicoot N. Sane Trilogy se da de alta como un juego normal, que no contiene otros.
- **Juego que aún no se ha publicado:** se rechaza (CA-8.9). play-next solo guarda juegos que ya se tienen.
- **Juego del año actual sin mes de lanzamiento:** se acepta, aunque aún no haya salido.
- **Volver a añadir un juego cuyo ejemplar está archivado:** se rechaza (CA-9.5). Hay que restaurar el ejemplar archivado.
- **Restaurar un ejemplar cuya plataforma ya no tienes:** se acepta (CA-13.6). La posesión solo se comprueba al crear el ejemplar o al cambiarlo de plataforma.
- **Ejemplar no recomendable:** sigue en la biblioteca, con cualquier estado (CA-13.7). No es lo mismo que archivado ni que Abandonado.
- **Combinaciones de atributos de plataforma:** se acepta cualquiera (CA-2.3), incluidas los dos a "no" (PC de sobremesa) y los dos a "sí".
- **Switch en la TV:** la Switch es portátil y no necesita TV. Que también se pueda jugar en la TV no cambia sus atributos.
- **Juego sin datos en HLTB:** las horas estimadas quedan vacías.
- **Más horas jugadas que las estimadas:** se aceptan.
- **Estado y progreso independientes:** se aceptan un ejemplar Terminado con menos del 100 %, uno Pendiente con horas jugadas (lo retomas más tarde) y uno Platinado sin haber marcado "quiere el platino".
- **Desmarcar "quiere el platino":** se conservan el porcentaje y la fecha de platino, por si vuelves a marcarlo.
- **Progreso sin informar:** vacío no es 0. Un ejemplar Jugando sin horas informadas no equivale a uno con 0 horas.
- **Fecha de compra:** si es desconocida, queda vacía; con acceso por suscripción no se admite (CA-9.19). La fecha de hoy se acepta.
- **Títulos repetidos:** se aceptan con distinto año de lanzamiento, como en los remakes (Resident Evil 4 de 2005 y de 2023). Con el mismo año, o sin año en alguno de los dos, se rechazan (CA-8.11).
- **Juego antiguo sin mes de lanzamiento:** se acepta solo con el año.
- **Nombres que solo difieren en mayúsculas o tildes** ("PS5" y "ps5", "Acción" y "ACCION"): se consideran el mismo nombre y se rechaza el duplicado.
- **Renombrar un elemento de catálogo:** las asociaciones se mantienen y muestran el nombre nuevo.
- **Corregir un elemento de catálogo duplicado:** si hay "Terror" y "Miedo", se pasa a "Terror" el juego que tiene "Miedo" y después se borra "Miedo", que ya no está en uso (RF-11).
- **Cambiar la duración de una categoría:** los juegos conservan su categoría (CA-4.5).
- **Pasar a digital o a suscripción un ejemplar marcado para vender o Vendido:** se rechaza (CA-9.8 y CA-10.4).
- **Vender un ejemplar marcado para vender:** al pasar a Vendido, "quiere venderlo" vuelve a "no" (CA-10.12).

## 7. Fuera de alcance

- Pantalla de gestión (tendrá spec propia dentro del MVP), incluidos qué campos se muestran u ocultan (por ejemplo, los del platino o "quiere venderlo"), dónde se consultan y restauran los ejemplares archivados, el filtro de la biblioteca para mostrar u ocultar los vendidos, qué se puede editar de un ejemplar Vendido o archivado y cómo deshacer un Vendido marcado por error.
- Sugeridor, pesos configurables y criterios de prioridad, y la forma de indicar la disponibilidad del momento.
- Escenarios de disponibilidad guardados.
- Usuarios: registro, inicio de sesión, roles y permisos, baja y borrado de usuarios, uso simultáneo y la visibilidad de los datos personales entre usuarios (la puntuación será privada).
- Obtención automática de datos desde HLTB, autocompletado de juegos y carga del catálogo de una suscripción desde una fuente externa.
- Comprobar que un juego está realmente incluido en una suscripción; solo se comprueba la plataforma.
- Retrocompatibilidad y emulación: no se comprueba que un juego funcione en la plataforma del ejemplar.
- Varios ejemplares del mismo juego para un mismo usuario.
- Borrado definitivo de ejemplares.
- Precios de compra y de venta, y valor de mercado.
- Historial de periodos de una suscripción (renovaciones).
- Historial de sesiones de juego, estadísticas y valoraciones más allá de la puntuación.
- Etiquetas personales del usuario (de momento, la nota del ejemplar cubre ese uso).
- Lista de deseos y juegos aún no publicados.
- Fechas de lanzamiento por región.
- Portadas distintas por plataforma.
- Auditoría, el registro de quién cambió qué y cuándo: tendrá spec propia, después de la de usuarios y permisos, porque necesita saber quién hace cada cambio.
- Comprobar que una colección existe en la plataforma del ejemplar.
- Una compra única por colección: los datos de compra se repiten en cada ejemplar y se mantienen iguales (RF-14).
- Cambios hechos directamente sobre el almacenamiento, sin pasar por la aplicación: solo los frenan las restricciones de la base de datos.

## 8. Criterios de finalización

- Cada criterio de aceptación de la sección 4 tiene al menos un test automatizado, y todos pasan.
- Tras la carga inicial, la base de datos contiene los datos de RF-12.
- Las dudas de la sección 9 están resueltas o aplazadas de forma explícita en esta spec antes de redactar el plan.
- El usuario ha aprobado esta spec.

## 9. Dudas abiertas

No quedan dudas abiertas.

## 10. Notas para el plan

No son requisitos: recogen decisiones técnicas ya tomadas para que el plan no las reabra.

- **Migraciones.** Una migración nueva crea todas las tablas de esta spec y añade "administrador" a la tabla de usuarios; otra hace la carga inicial. Las migraciones existentes no se tocan.
- **Carga inicial.** Inserta los datos directamente, sin factorías ni seeders. `DatabaseSeeder` se vacía: hoy crea un usuario de prueba con una factoría que usa Faker, una dependencia que solo se instala en desarrollo.
- **Tests.** Parten de los datos iniciales, porque la carga inicial es una migración.
- **Borrados (RF-11).** Claves foráneas que impiden borrar lo que está en uso y borran en cascada lo que forma parte del elemento. La capa de negocio lo comprueba antes, para dar un rechazo explicable (RNF-5).
- **Portada.** En una tabla aparte de la del juego, para no cargarla en cada consulta.
- **Zona horaria.** La de la aplicación pasa a ser Europe/Madrid; hoy es UTC en `config/app.php`.
- **Nombres sin mayúsculas ni tildes (CA-1.2 y CA-8.11).** SQLite solo iguala mayúsculas y minúsculas en ASCII, así que hay que comparar una versión normalizada del texto.
