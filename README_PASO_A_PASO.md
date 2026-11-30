# PizzApp – Actividad sumativa Semana 6 (PMY2201)

Proyecto Android en **Kotlin + Jetpack Compose**, basado en la pizzería de Semana 4. **Se entrega el código fuente y estructura Gradle; no se entrega APK ni capturas reales.** La compilación Android debe verificarse en tu PC.

## 1. Abrir en VS Code (4 GB de RAM)

1. Descomprime `PizzApp_S6_Entrega.zip` y abre en VS Code la carpeta **PizzApp_S6_Entrega** (la carpeta que contiene `settings.gradle.kts`). No la pegues dentro de la antigua `PizzApp-S4`.
2. Comprueba que tienes **Java 21**, Android SDK (`%LOCALAPPDATA%\Android\Sdk`) y conexión a internet para descargar dependencias de Gradle.
3. En una terminal PowerShell ubicada en la raíz del proyecto, ejecuta:

   ```powershell
   $env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
   .\gradlew.bat --stop
   .\gradlew.bat :app:assembleDebug --no-daemon --max-workers=1
   ```

4. Si finaliza con `BUILD SUCCESSFUL`, busca el APK en `app\build\outputs\apk\debug\app-debug.apk`.
5. Para probar sin emulador, conecta un teléfono Android con depuración USB habilitada e instala con:

   ```powershell
   & "$env:ANDROID_HOME\platform-tools\adb.exe" devices
   & "$env:ANDROID_HOME\platform-tools\adb.exe" install -r "app\build\outputs\apk\debug\app-debug.apk"
   ```

Si no tienes un teléfono Android, necesitarás usar otro equipo o emulador para obtener las evidencias. **La carpeta `platforms/android-37.0` y `build-tools/36.0.0` que mostraste es la prevista**. El proyecto utiliza AGP 8.13.2 y Gradle 8.13; puede aparecer una advertencia porque la API 37 está por encima del máximo oficialmente verificado para AGP 8.13. Si la compilación falla por esa compatibilidad, actualiza AGP/Gradle o instala API 36 y cambia `compileSdk` a 36 (sin alterar el código Kotlin).

## 2. Estructura del proyecto

```text
PizzApp_S6_Entrega/
├── app/ (interfaz Android)
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/example/pizzapp/MainActivity.kt
├── datos/ (lógica original de la pizzería)
│   ├── build.gradle.kts
│   └── src/main/kotlin/com/example/pizzapp/datos/
│       ├── Modelos.kt
│       └── Servicios.kt
├── utilidades/ (validaciones)
│   ├── build.gradle.kts
│   └── src/main/kotlin/com/example/pizzapp/utilidades/Validaciones.kt
├── gradle/wrapper/
├── settings.gradle.kts
├── build.gradle.kts
└── Evidencias/
```

**Archivos reutilizados de Semana 4**: `Modelos.kt`, `Servicios.kt`, `Validaciones.kt`, con declaraciones `package` y ajustes de dependencias. La consola original `Main.kt` no se compila dentro de la app; su comportamiento de negocio se presenta mediante pantallas Compose.

## 3. Funciones de Semana 6 implementadas

- **AnimatedVisibility + fadeIn/fadeOut** para inicio y cambios de sección.
- **TopAppBar + DropdownMenu** con íconos y navegación: Inicio, Clientes, Productos, Pedidos.
- **CircularProgressIndicator** durante carga inicial, navegación y actualización del resumen.
- **Datos integrados**: alta y listado de clientes, catálogo con productos promocionables, creación y resumen de pedidos usando `Pedido.totalPedido` con IVA y descuentos de `CalculadoraPedidos`.
- **Estado dinámico Compose**: listas observables (`mutableStateListOf`), sin necesidad de LiveData.

**Limitaciones declaradas**: datos en memoria (se pierden al cerrar proceso); la carga local se representa con una espera de demostración; la interfaz de esta semana no incluye manejo visual de inventario, asignación de repartidores ni persistencia. Las clases originales mantienen esa lógica.

## 4. Lista de pruebas obligatorias y evidencias

- [ ] Ejecutar y comprobar aparición inicial animada.
- [ ] Capturar menú desplegable abierto mostrando los 4 íconos.
- [ ] Cambiar entre Inicio y Clientes; grabar video breve si deseas demostrar el movimiento Fade Out/Fade In (una captura estática no demuestra transición).
- [ ] Capturar `Cargando datos...` y `Generando resumen...` con indicador girando.
- [ ] Registrar un cliente válido y probar duplicado y correo incorrecto.
- [ ] Crear un pedido y verificar total con IVA y descuento.
- [ ] Capturar listado de clientes y pedidos, pantalla de inicio y estructura del proyecto.
- [ ] Guardar las imágenes **reales** en `Evidencias/` y volver a comprimir la carpeta para entregar.

## 5. Nota sobre el evaluador

La actividad exige proyecto funcionando en dispositivo/emulador y capturas reales. Esta entrega contiene **código preparado, no ejecución verificada**. No se deben sustituir evidencias reales por imágenes de ejemplo.
