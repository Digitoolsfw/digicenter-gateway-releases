# DigiCenter Gateway — Releases

Idiomas: [Español](README.md) · [English](README.en.md) · [Magyar](README.hu.md)

Repositorio público **solo de binarios y manifiestos de actualización** del
gateway de DigiCenter. El código fuente no se publica aquí.

## Descarga

- [gateway-1.1.7.exe](gateway-1.1.7.exe)
- [manifest.json](manifest.json) — inventario firmado de la versión actual

Versión: **1.1.7**  
SHA-256 del ejecutable: `1305c1b63e61ea2cd4071b7fa3c847787961cb9a170df6be0451b578d06b04f4`  
Tamaño: `59255773` bytes

**Novedades 1.1.7:** el diagnóstico y la telemetría son solo para el rol `developer` (pestañas Monitor y Diagnóstico, valores analógicos en vivo, RailCom y datos técnicos); los demás roles reciben `forbidden` y no ven esos datos. Incluye los arreglos de 1.1.6: toda escritura de CV se confirma con relectura; si la verificación POM da NACK se reintenta el ciclo completo; el 0x88 separa la dirección detectada de Canal_1 (0 si no hay respuesta) de la telemetría de Canal_2 de la locomotora seleccionada; la lista 0xC5 no cambia.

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
