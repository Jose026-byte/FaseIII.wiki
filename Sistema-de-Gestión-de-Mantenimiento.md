Inicio
Bienvenido a la documentación del Sistema de Gestión de Mantenimiento. Aquí encontrarás guías para usuarios, desarrolladores y administradores del sistema.
Guía de instalación
📥 Requisitos:
- Java JDK 8 o superior
- IntelliJ IDEA o similar
- Git

📦 Pasos:
1. Clona el repositorio:
   git clone https://github.com/Jose026-byte/FaseIII.git                                                                                                                                               2. Abre el proyecto en IntelliJ.
3. Ejecuta la clase Main.java.
Guía de uso (usuario final)
Esta guía muestra cómo usar el sistema desde consola:

1. Ejecuta Main.java
2. Selecciona una opción del menú:
   - Registrar mantenimiento
   - Ver historial
3. Llena los datos solicitados por el programa.
Manual técnico (para desarrolladores)
📂 Estructura de código:
- Main.java: Punto de entrada
- Mantenimiento.java: Clase de modelo
- RegistroMantenimientos.java: Lógica del sistema

🛠 Buenas prácticas:
- Usa ramas feature/* para nuevas funcionalidades
- Realiza commits con prefijo de Jira (GMA-5:)
Contribuir al proyecto
1. Clona el repositorio
2. Crea una rama con tu cambio
3. Haz commit y push
4. Abre un Pull Request hacia develop
Preguntas frecuentes (FAQ)
- ¿Puedo usar otro IDE que no sea IntelliJ?
  Sí, siempre que soporte Java.

- ¿La app funciona sin conexión?
  Sí, todo el sistema es local.

