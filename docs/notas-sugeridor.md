# Notas para la spec del sugeridor

Notas temporales que la spec 001 (esquema de datos) deja para la del sugeridor. Bórralas cuando esa spec las recoja.

- **Horas restantes.** No se guardan. Se calculan con las horas estimadas del juego (hasta los créditos o, si se quiere el platino, hasta el platino) y el progreso del ejemplar (horas jugadas o porcentaje). Falta decidir qué pasa si falta algún dato y si las horas jugadas superan las estimadas.
- **Qué no se propone nunca.** Los ejemplares archivados, los no recomendables y los vendidos. Los vendidos sí cuentan para las estadísticas.
- **Duración de sesión.** La duración de una categoría es el tiempo mínimo que hay que tener para que una partida merezca la pena. Propuesta: con T minutos disponibles, encajan las categorías de duración menor o igual que T; la categoría sin duración solo encaja cuando no hay límite de tiempo.
- **Juegos sin categoría o sin estilo.** Decidir cómo se tratan.
- **Suscripciones.** Las que no tienen fecha de fin no cuentan para el criterio "suscripciones que caducan". Decidir cómo se tratan los ejemplares con una suscripción caducada.
- **Novedad (criterio 9 de product.md).** Se puede activar o desactivar; propuesta: desactivado por defecto. Usa la fecha de lanzamiento (año y, si lo hay, mes) y la de compra.
- **Colecciones.** Si el juego propuesto se juega a través de una colección, se propone la colección y, dentro de ella, el juego concreto: "Abre la Castlevania Dominus Collection y juega a Castlevania: Dawn of Sorrow". La colección no tiene ejemplar propio; se llega a ella desde el ejemplar del juego, que indica la colección.
