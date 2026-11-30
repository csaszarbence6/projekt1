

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

A cél egy olyan podcast-videószerkesztő létrehozása, amely egyszerűbbé teszi a több résztvevős felvételek utómunkáját.

- Többsávos hang- és videókezelés.
- Közös idővonal és szinkronizálás.
- Vágás és hangsávkezelés.
- Automatikus kameraváltás.
- Pan & Zoom funkció.
- Előnézet és videóexport.

---

<!-- @slide Fő felhasználói utak és követelmények -->

# Fő felhasználói utak és követelmények

<!-- @columns 2 4 -->

## Alap munkafolyamat

- Médiafájlok importálása.
- Résztvevők és források összekapcsolása.
- Felvételek szinkronizálása.
- Timeline-alapú szerkesztés.
- Exportálás.

<!-- @col-break -->

## Tervezett automatizálás

- Beszélő felismerése hangaktivitás alapján.
- Automatikus kameraváltás.
- Kameranézetek módosítása.
- Manuális felülbírálás lehetősége.

---

<!-- @slide Kezdeti technikai javaslat -->

# Kezdeti technikai javaslat

- **Electron** – asztali alkalmazás.
- **TypeScript / JavaScript** – alkalmazáslogika.
- **FFmpeg** – médiafeldolgozás és renderelés.
- Közös idővonal-alapú adatmodell.
- Hangaktivitás-elemzés az automatikus kameraváltáshoz.

A technológiák kiválasztása tesztelés és összehasonlítás alapján történik.

---

<!-- @slide A 2. félév megvalósítási terve -->

# A 2. félév megvalósítási terve

<!-- @columns 2 4 -->

## Alapfunkciók

- Alkalmazás és kezelőfelület.
- Médiaimportálás.
- Timeline kialakítása.
- Szinkronizálás és vágás.
- Hang- és videóelőnézet.

<!-- @col-break -->

## További funkciók

- Automatikus kameraváltás.
- Pan & Zoom.
- Renderelés és export.
- Projektmentés és visszatöltés.
- Tesztelés és optimalizálás.

---

<!-- @slide Nyitott kockázatok és következő lépések -->

# Nyitott kockázatok és következő lépések

<!-- @columns 2 4 -->

## Nyitott kockázatok

- Több médiaforrás teljesítményigénye.
- Renderelési idő.
- Szinkronizálási pontosság.
- Automatikus kameraváltás megbízhatósága.
- Több beszélő egyidejű kezelése.

<!-- @col-break -->

## Következő lépések

- Funkciók pontosítása konzultáción.
- MVP meghatározása.
- Technológiák tesztelése.
- Adatmodell kialakítása.
- Prototípus fejlesztése.

