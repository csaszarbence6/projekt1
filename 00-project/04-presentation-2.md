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

<!-- @slide A specifikáció összefoglalása -->

# A specifikáció összefoglalása

Egy asztali alkalmazás fejlesztése több résztvevős podcastfelvételek egyszerűbb szerkesztésére.

- Többsávos hang- és videókezelés.
- Közös idővonal és szinkronizálás.
- Felvételek vágása és hangsávkezelés.
- Négy számozott kameranézet (1–4).
- Manuális kameraváltás gombnyomással.
- Előnézet és videóexport.

---

<!-- @slide Felhasználói folyamat és kameranézetek -->

# Felhasználói folyamat és kameranézetek

<!-- @columns 2 4 -->

## Munkafolyamat

1. Médiafájlok importálása.
2. Résztvevők és források összekapcsolása.
3. Felvételek szinkronizálása.
4. Szerkesztés az idővonalon.
5. Kameranézetek kiválasztása.
6. Projekt mentése és exportálása.

<!-- @col-break -->

## Kameranézetek

- Négy előre beállított nézet.
- Váltás az 1–4 gombokkal.
- Váltási időpontok tárolása.
- Automatikus váltás mikrofonaktivitás alapján – továbbfejlesztési cél.

---

<!-- @slide Technológiai háttér és rendszerfelépítés -->

# Technológiai háttér és rendszerfelépítés

| Technológia | Feladat |
|---|---|
| Tauri 2 | Asztali alkalmazás |
| TypeScript | Felület és programlogika |
| Rust | Háttérfolyamatok |
| JSON | Projektadatok |
| FFmpeg | Videófeldolgozás |

## Adatfeldolgozási folyamat

**Kezelőfelület → JSON → Rust → FFmpeg**

A program a JSON projektadatokból állítja elő a rendereléshez szükséges FFmpeg-parancsokat.

---

<!-- @slide Kameraváltás programozási logikája -->

# Kameraváltás programozási logikája

A kiválasztott nézetet és a váltás időpontját a program eltárolja.

```typescript
type CameraView = 1 | 2 | 3 | 4;
type CameraChange = { time: number; view: CameraView };
const changes: CameraChange[] = [];
function changeView(view: CameraView, time: number) {
    changes.push({ time, view });
}
```

**Példa:** a felhasználó a 2-es nézetre vált a 12. másodpercben. A program ezt az időpontot és a nézet azonosítóját eltárolja a projektben.

---

<!-- @slide Megvalósítási terv és ütemezés -->

# Megvalósítási terv és ütemezés

| Időszak | Fejlesztési feladat |
|---|---|
| 1–2. hét | Tauri 2, TypeScript, Rust |
| 3–6. hét | Felület, médiaimport, JSON, idővonal |
| 7–9. hét | Szinkronizálás, FFmpeg, export |
| 10–11. hét | Kameraváltás és Pan & Zoom |
| 12–14. hét | Automatikus váltás, tesztelés, javítás |

**Prioritás:** először a manuális szerkesztés és export működjön, utána következzen az automatizálás.

---

<!-- @slide Kockázatok és várható eredmény -->

# Kockázatok és várható eredmény

<!-- @columns 2 4 -->

## Technikai kihívások

- Több médiaforrás kezelése.
- Pontos szinkronizálás.
- Renderelési teljesítmény.
- TypeScript–Rust kommunikáció.
- FFmpeg-parancsok generálása.

<!-- @col-break -->

## Elvárt eredmény

Egy működő asztali alkalmazás, amely:

- Több hang- és videóforrást kezel.
- Idővonalon teszi lehetővé a szerkesztést.
- Manuális kameraváltást biztosít.
- Menteni és visszatölteni tudja a projekteket.
- Kész videót exportál FFmpeg segítségével.

Az automatikus kameraváltás továbbfejlesztési cél.
