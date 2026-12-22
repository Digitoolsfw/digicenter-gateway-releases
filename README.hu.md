# DigiCenter Gateway — Kiadások

Nyelvek: [Español](README.md) · [English](README.en.md) · [Magyar](README.hu.md)

Nyilvános adattár, amely **csak a DigiCenter gateway binárisait és aláírt
frissítési jegyzékét** tartalmazza. A forráskód itt nem jelenik meg.

## Letöltés

- [gateway-1.1.9.exe](gateway-1.1.9.exe)
- [manifest.json](manifest.json) — az aktuális verzió aláírt jegyzéke

Verzió: **1.1.9**  
Az .exe SHA-256 értéke: `57a0c106ce617d4d187d0c1d02dd32d603c72226614fb0e3f824a9cc36c59af2`  
Méret: `59264417` bájt

**Újdonságok az 1.1.9-ben:** A LOCO info Direct módban sorban olvassa a CV8→CV7→CV1→CV17→CV18→CV29 értékeket (3 s időtúllépés, legfeljebb 3 próba), minden értéket megjelenít; a végén kilép a programozási módból és bekapcsolja a vágányt. Minden sikeres Direct CV-olvasás/írás bekapcsolja a vágányt. A csak fejlesztőnek szóló diagnosztika/telemetria a Diagnosztika lapra korlátozódik; a Monitor, az élő analóg értékek és a RailCom mindenki számára látható marad. Az 1.1.6/1.1.7 CV- és RailCom 0x88 javításai is benne vannak.

## Használat

Helyezd a `gateway.exe` fájlt egy mappába a `data\` mappájával (vagy hozd létre
az első rendszergazdát a webes felületről). Őrizd meg a helyi fájlokat:
`users.json`, `board-pass.txt`, `cvtable.json`, `board.json` és `audit.log`.
Az `.exe` a saját maga mellett lévő `data\` mappát használja.

Példa indításra (ha szükséges, igazítsd a központ IP-címét):

```powershell
.\gateway.exe --board 192.168.0.102:21105 --listen 8080
```

A webes felület a `http://127.0.0.1:8080/` címen érhető el. Az `.exe` tartalmazza
a webes felületet és a gateway-t; nem igényel Node.js-t.

Indításkor az `.exe` az alapértelmezett böngészőben nyitja meg a webes felületet.
Letiltható a `--no-open` kapcsolóval vagy a `DIGICENTER_OPEN_BROWSER=0`
beállítással.

## Frissítések

Az `.exe` alapértelmezés szerint ezt kérdezi le:

`https://raw.githubusercontent.com/Digitoolsfw/digicenter-gateway-releases/main/manifest.json`

Indításkor és 6 óránként ellenőrzi, hogy van-e újabb verzió. Telepítés előtt
ellenőrzi a jegyzék Ed25519 aláírását, a méretet és az `.exe` SHA-256 értékét.
Ha éppen konfiguráció, CV-olvasás/írás vagy letöltés folyik, a frissítés vár.
Ezután újraindítja a gateway-t; a helyi adatok megmaradnak, a memóriában lévő
munkamenetek érvénytelenné válnak (újra kell jelentkezni). A **DigiCenter
beállítások** oldal píldorán mutatja az állapotot („Frissítések: naprakész”
vagy „Frissítés elérhető”), és egy `aria-live` régió bemondja a változásokat a
képernyőolvasóknak. Automatikus újraindítás után nem nyílik újabb böngészőlap.

A frissítési jegyzék Ed25519 aláírással rendelkezik, de maga az `.exe` **nem
Authenticode-aláírt**. A Windows SmartScreen figyelmeztetést mutathat letöltéskor
vagy indításkor; ez nem érinti a frissítőt.

Opcionális környezeti változók:

- `DIGICENTER_UPDATE_DISABLE=1` — letiltja a frissítésellenőrzést.
- `DIGICENTER_UPDATE_URL` — felülírja a jegyzék URL-jét.
- `DIGICENTER_UPDATE_INTERVAL_MS` — módosítja az ellenőrzés időközét.

A titkos aláíró kulcs nincs ebben az adattárban és az `.exe`-ben sem. Csak a
nyilvános fele van beépítve a gateway-be. Ne szerkeszd kézzel a `manifest.json`
fájlt, ha nem írod alá újra.
