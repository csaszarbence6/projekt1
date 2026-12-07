---
project_outline: "[[00-project/01-project-outline]]"
---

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

<!-- @slide A projekt célja -->

# A projekt célja

Egy asztali alkalmazás fejlesztése több résztvevős podcastfelvételek szerkesztésére.

- Több hang- és videóforrás kezelése.
- Közös idővonal és szinkronizálás.
- Felvételek vágása.
- Négy számozott kameranézet.
- Manuális kameraváltás.
- Videóexport.

---

<!-- @slide Kameranézetek és felhasználás -->

# Kameranézetek és felhasználás

<!-- @columns 2 4 -->

## Manuális vezérlés

- 1-es nézet
- 2-es nézet
- 3-as nézet
- 4-es nézet

A felhasználó gombnyomással vált a nézetek között.

<!-- @col-break -->

## További lehetőség

- Mikrofonaktivitás figyelése.
- Beszélő felismerése.
- Automatikus kameraváltás.

Az automatizálás továbbfejlesztési cél.

---

<!-- @slide Technológiai háttér -->

# Technológiai háttér

| Technológia | Feladat |
|---|---|
| Tauri 2 | Asztali alkalmazás |
| TypeScript | Felület és logika |
| Rust | Háttérműveletek |
| JSON | Projektadatok |
| FFmpeg | Videófeldolgozás |

**Adatfolyam:**

Felület → JSON → Rust → FFmpeg

---

<!-- @slide Kameraváltás programozási logikája -->

# Kameraváltás programozási logikája

A program eltárolja a kiválasztott nézetet és annak időpontját.

```typescript
type CameraView = 1 | 2 | 3 | 4;
type CameraChange = { time: number; view: CameraView };
const changes: CameraChange[] = [];
function changeView(view: CameraView, time: number) {
    changes.push({ time, view });
}
```

**A váltások később a JSON projektfájlba menthetők.**

---

<!-- @slide Megvalósítási ütemterv -->

# Megvalósítási ütemterv

| Időszak | Feladat |
|---|---|
| 1–3. hét | Tauri, TypeScript, Rust, kezelőfelület |
| 4–6. hét | Médiaimportálás, JSON, idővonal |
| 7–9. hét | Szinkronizálás és FFmpeg-export |
| 10–11. hét | Manuális kameraváltás, Pan & Zoom |
| 12–14. hét | Automatizálás és tesztelés |

---

<!-- @slide Várható eredmény és kockázatok -->

# Várható eredmény és kockázatok

<!-- @columns 2 4 -->

## Várható eredmény

- Többsávos szerkesztés.
- Manuális kameraváltás.
- Projektmentés és visszatöltés.
- Videóexport.

<!-- @col-break -->

## Főbb kihívások

- Médiaforrások szinkronizálása.
- Renderelési teljesítmény.
- FFmpeg-integráció.
- Automatikus váltás megbízhatósága.
