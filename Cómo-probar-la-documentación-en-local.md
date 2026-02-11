# Cómo probar la documentación arc42 en local

Para probar la documentación **arc42** en local, seguir los siguientes pasos:

1. Dirigirse al directorio `docs` del proyecto.
2. Ejecutar `npm run build`
3. Si todo sale bien, se genera un directorio `build` con un archivo `index.html`
4. Abre el archivo `index.html` con tu navegador y ya podrás ver la documentación en local.

Resumiendo, es hacer lo que harías para desplegar la documentación en github-pages, pero omitiendo el último paso (`npm run deploy`).

---

# Errores comunes

## Could not load PlantUML
Este error se debe a que el fichero readme de la documentación especifica el siguiente comando para instalar las dependencias:
`gem install asciidoctor asciidoctor-diagram`

Al ejecutar `npm run build`, se muestra un error "Could not load PlantUML".

Para solucionarlo, instalar la dependencia de PlantUML con el siguiente comando:

`gem install asciidoctor-diagram-plantuml`