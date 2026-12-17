# DigiCenter Gateway — Releases

Repositorio público **solo de binarios y manifiestos de actualización** del
gateway de DigiCenter. El código fuente no se publica aquí.

## Descarga

- [gateway-1.1.0.exe](gateway-1.1.0.exe)
- [manifest.json](manifest.json) — inventario firmado de la versión actual

Versión: **1.1.0**  
SHA-256 del ejecutable: `29f192641c1c329b1f24ad21bf3bd265f6eb600c7acb6dfd04e50bc5440b8676`  
Tamaño: `58883350` bytes

## Uso

Coloca `gateway.exe` en una carpeta con su `data\` (o crea el primer
administrador desde la web). Conserva tus ficheros locales: `users.json`,
`board-pass.txt`, `cvtable.json`, `board.json` y `audit.log`. El `.exe` lee `data\`
junto al propio ejecutable.

Ejemplo de arranque (ajusta la IP de la placa si hace falta):

```powershell
.\gateway.exe --board 192.168.100.190:21105 --listen 8080
```

La web queda en `http://127.0.0.1:8080/`. El ejecutable incluye la interfaz web y
el gateway; no requiere Node.js instalado.

## Actualizaciones

El ejecutable consulta por defecto:

`https://raw.githubusercontent.com/Digitoolsfw/digicenter-gateway-releases/main/manifest.json`

Al arrancar y cada 6 horas comprueba si hay una versión más nueva. Antes de
aplicarla verifica la firma Ed25519 del manifiesto, el tamaño y el SHA-256 del
ejecutable. Si hay una configuración, lectura/escritura de CV o descarga en
curso, la actualización espera. Después reinicia el gateway; los datos locales
se conservan y las sesiones en memoria se invalidan (hay que volver a entrar).

Variables opcionales:

- `DIGICENTER_UPDATE_DISABLE=1` — desactiva la comprobación de actualizaciones.
- `DIGICENTER_UPDATE_URL` — sobrescribe la URL del manifiesto.
- `DIGICENTER_UPDATE_INTERVAL_MS` — cambia el intervalo de comprobación.

La clave privada de firma no está en este repo ni en el ejecutable. Solo la
mitad pública está integrada en el gateway. No edites `manifest.json` a mano si
no vas a volver a firmarlo.
