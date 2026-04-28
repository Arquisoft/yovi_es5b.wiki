Wiki del grupo **yovi_es5b**.


# Bienvenido a la Wiki de YOVI - ES5B

Este proyecto consiste en el desarrollo de una aplicación de microservicios para el curso de Arquitectura de Software (**ASW**) en la **Universidad de Oviedo**. La plataforma permite a los usuarios Jugar al juego Y contra jugadores o bots.

---

## Integrantes

| Nombre  | UO  | Usuario Github  |
|---|---|---|
| **Alejandro** Aloso Bayón | UO300216 | [alonsobayonalejandro-ctrl](https://github.com/alonsobayonalejandro-ctrl) |
| **Antonio** Postigo de Diego | UO265373  | [tonipdd](https://github.com/tonipdd) |
| **Guillermo** Gil Naves | UO300475 | [UO300475](https://github.com/UO300475) |
| **Ignacio** Torre Suárez | UO245469 | [NachoTS](https://github.com/NachoTS) |
| **Pedro** Díaz González | UO294790 | [Gedepe](https://github.com/Gedepe) |

---

## Estado del Proyecto
> [!IMPORTANT]
> La aplicacion esta actualmente en su versión inicial. Asegúrate de revisar el **Registro de Decisiones (ADR)** para entender las restricciones de la infraestructura.

| Despliegue | Calidad (Sonar) | Cobertura |
| :--- | :--- | :--- |
| ![Release](https://github.com/arquisoft/yovi_es5b/actions/workflows/release-deploy.yml/badge.svg) | [![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=Arquisoft_yovi_es5b&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Arquisoft_yovi_es5b) | [![Coverage](https://sonarcloud.io/api/project_badges/measure?project=Arquisoft_yovi_es5b&metric=coverage)](https://sonarcloud.io/summary/new_code?id=Arquisoft_yovi_es5b) |


---

## Arquitectura del Sistema
La aplicación está fragmentada en microservicios independientes para garantizar la escalabilidad y el mantenimiento:

2. **Users:** microservicio que gestiona sesiones y estadísticas de usuarios.

3. **Gamey:** microservicio que gestiona las jugadas del juego.

4. **Webapp:** microservicio que muestra el frontend principal de la aplicacióm.

---

## Tecnologías Principales (Stack)

---

> [!TIP]
> Si vas a documentar una nueva reunión, recuerda utilizar la **[Plantilla de Acta](https://github.com/Arquisoft/yovi_es5b/wiki/Acta-sesión-00-(Plantilla-para-actas))** para mantener la consistencia técnica y cronológica del diario del proyecto.