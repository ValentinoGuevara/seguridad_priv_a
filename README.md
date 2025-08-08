
# 🔒 **Seguridad y Privacidad Android - Demostración de Permisos y Protección de Datos**

**Desarrollado por:** Valentino Guevara  
**Correo:** [202114033@uns.edu.pe](mailto:202114033@uns.edu.pe)  
**GitHub:** [ValentinoGuevara](https://github.com/ValentinoGuevara)  
**Curso:** Aplicaciones Móviles - Semana 14  

<div align="center">
  <img src="screenshots6/imagen1.jpg" width="200" alt="Pantalla Principal de Seguridad">
</div>

## 🛠️ **Tecnologías Utilizadas**

<div align="center">
  <a href="https://kotlinlang.org/">
    <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin" alt="Kotlin">
  </a>
  <a href="https://developer.android.com/jetpack">
    <img src="https://img.shields.io/badge/Android_Jetpack-2196F3?style=for-the-badge&logo=android" alt="Android Jetpack">
  </a>
  <a href="https://www.zetetic.net/sqlcipher/">
    <img src="https://img.shields.io/badge/SQLCipher-1D89FF?style=for-the-badge&logo=database" alt="SQLCipher">
  </a>
  <a href="https://developer.android.com/reference/android/hardware/biometrics/BiometricPrompt">
    <img src="https://img.shields.io/badge/BiometricPrompt-4CAF50?style=for-the-badge&logo=android" alt="BiometricPrompt">
  </a>
  <a href="https://developer.android.com/reference/android/hardware/camera2/package-summary">
    <img src="https://img.shields.io/badge/Camera2_API-FF5722?style=for-the-badge&logo=android" alt="Camera2 API">
  </a>
</div>

## 🔍 **¿Cómo funciona la aplicación?**

**Seguridad y Privacidad Android** es una aplicación que demuestra el manejo seguro de permisos y la protección de datos personales en Android. La app utiliza **SQLCipher** para encriptar datos sensibles, implementa **BiometricPrompt** para autenticación biométrica y gestiona permisos en tiempo de ejecución para garantizar un acceso seguro a funcionalidades como cámara, micrófono, ubicación y contactos.

---

### 🏗️ **Arquitectura y Flujo**

1. **Gestión de Permisos**:
   - Solicitud dinámica de permisos para cámara, micrófono, ubicación, contactos, etc.
   - Permite al usuario ver y controlar el estado de cada permiso.

2. **Protección de Datos**:
   - Uso de **SQLCipher** para el almacenamiento encriptado de datos sensibles.
   - **Logs de acceso** encriptados y almacenados de forma segura.

3. **Autenticación Biométrica**:
   - Implementación de **BiometricPrompt** para acceder a los logs y proteger la información sensible.

4. **Seguridad Avanzada**:
   - Sistema de auditoría para detectar intentos de acceso sospechosos y alertas de seguridad.
   - **Rate limiting** y otros mecanismos de seguridad para proteger la integridad de los datos.

---

### 🌟 **Características Destacadas**

| Característica | Descripción |
|----------------|-------------|
| 🔒 **Protección de datos** | Encriptación de datos con **SQLCipher** y gestión segura de logs |
| 🎥 **Permisos de cámara y micrófono** | Solicitud dinámica de permisos y manejo seguro de acceso |
| 🌍 **Ubicación segura** | Acceso controlado a la ubicación del usuario |
| 🔑 **Autenticación biométrica** | Acceso protegido mediante **BiometricPrompt** |
| 📂 **Logs encriptados** | Logs de acceso almacenados de manera segura con auditoría |
| 🕵️‍♂️ **Seguridad avanzada** | Detección de accesos sospechosos y alertas en tiempo real |

---

### 📱 **Capturas de Pantalla**

<div align="center">
  <table>
    <tr>
      <td><img src="screenshots6/imagen1.jpg" width="200" alt="Pantalla principal"></td>
      <td><img src="screenshots6/imagen2.jpg" width="200" alt="Permisos solicitados"></td>
      <td><img src="screenshots6/imagen3.jpg" width="200" alt="Autenticación biométrica"></td>
    </tr>
    <tr>
      <td><img src="screenshots6/imagen4.jpg" width="200" alt="Protección de datos"></td>
      <td><img src="screenshots6/imagen5.jpg" width="200" alt="Alertas de seguridad"></td>
      <td><img src="screenshots6/imagen6.jpg" width="200" alt="Logs de acceso"></td>
    </tr>
    <tr>
      <td><img src="screenshots6/imagen7.jpg" width="200" alt="Pantalla de inicio"></td>
      <td><img src="screenshots6/imagen8.jpg" width="200" alt="Vista de logs"></td>
      <td><img src="screenshots6/imagen9.jpg" width="200" alt="Vista de alertas"></td>
    </tr>
    <tr>
      <td><img src="screenshots6/imagen10.jpg" width="200" alt="Protección biométrica"></td>
      <td><img src="screenshots6/imagen11.jpg" width="200" alt="Acceso a datos protegidos"></td>
      <td><img src="screenshots6/imagen12.jpg" width="200" alt="Configuración de seguridad"></td>
    </tr>
    <tr>
      <td><img src="screenshots6/imagen13.jpg" width="200" alt="Pantalla de permisos"></td>
    </tr>
  </table>
  <p>Interfaz clara y moderna para gestionar permisos y protección de datos.</p>
</div>

---

## 🛠️ **Implementación Técnica**

### 🧩 **Gestión de Permisos y Seguridad**

```kotlin
// Ejemplo de solicitud de permiso de cámara
if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) 
    != PackageManager.PERMISSION_GRANTED) {
    ActivityCompat.requestPermissions(this, 
        arrayOf(Manifest.permission.CAMERA), REQUEST_CODE_CAMERA)
}
```

### 🧱 **Dependencias y Herramientas**

| Herramienta | Uso |
|-------------|-----|
| **Kotlin** | Lenguaje principal de la aplicación |
| **Android Jetpack** | Componentes modernos para la arquitectura de la app |
| **SQLCipher** | Encriptación de base de datos para almacenamiento seguro |
| **Camera2 API** | Manejo avanzado de la cámara |
| **BiometricPrompt** | Autenticación biométrica para proteger acceso a datos |

---

## 🚀 **¿Cómo Ejecutarla?**

1. Clona el repositorio:  
   ```bash
   git clone https://github.com/ValentinoGuevara/seguridad_priv_a.git
   ```

2. Abre en **Android Studio** y espera que sincronice Gradle.

3. Ejecuta la aplicación en tu emulador o dispositivo físico.

---

## 🧩 **Posibles Mejoras Futuras**

- 🧑‍💻 **Integración de medidas de protección adicionales** como **certificate pinning**.
- 🛡 **Implementación de una auditoría más avanzada** con **blockchain**.
- 🔐 **Mejoras en la encriptación de datos** con **HMAC** y **rotación de claves**.

---

## 📚 **Contexto Académico**

Este proyecto fue desarrollado como parte de la **Semana 14** del curso de **Aplicaciones Móviles**, con el objetivo de aplicar principios de **seguridad móvil** y **protección de datos** en aplicaciones Android.

---

## 📜 **Licencia**

**© 2025 - Valentino Guevara**  
Prohibido el uso comercial sin autorización expresa.

<div align="center">
  <img src="screenshots6/app_demo.gif" width="300" alt="Demo Seguridad">
  <p>¡Explora el código y contribuye!</p>
  <a href="https://github.com/ValentinoGuevara/seguridad_priv_a.git">
    <img src="https://img.shields.io/badge/VER_EN_GITHUB-181717?style=for-the-badge&logo=github">
  </a>
</div>

---
