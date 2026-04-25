# Garzon_Post1_U7

Descripción

Este proyecto corresponde al desarrollo de la Unidad 7, enfocado en la implementación de notificaciones en Android, manejo de permisos en tiempo de ejecución y comunicación con servicios externos.

La aplicación permite gestionar correctamente el permiso de notificaciones, crear distintos canales según el tipo de alerta y recibir mensajes en tiempo real mediante Firebase Cloud Messaging (FCM), asegurando un comportamiento estable incluso cuando el usuario restringe permisos.

Objetivo

Desarrollar una aplicación Android que permita:

Solicitar permisos de notificación de forma dinámica
Configurar múltiples canales de notificación
Recibir mensajes push desde Firebase
Garantizar funcionamiento aunque el usuario rechace permisos

Tecnologías utilizadas
Kotlin
Android Studio
Firebase Cloud Messaging (FCM)
Activity Result API
Notification Channels
WorkManager

Permisos utilizados
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
<uses-permission android:name="android.permission.INTERNET"/>

Canales de notificación

Se configuraron tres tipos de canales:

general_channel → Notificaciones informativas
priority_channel → Notificaciones importantes
background_channel → Notificaciones silenciosas

Cada canal cuenta con su nivel de importancia, sonido y comportamiento definido.

Configuración de Firebase

Para habilitar las notificaciones push se realizaron los siguientes pasos:

Creación del proyecto en Firebase
Registro de la app Android
Descarga del archivo google-services.json
Ubicación en la carpeta app/
Configuración de Gradle
Dependencias principales
plugins {
    id("com.google.gms.google-services")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:32.7.0"))
    implementation("com.google.firebase:firebase-messaging-ktx")
}

Ejecución del proyecto
Clonar el repositorio
Abrir en Android Studio
Sincronizar Gradle
Ejecutar en emulador o dispositivo

Resultados y pruebas

Checkpoint 1: Permisos y configuración
Solicitud correcta del permiso de notificaciones
Manejo de respuesta del usuario
Canales visibles en configuración del sistema
Configuración funcional de cada canal

Evidencia:

![Checkpoint 1](screenshots/1.jpeg)

Checkpoint 2: Notificaciones push
Token FCM generado correctamente
Recepción de notificaciones desde Firebase
Clasificación adecuada por canal
Interacción abre la aplicación

Evidencia:

![Checkpoint 2](screenshots/2.jpeg)

Checkpoint 3: Manejo de denegación
La app no falla si el usuario rechaza permisos
Se muestra mensaje informativo
Se permite reintentar solicitud

Evidencia:

![Checkpoint 3](screenshots/3.jpeg)

Checkpoint 4: Funcionamiento general
Flujo completo sin errores
Notificaciones funcionando correctamente
Experiencia de usuario estable

Evidencia:

![Checkpoint 4](screenshots/4.jpeg)

Estructura del proyecto
app/
├── src/main/
│   ├── java/
│   │   ├── PermissionHandler.kt
│   │   ├── NotificationManagerHelper.kt
│   │   ├── MessagingService.kt
│   │   ├── AppController.kt
│   │   └── MainActivity.kt
│   ├── AndroidManifest.xml
│   └── res/
screenshots/
README.md

---

## Conclusión

El proyecto permite comprender la implementación correcta de notificaciones en Android, integrando tanto permisos como servicios externos. Se garantiza estabilidad, organización del código y una experiencia de usuario adecuada en diferentes escenarios.


