Aquí se especificaran las decisiones arquitectonicas y organizativas tomadas en cuanto a este proyecto.

## **Decisiones Tecnológicas:**
### **Impuestas:**
Al empezar ya teniamos ciertas pautas a seguir, asi como algunas tecnologias ya elegidas a usar.
* **React & Vite:** Para construir una interfaz de usuario rápida y reactiva como Single Page Application (SPA).
* **TypeScript:** Añade tipado estático para reducir errores en el desarrollo del frontend.
* **Node.js & Express:** Entorno ligero y escalable para gestionar la lógica de usuarios y la API REST.
* **Rust:** Elegido por su alto rendimiento y seguridad de memoria para el core del motor y la lógica de bots.
* **Cargo:** Sistema de gestión de paquetes y construcción para el ecosistema Rust.

### **Escogidas:**
* **MySQL:** junto al orm "sequelize npm" para la gestión de la base de datos relacional, facilitando las operaciones CRUD y la integración con el backend de usuarios.

## **Decisiones de Organización:**
Para maximizar la eficiencia y la colaboración usaremos todas las herramientas disponibles, como GitHub para el control de versiones y la gestión de tareas a través de Issues y Projects, ademas de crear un kanban para organizar las tareas y el progreso del proyecto. 
Decidimos gestionar el proyecto usando ramas para el control de versiones, separando la rama principal "master" de las demás.

Se asignarán roles específicos a cada miembro del equipo, como desarrolladores frontend, backend y de motor de juego, para asegurar que cada área del proyecto esté bien cubierta.

Tambien usaremos Discord o Teams para la comunicación en tiempo real y la coordinación de actividades diarias.

Seguiremos la arquitectura Test Driven Design.