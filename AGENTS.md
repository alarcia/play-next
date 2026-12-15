# AGENTS.md

## Proyecto
- `play-next` recomienda qué jugar del backlog según las plataformas disponibles, el tiempo y el estilo de juego. Visión y glosario en `docs/product.md`; hoja de ruta en `docs/backlog.md`; principios técnicos en `docs/constitution.md`.
- Laravel 13 con Blade: lógica de negocio en `app/<Módulo>/`, modelos en `app/Models/` y controladores en `app/Http/Controllers/`.

## Comandos
- Instalar en un clon nuevo: `composer run setup`. No lo ejecutes en una copia ya instalada: regenera `APP_KEY` en `.env`.
- Ejecutar en local: `composer run dev` (servidor en `http://localhost:8000` y Vite), solo con petición expresa.
- Tests: `php artisan test`; uno solo: `php artisan test --filter=nombre_del_test`.
- Formatear: `vendor/bin/pint`; comprobar sin modificar: `vendor/bin/pint --test`.
- Build de assets: `npm run build`.
- Rehacer la base de datos local: `php artisan migrate:fresh --seed` (borra todos los datos locales).

## Convenciones
- Empieza cada fichero PHP nuevo con `declare(strict_types=1);` y declara tipos nativos en parámetros, retornos y propiedades.
- Usa los nombres en código del glosario de `docs/product.md`.
- Escribe en español los textos de interfaz y pásalos por `__()` desde la primera pantalla, para facilitar futuras traducciones.
- En la primera spec con formularios, configura el locale en español y traduce los mensajes de validación y error de Laravel, que de serie están en inglés.

## Flujo
- Las specs viven en `specs/NNN-nombre/` con `spec.md` y `plan.md`. La activa es la de número más alto, salvo que el usuario indique otra; al empezar, usa `001` y después sigue con el número más alto de `specs/` más uno.
- Antes de tocar código, lee `docs/constitution.md`, `docs/product.md` y la spec activa.
- Los bugs y los cambios pequeños (caben en una sesión y no tocan datos persistidos ni contratos públicos) van sin spec.
- Para el esquema de datos, parte de `docs/referencia/001-db-schema/` (análisis del dominio, no una spec: no lo implementes en bloque) y toma solo lo que necesite la spec activa.
- Una tarea por sesión; un commit no mezcla tareas distintas. Al terminarla, con los tests en verde, marca su casilla en `plan.md` y añade 3-5 líneas a su bitácora.
- Si una spec cambia la visión o el vocabulario, actualiza `docs/product.md` en la misma tarea; al cerrar una rebanada, quítala de su hoja de ruta.

## Reglas
- No modifiques sin petición expresa `docs/constitution.md`, las specs aprobadas o cerradas (salvo casillas y bitácora), las dependencias de `composer.json` y `package.json` ni `.env`.
- Migraciones: hasta el primer despliegue con datos reales (principio 5), edita las de creación del dominio y ejecuta `php artisan migrate:fresh`; después, no modifiques ninguna aplicada: crea una nueva.
- Pregunta antes de decidir lo caro de revertir: datos persistidos, contratos públicos, seguridad, borrados y dependencias. Lo menor, decídelo con la opción más simple y anótalo como supuesto en `plan.md`.
- No levantes la aplicación ni ningún servidor sin petición expresa; tests, Pint y builds sí.
- No hagas push: cada push a `main` despliega (`.github/workflows/deploy.yml`).

## Al terminar cualquier tarea
- Ejecuta `php artisan test` y confirma que está en verde.
- Ejecuta `vendor/bin/pint --test` y confirma que no hay errores.
- Si tocaste vistas o assets, ejecuta `npm run build` y confirma que termina sin errores.
- Ejecuta `grep -rnF 'Illuminate\Http' app --exclude-dir=Http` y confirma que no devuelve nada.
- Confirma que cada fichero PHP nuevo empieza con `declare(strict_types=1);`.
- Indica en tu respuesta el resultado de cada comprobación.
