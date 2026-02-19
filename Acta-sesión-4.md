# Acta sesión 4 [Yovi_es5b]

Acta tomada el **19/02/2026**.

## Participantes

| Asiste  | Nombre  | UO  | Usuario Github  |
|---|---|---|---|
| **SÍ** | **Alejandro** Alonso Bayón | UO300216 | [alonsobayonalejandro-ctrl](https://github.com/alonsobayonalejandro-ctrl) |
| **SÍ**  | **Antonio** Postigo de Diego | UO265373  | [tonipdd](https://github.com/tonipdd) |
| **SÍ**  | **Guillermo** Gil Naves | UO300475 | [UO300475](https://github.com/UO300475) |
| **SÍ** | **Ignacio** Torre Suárez | UO245469 | [NachoTS](https://github.com/NachoTS) |
| **SÍ** | **Pedro** Díaz González | UO294790 | [Gedepe](https://github.com/Gedepe) |

## Revisión de tareas anteriores

| Tarea  | Enlaces  | Asignados  | Estado |
|--------|----------|------------|--------|
| Elaborar punto 3 de la documentación | [#9](https://github.com/Arquisoft/yovi_es5b/issues/9) | **Antonio** Postigo de Diego | Completado |
| Revisar documentación arc42 | [#22](https://github.com/Arquisoft/yovi_es5b/issues/22) | Todos | Completado |
| Crear registro de decisiones | [#23](https://github.com/Arquisoft/yovi_es5b/issues/23) | Pedro | Completado |
| Crear backend de base de datos | [#24](https://github.com/Arquisoft/yovi_es5b/issues/24) | Ignacio | En progreso |
| Crear fronted de registro de usuarios en webapp | [#25](https://github.com/Arquisoft/yovi_es5b/issues/25) | Ignacio, Guille | En progreso |
| Crear acta de reunión 2.1 | [#16](https://github.com/Arquisoft/yovi_es5b/issues/16) | Bayón | Completado |
| Desplegar aplicación en Azure | [#26](https://github.com/Arquisoft/yovi_es5b/issues/26) | Ignacio | Completado |
| Conectar backend de Rust | [#27](https://github.com/Arquisoft/yovi_es5b/issues/27) | Ignacio, Bayón | Completado |

## Reparto de trabajo

| Tarea  | Enlaces  | Asignados  |
|--------|----------|------------|
| Crear Base de Datos | [#37](https://github.com/Arquisoft/yovi_es5b/issues/37) | Pedro, Guille, Bayon |
| Crear fronted de registro de usuarios en webapp | [#25](https://github.com/Arquisoft/yovi_es5b/issues/25) | Ignacio, Guille |
| Crear interfaz del juego | [#49](https://github.com/Arquisoft/yovi_es5b/issues/49) | Guille |
| Interfaz funcional del juego | [#50](https://github.com/Arquisoft/yovi_es5b/issues/50) | Antonio, Ignacio |
| Crear formularios de registro e inicio de sesión | [#51](https://github.com/Arquisoft/yovi_es5b/issues/51) | Bayon |
| Conexión de formularios con base de datos | [#52](https://github.com/Arquisoft/yovi_es5b/issues/52) | Bayon  |
| Partida jugable con bot aleatorio | [#53](https://github.com/Arquisoft/yovi_es5b/issues/53) | Antonio, Nacho |
| Registrar histórico de partidas jugadas | [#54](https://github.com/Arquisoft/yovi_es5b/issues/54) | ... |
| Crear menú de estadísticas | [#55](https://github.com/Arquisoft/yovi_es5b/issues/55) | ... |
| Permitir jugar partida jugador vs jugador | [#56](https://github.com/Arquisoft/yovi_es5b/issues/56) | ... |

## Decisiones tomadas

Durante esta reunión creamos un [milestone](https://github.com/Arquisoft/yovi_es5b/milestone/2) para la entrega de la semana 9 de abril

Tambien tuvimos una revisión con el profesor de laboratorio y nos comento las siguientes mejoras:
* Añadir enlaces a las pull request en las issues
* Completar el punto 1 de los requisitos de la documentación
* En el 1.2 bajar los 4s de espera razonable en el rendimiento
* En el 1.3 añadir a los stakeholders los "profesores de la asignatura", no solo pablo
* En el 2 mejorar las restricciones, cosas que no podemos cambiar
* En el 3.2 del uml el bot es externo, aclarar la diferencia entre bot interno y externos
* En el 5 arreglar flecha del uml que sale cortada
* En el 5.2.1 poner la base de datos en el uml
* En el 6.3 meter users para guardar resultados en el uml
* En el 7.1 simplificar, sobran cajas intermedias (User, Gamey y Webapp)