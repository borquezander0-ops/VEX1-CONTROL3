VEX-1 CONTROL - DAN ROBOTICS
Proyecto base Android con Capacitor 7 y Bluetooth clásico SPP.

IMPORTANTE
- Este proyecto es una base funcional de integración, no un APK ya compilado.
- Usa el complemento @nosslabs/bluetooth-classic (Bluetooth clásico SPP).
- El ESP32 debe anunciarse como VEX-1-MARK-II.
- El firmware esperado transmite:
  DATA,movimiento,oscuridad,temperatura,humedad,modo,ojos,alarma
  con valores numéricos 0/1 para estados.
- Los comandos enviados terminan en salto de línea: OJOS ON, OJOS OFF,
  AUTO ON, AUTO OFF, ALARMA, SILENCIO, TODO ON, TODO OFF y ESTADO.

COMPILAR LOCALMENTE
1. Instala Node.js 20 o superior y Android Studio/Android SDK.
2. Abre esta carpeta en VS Code.
3. En la terminal ejecuta:
   npm install
   npm run build
   npx cap add android
   npx cap sync android
   npx cap open android
4. En Android Studio compila con Build > Build APK(s).

COMPILAR EN LA NUBE CON GITHUB ACTIONS
1. Crea un repositorio nuevo en GitHub.
2. Sube todos los archivos y carpetas de este proyecto.
3. Abre la pestaña Actions.
4. Selecciona "Build VEX-1 CONTROL APK".
5. Pulsa Run workflow.
6. Cuando termine, abre la ejecución y descarga el artefacto
   VEX1-CONTROL-debug-apk. Dentro estará app-debug.apk.

NOTAS DE BLUETOOTH
- En Android, activa Bluetooth y empareja VEX-1-MARK-II en Ajustes.
- Después abre la app y pulsa BUSCAR Y CONECTAR VEX-1.
- Concede el permiso Bluetooth cuando Android lo solicite.
- Si el plugin no solicita permisos correctamente en tu versión de Android,
  habrá que revisar AndroidManifest.xml y la implementación nativa del plugin.
- La lectura se procesa por líneas DATA,... terminadas en salto de línea.
