FitPulse Wiki



Introducción
FitPulse es una aplicación móvil desarrollada en Android Studio por el grupo PatitoDev, diseñada para ayudarte a mantener un estilo de vida saludable mediante el seguimiento de actividades físicas, dieta, y hábitos diarios. La aplicación ofrece una interfaz intuitiva, seguimiento de progreso y estadísticas detalladas para ayudar a los usuarios a alcanzar sus objetivos de bienestar.

Integrantes del Proyecto
Simón
Alejandra
Juan Felipe Morales
Andrés Vergara Cano
Andrés
Daniel Terán
Secciones de la Wiki
1. [Descripción General del Proyecto](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#descripci%C3%B3n-general-del-proyecto)
Objetivos
Público objetivo
Funcionalidades principales
2. [Arquitectura del Proyecto](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#arquitectura-del-proyecto)
Descripción de la arquitectura
Estructura del código
Patrones de diseño utilizados
3. [Guía de Instalación](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#gu%C3%ADa-de-instalaci%C3%B3n)
Requisitos previos
Pasos para clonar y ejecutar el proyecto
4. [Uso de la Aplicación](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#uso-de-la-aplicaci%C3%B3n)
Guía rápida de uso
Descripción de las funcionalidades
5. [Contribución](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#contribuci%C3%B3n)
Normas para contribuir
Estructura de los Pull Requests
6. [Preguntas Frecuentes](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#preguntas-frecuentes)
Respuestas a problemas comunes
7. [Licencia](https://github.com/ICM2430/FitPulse/wiki/_new?wiki%5Bname%5D=_Footer#licencia)
Detalles sobre la licencia del proyecto
Descripción General del Proyecto
Objetivos
El objetivo de FitPulse es proporcionar a los usuarios una herramienta que les permita llevar un registro de sus actividades físicas, dieta, y otros hábitos relacionados con la salud, para promover un estilo de vida equilibrado y activo.

Público Objetivo
La aplicación está dirigida a personas interesadas en mejorar su salud física y mental, ya sean principiantes o atletas experimentados.

Funcionalidades Principales
Seguimiento de Actividad Física: Registra ejercicios y actividades diarias.
Monitoreo de Dieta: Lleva un registro de las comidas y calorías consumidas.
Estadísticas y Gráficas: Visualiza el progreso a través de gráficos y estadísticas.
Recordatorios y Notificaciones: Establece metas y recibe recordatorios para cumplirlas.
Arquitectura del Proyecto
Descripción de la Arquitectura
FitPulse utiliza una arquitectura basada en [MVVM (Model-View-ViewModel)](https://developer.android.com/topic/libraries/architecture/viewmodel) para separar la lógica de la interfaz de usuario, facilitando así el mantenimiento y escalabilidad del código.

Estructura del Código
El proyecto se divide en los siguientes módulos:

Model: Contiene las clases que representan los datos y la lógica del negocio.
View: Incluye las actividades y fragmentos que componen la interfaz de usuario.
ViewModel: Gestiona la lógica de la UI y comunica los datos entre el Model y el View.
Patrones de Diseño Utilizados
MVVM: Para separar la lógica de negocio de la lógica de la interfaz.
Repository Pattern: Para gestionar la comunicación con bases de datos y APIs.
Guía de Instalación
Requisitos Previos
Android Studio 4.0 o superior
JDK 8 o superior
Gradle 6.5 o superior
Pasos para Clonar y Ejecutar el Proyecto
Clonar el repositorio:
bash
Copiar código
git clone https://github.com/usuario/fitpulse.git
Abrir el proyecto en Android Studio.
Sincronizar Gradle y ejecutar la aplicación en un dispositivo o emulador.
Uso de la Aplicación
Guía Rápida de Uso
Registro: Los nuevos usuarios pueden registrarse proporcionando sus datos básicos.
Dashboard: La pantalla principal muestra un resumen de la actividad diaria.
Registrar Actividad: Los usuarios pueden añadir nuevas actividades físicas.
Ver Estadísticas: Accede a gráficas que muestran el progreso en diferentes periodos.
Descripción de las Funcionalidades
Actividad: Detalla cómo registrar, editar y eliminar actividades físicas.
Dieta: Explica cómo llevar un registro de las comidas.
Notificaciones: Configuración de recordatorios personalizados.
Contribución
Normas para Contribuir
Crear una nueva rama para cada funcionalidad o corrección.
Seguir las convenciones de estilo de código.
Incluir pruebas unitarias cuando sea posible.
Enviar un Pull Request describiendo claramente los cambios realizados.
Estructura de los Pull Requests
Título: Descripción breve del cambio.
Descripción: Detalles sobre lo que se ha cambiado y por qué.
Relacionado con: Menciona el issue relacionado.
Preguntas Frecuentes
¿Cómo restablecer la contraseña?
Instrucciones para recuperar la contraseña mediante la opción "¿Olvidaste tu contraseña?".

¿La aplicación funciona sin conexión?
Sí, la mayoría de las funcionalidades están disponibles sin conexión, pero algunos datos se sincronizarán cuando se restablezca la conexión.

Licencia
Este proyecto está licenciado bajo la MIT License.