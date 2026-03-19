1. **Base de datos**: sobre el directorio base: lanzar el contenedor de la base de datos con `docker-compose -f docker-compose.yml up -d database`
2. **Módulo gamey**: sobre el directorio `gamey`: ejecutar `cargo run -- --mode server --port 4000`
3. **Módulo users**: sobre el directorio `users`: ejecutar `npm run start`
4. **Módulo webapp**: sobre el directorio `webapp`: ejecutar `npm run dev`

Finalmente, entrar en [http://localhost:5173/](http://localhost:5173/).

**NOTA**: recordar ejecutar **npm install** en `users` y `webapp` por si hay alguna dependencia nueva pendiente de instalar.

**NOTA**: como arreglo temporal para que arranque la base de datos en local, cambiar en `users/config/db.js`, línea 7, el valor de la IP por `127.0.0.1`. **No subir este cambio a master**.