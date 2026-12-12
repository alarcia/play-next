# Constitución de play-next

Toda spec, plan y tarea debe cumplir estos principios; cambiar alguno exige enmendar antes este documento.

1. **Stack mínimo y fijo.** Web multipágina renderizada en servidor con PHP ≥ 8.6, Laravel 13 y vistas Blade. Solo se usan las dependencias del esqueleto oficial de Laravel 13 (Vite y Tailwind incluidos); añadir otra exige que el plan justifique por qué Laravel o PHP no bastan.
2. **La spec manda.** No se implementa nada fuera de la spec activa; si la implementación debe desviarse, antes se actualiza la spec. Los bugs y los cambios pequeños (caben en una sesión y no tocan datos persistidos ni contratos públicos) no necesitan spec. Las decisiones caras de revertir (datos persistidos, contratos públicos, seguridad, borrados y dependencias) se preguntan antes de tomarlas; las menores se toman con la opción más simple y se anotan como supuesto en el plan. La infraestructura (Docker, CI/CD, despliegue y dónde se guarda la base de datos) queda fuera de las specs; el esquema de datos no: cada spec crea lo que necesita su rebanada.
3. **Lógica separada de la interfaz.** Las reglas de negocio (como la recomendación de juegos) viven en `app/<Módulo>/`, en clases que no importan `Illuminate\Http` ni renderizan vistas; controladores y vistas solo traducen entrada y salida.
4. **Todo criterio tiene test.** Cada criterio de aceptación de una spec tiene al menos un test PHPUnit, y una tarea solo se cierra con `php artisan test` en verde.
5. **Una sola persistencia.** Los datos se guardan únicamente en SQLite mediante Eloquent. Hasta el primer despliegue con datos reales, el esquema del dominio se cambia editando sus migraciones de creación y ejecutando `php artisan migrate:fresh`; después, solo con migraciones nuevas. La fecha de ese despliegue se anota aquí.
6. **Idioma.** Código, identificadores y comentarios en inglés; textos de interfaz y documentación en español, salvo el README, que va en inglés.
