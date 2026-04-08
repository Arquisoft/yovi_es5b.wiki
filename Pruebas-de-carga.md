# Pruebas de carga

A continuación se detallan las pruebas de carga llevadas a cabo con [Gatling](https://gatling.io/) sobre la instancia desplegada en Azure (http://20.199.9.107/) y los resultados obtenidos.

---

## Metodología

Para llevar a cabo las simulaciones se grabó una secuencia real de uso de la aplicación, que se repite de diferentes formas para recrear diferentes escenarios.

La secuencia consiste en:
1. Un nuevo usuario accede a la página por primera vez
2. Se registra en la aplicación
3. Juega una partida
4. Vuelve al menú principal
5. Consulta sus estadísticas
6. Cierra sesión

---

## Escenarios simulados

### Carga10

Este escenario simula una carga baja de usuarios (concretamente 10). Se espera que todos los usuarios puedan registrarse en la página, jugar y consultar sus estadísticas sin ningún problema y con tiempos de espera muy bajos.

Los resultados son los siguientes:

<img width="857" height="446" alt="image" src="https://github.com/user-attachments/assets/3ed8c69d-f8f8-49d5-b82b-26f4be286960" />

Como se puede ver, no ha habido ningún error, y los tiempos de respuesta son muy cortos. En la siguiente imagen se ve como la gran mayoría de las respuestas tardan alrededor de los 35 milisegundos:

<img width="1462" height="422" alt="image" src="https://github.com/user-attachments/assets/92ac6f87-b839-48cf-84b1-f863df2392ea" />


---

### PicoCarga100

Este escenario simula un pico inusual de 100 usuarios en la aplicación.

Los resultados de esta prueba son:

<img width="850" height="435" alt="image" src="https://github.com/user-attachments/assets/cdb829c1-c8d0-4dc1-8361-a2d758d74bb9" />

Los resultados son buenos, ya que en ningún caso la página ha dejado de responder y todos los usuarios han tenido una buena experiencia, aunque cabe destacar que un pequeño porcentaje de las peticiones (~0,5%) tardaron alrededor de 3 segundos en recibir respuesta:


<img width="1472" height="423" alt="image" src="https://github.com/user-attachments/assets/64610946-fbcc-43fb-bd40-4dcf30203de9" />


---

### Carga1000

En este caso se simula una carga muy alta de usuarios (1000 en total) que van entrando de forma escalonada para jugar.

Los resultados de esta prueba son:

<img width="847" height="434" alt="image" src="https://github.com/user-attachments/assets/b838b7f0-5631-4971-a467-9788b49bcb4f" />


Como era de esperar, la aplicación no soporta un número tan alto de usuarios concurrentes. Los primeros fallos comienzan a ocurrir cuando se sobrepasan los 500 usuarios.


<img width="1464" height="424" alt="image" src="https://github.com/user-attachments/assets/12663e41-bab5-4020-9542-13886949c74e" />


A continuación se muestran los errores ocurridos:


<img width="1463" height="204" alt="image" src="https://github.com/user-attachments/assets/358fdc3e-b1bd-423b-8c0f-04dbff9ae14b" />


Alrededor del 48% de los errores corresponde a timeouts al hacer peticiones al puerto 3000, donde se encuentra alojado el servicio de **users**. Esto demuestra que muchos usuarios no podrían registrarse en la aplicación.

Un 43% de los errores corresponde al servicio de **gamey**, alojado en el puerto 4000, por lo que muchos usuarios experimentarían caídas del servicio durante sus partidas.

El 8% restante corresponde a errores de autenticación (código 403). Esto puede deberse a que los usuarios simulados intentan navegar por la aplicación aunque no hayan conseguido registrarse debido a la sobrecarga del servicio de **users**. En un escenario real esto no ocurriría, ya que en principio los usuarios no intentarían acceder manualmente a las rutas que requieren autenticación, aunque por otro lado podrían intentar registrarse o iniciar sesión más veces, por lo que se sobrecargaría aun más el servicio **users**.

---

## Conclusiones

La aplicación responde correctamente bajo condiciones de carga normal y picos puntuales. Con 10 usuarios, todas las peticiones se resolvieron por debajo de los 0,5 segundos sin ningún error, cumpliendo los requisitos de calidad, y con el pico de 100 usuarios simultáneos el sistema siguió siendo estable, con únicamente un ~0,5% de peticiones rozando los 3 segundos.
El límite de la infraestructura actual se sitúa en torno a los 500 usuarios concurrentes. A partir de ese punto, los servicios de **users** (puerto 3000) y **gamey** (puerto 4000) comienzan a saturarse, acumulando entre ambos más del 90% de los errores registrados en la prueba de 1000 usuarios.
Para soportar cargas mayores sería necesario escalar o replicar estos dos servicios, que se han identificado como los cuellos de botella principales del sistema.