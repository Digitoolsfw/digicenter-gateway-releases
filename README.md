# DigiCenter Gateway — Releases

Idiomas: [Español](README.md) · [English](README.en.md) · [Magyar](README.hu.md)

Repositorio público **solo de binarios y manifiestos de actualización** del
gateway de DigiCenter. El código fuente no se publica aquí.

## Descarga

- [gateway-1.1.9.exe](gateway-1.1.9.exe)
- [manifest.json](manifest.json) — inventario firmado de la versión actual

Versión: **1.1.9**  
SHA-256 del ejecutable: `57a0c106ce617d4d187d0c1d02dd32d603c72226614fb0e3f824a9cc36c59af2`  
Tamaño: `59264417` bytes

**Novedades 1.1.9:** LOCO info lee por Direct, en orden, CV8→CV7→CV1→CV17→CV18→CV29 (timeout 3 s, hasta 3 intentos), mostrando cada valor; al terminar sale de programación y enciende la vía. Toda lectura/escritura Direct exitosa enciende la vía. El diagnóstico/telemetría solo developer queda limitado a la pestaña Diagnóstico; Monitor, valores analógicos y RailCom siguen visibles para todos. Incluye los arreglos anteriores de CV y RailCom 0x88.

## Uso

Coloca `gateway.exe` en una carpeta con su `data\` (o crea el primer
administrador desde la web). Conserva tus ficheros locales: `users.json`,
`board-pass.txt`, `cvtable.json`, `board.json` y `audit.log`. El `.exe` lee `data\`
junto al propio ejecutable.

Ejemplo de arranque (ajusta la IP de la placa si hace falta):

```powershell
.\gateway.exe --board 192.168.0.102:21105 --listen 8080
```

La web queda en `http://127.0.0.1:8080/`. El ejecutable incluye la interfaz web y
el gateway; no requiere Node.js instalado.

Al arrancar, el ejecutable abre la web en el navegador por defecto del usuario.
Se puede desactivar con `--no-open` o `DIGICENTER_OPEN_BROWSER=0`.

## Actualizaciones

El ejecutable consulta por defecto:

`https://raw.githubusercontent.com/Digitoolsfw/digicenter-gateway-releases/main/manifest.json`

Al arrancar y cada 6 horas comprueba si hay una versión más nueva. Antes de
aplicarla verifica la firma Ed25519 del manifiesto, el tamaño y el SHA-256 del
ejecutable. Si hay una configuración, lectura/escritura de CV o descarga en
curso, la actualización espera. Después reinicia el gateway; los datos locales
se conservan y las sesiones en memoria se invalidan (hay que volver a entrar).
La página **Ajustes de DigiCenter** muestra una píldora con el estado
(“Actualizaciones: al día” o “Actualización disponible”) y una región
`aria-live` anuncia los cambios a los lectores de pantalla. Tras un reinicio
automático no se abre otra pestaña del navegador.

El manifiesto de actualización está firmado con Ed25519, pero el ejecutable
**no está firmado con Authenticode**. Windows puede mostrar un aviso de
SmartScreen al descargarlo o ejecutarlo; no afecta al actualizador.

Variables opcionales:

- `DIGICENTER_UPDATE_DISABLE=1` — desactiva la comprobación de actualizaciones.
- `DIGICENTER_UPDATE_URL` — sobrescribe la URL del manifiesto.
- `DIGICENTER_UPDATE_INTERVAL_MS` — cambia el intervalo de comprobación.

La clave privada de firma no está en este repo ni en el ejecutable. Solo la
mitad pública está integrada en el gateway. No edites `manifest.json` a mano si
no vas a volver a firmarlo.
