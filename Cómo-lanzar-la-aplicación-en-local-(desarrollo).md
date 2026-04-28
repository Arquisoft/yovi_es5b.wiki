## Lanzamiento manual

1. **Base de datos**: sobre el directorio base: lanzar el contenedor de la base de datos con `docker-compose -f docker-compose.yml up -d database`
2. **Módulo gamey**: sobre el directorio `gamey`: ejecutar `cargo run -- --mode server --port 4000`
3. **Módulo users**: sobre el directorio `users`: ejecutar `npm run start`
4. **Módulo webapp**: sobre el directorio `webapp`: ejecutar `npm run dev`

Finalmente, entrar en [http://localhost:5173/](http://localhost:5173/).

**NOTA**: recordar ejecutar **npm install** en `users` y `webapp` por si hay alguna dependencia nueva pendiente de instalar.

## Lanzamiento con Docker

Alternativamente, la aplicación se puede lanzar con Docker en local. No es tan cómodo a la hora de desarrollar, pero es un entorno más similar al desplegado en producción.

Para ello, ejecutar:

```
docker compuse up --build -d
```

## Acceder a la aplicación:

Una vez ejecutada, la aplicación puede accederse mediante las siguientes URL:

- Aplicación web: [http://localhost](http://localhost)
- API users: [http://localhost:3000](http://localhost:3000)
- API gamey: [http://localhost:4000](http://localhost:4000)
- Documentación OpenAPI: [http://localhost:3000/api-docs](http://localhost:3000/api-docs)

Nótese que si se lanza de forma manual, la aplicación se desplegará en el puerto **5173** en vez de en el **80**.

