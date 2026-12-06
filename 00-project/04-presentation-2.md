<!-- @slide Címlap -->

<!-- @set-align center -->

<!-- @space -->

# Többsávos podcast-videószerkesztő

**Császár Bence**

Neptun: WD7TOP

Témavezető: Laborci Gergely

Projektazonosító: 2026-LG-01

<!-- @space -->

---

<!-- @slide A specifikáció összefoglalása -->

# A specifikáció összefoglalása

A cél egy olyan asztali podcast-videószerkesztő létrehozása, amely egyszerűbbé teszi a több résztvevős felvételek utómunkáját.

- Többsávos hang- és videókezelés.
- Közös idővonal és szinkronizálás.
- Felvételek vágása és hangsávkezelés.
- Négy előre definiált, számozott kameranézet.
- Manuális kameraváltás egyetlen gombnyomással.
- Pan & Zoom, előnézet és videóexport.

---

<!-- @slide Felhasználói folyamat és kameranézetek -->

# Felhasználói folyamat és kameranézetek

<!-- @columns 2 4 -->

## Alapvető munkafolyamat

1. Médiafájlok importálása.
2. Résztvevők és források összekapcsolása.
3. Felvételek szinkronizálása.
4. Szerkesztés a közös idővonalon.
5. Kameranézetek kiválasztása.
6. Projekt mentése és videó exportálása.

<!-- @col-break -->

## Kameranézetek

- **1–4:** előre definiált kameranézetek.
- A felhasználó gombnyomással válthat közöttük.
- A váltások időpontját a program eltárolja.
- Később automatikus váltás is megvalósítható mikrofonaktivitás alapján.

---

<!-- @slide Technológiai háttér és rendszerfelépítés -->

# Technológiai háttér és rendszerfelépítés

| Technológia | Feladat |
|---|---|
| Tauri 2 | Asztali alkalmazás |
| TypeScript | Kezelőfelület és szerkesztési logika |
| Rust | Háttérműveletek és folyamatkezelés |
| JSON | Projektadatok tárolása |
| FFmpeg | Médiafeldolgozás és renderelés |

## A rendszer működése

**Kezelőfelület → TypeScript → JSON → Rust → FFmpeg**

- A felhasználói műveletek a JSON projektadatokat módosítják.
- A program a JSON alapján előállítja a szükséges FFmpeg-parancsokat.
- A Rust háttérfolyamat elindítja és felügyeli a renderelést.
- Az eredeti médiafájlok változatlanul megmaradnak.

---

<!-- @slide Kameraváltás programozási logikája -->

# Kameraváltás programozási logikája

A kiválasztott kameranézetet és annak időpontját a program egy adatszerkezetben tárolja.

## TypeScript – egyszerű megvalósítási példa

```typescript
type CameraView = 1 | 2 | 3 | 4;

interface CameraChange {
    time: number;
    view: CameraView;
}

const cameraChanges: CameraChange[] = [];

function changeCameraView(
    view: CameraView,
    timelinePosition: number
): void {
    cameraChanges.push({
        time: timelinePosition,
        view: view
    });
}
```

## Példa a tárolt adatokra

```json
{
  "cameraChanges": [
    { "time": 0, "view": 1 },
    { "time": 12, "view": 2 },
    { "time": 18.5, "view": 3 },
    { "time": 27, "view": 1 }
  ]
}
```

**Lényeg:** a program nemcsak átvált a kiválasztott nézetre, hanem a váltás időpontját is eltárolja. Ezekből az adatokból később összeállítható a végleges videó.

---

<!-- @slide Megvalósítási terv és ütemezés -->

# Megvalósítási terv és ütemezés

| Időszak | Fejlesztési feladat |
|---|---|
| 1–2. hét | Tauri 2, TypeScript és Rust alapok |
| 3–4. hét | Kezelőfelület, médiaimportálás, JSON |
| 5–6. hét | Többsávos idővonal és szerkesztés |
| 7. hét | Szinkronizálás, mentés és visszatöltés |
| 8–9. hét | FFmpeg-integráció és alapvető export |
| 10–11. hét | Kameranézet-váltás, Pan & Zoom |
| 12–13. hét | Automatikus kameraváltás |
| 14. hét | Tesztelés, hibajavítás és bemutató |

**Fejlesztési prioritás:** először a működő manuális szerkesztés és export, ezt követően az automatikus funkciók.

---

<!-- @slide Kockázatok és várható eredmény -->

# Kockázatok és várható eredmény

<!-- @columns 2 4 -->

## Főbb technikai kihívások

- Több médiaforrás egyidejű kezelése.
- Szinkronizálás pontossága.
- Renderelési idő és erőforrásigény.
- TypeScript és Rust közötti kommunikáció.
- FFmpeg-parancsok helyes generálása.
- Automatikus kameraváltás megbízhatósága.

<!-- @col-break -->

## A projekt célja

Egy olyan működő asztali alkalmazás elkészítése, amely képes:

- Több hang- és videóforrás kezelésére.
- Idővonal-alapú szerkesztésre.
- Manuális kameranézet-váltásra.
- Projektadatok mentésére és visszatöltésére.
- A kész videó FFmpeg segítségével történő exportálására.

Az automatikus kameraváltás a megvalósítás során továbbfejlesztési cél.
