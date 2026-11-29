# Requisitos · Biblio Coffee
 
## 1. Roles
| Rol | Quién es | Qué necesita conseguir |
|-----|----------|------------------------|
| Visitante | Persona que entra a la web sin tener cuenta de usuario | Crear una cuenta de usuario |
| Usuario | Alumnos/as del IES Juan García Valdemora | Entrar en la web, pedir una mesa, iniciar el temporizador para completar la sesión de estudio y recibir un café virtual al finalizarla |
| Administrador/Bibliotecario | Responsable de la web Biblio Coffee | Gestión de la web, añadir mejoras y solución de errores | 
## 2. Requisitos funcionales
| ID | El sistema permite… | Rol | Prioridad |
|----|---------------------|-----|-----------|
| RF-01 | Consultar información general y normas de la web sin iniciar sesión o antes de registrarse | Visitante | M |
| RF-02 | Crear una cuenta de usuario mediante contraseña y correo electrónico | Visitante | M |
| RF-03 | Iniciar y cerrar sesión | Usuario | M |
| RF-04 | Consultar la disponibilidad de mesas | Usuario | M |
| RF-05 | Reservar una mesa disponible para la sesión de estudio | Usuario | M |
| RF-06 | Iniciar, pausar y finalizar el temporizador de la sesión de estudio | Usuario | M |
| RF-07 | Recibir y acumular un café virtual al completar el temporizador de la sesión de estudio | Usuario | S |
| RF-08 | Visualizar las mesas ocupadas, sesiones activas y cafés virtuales canjeados | Administrador/Bibliotecario | M |
| RF-09 | Añadir mejoras, editar o modificar funciones de la web | Administrador/Bibliotecario | S |
| RF-10 | Registrar y resolver incidencias o errores en las sesiones y reservas de las mesas | Administrador/Bibliotecario | S |
## 3. Requisitos no funcionales
| ID | Tipo | Requisito medible | ¿Cómo lo compruebo? |
|----|------|-------------------|---------------------|
| RNF-01 | Usabilidad | Reservar una mesa e iniciar el temporizador de la sesión de estudio | Prueba con un compañero |
| RNF-02 | Compatibilidad | Las reservas de mesa y el temporizador funcionan sin fallos en Chrome, Edge, Firefox y Opera | Prueba de una sesión en los cuatro navegadores |
| RNF-03 | Rendimiento | La página principal y la disponibilidad de mesas cargan en menos de 2,5 segundos | Prueba con Lighthouse de Google Chrome |
| RNF-04 | Seguridad | Contraseñas y acceso a sesiones seguras | Ciberseguridad y revisión de la base de datos |