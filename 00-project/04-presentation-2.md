

---
project_outline: [[00-project/01-project-outline]]
---

# Többsávos podcast-videószerkesztő

**Szerző:** Császár Bence  
**Neptun:** WD7TOP  
**Témavezető:** Laborci Gergely  
**Projektazonosító:** 2026-LG-01

---

# A specifikáció összefoglalása

A projekt célja egy olyan asztali alkalmazás fejlesztése, amely több résztvevő hang- és videófelvételének kezelését, szinkronizálását és szerkesztését teszi lehetővé podcastok készítése során.

Az alkalmazás célja, hogy egyszerűbbé és hatékonyabbá tegye a podcastvideók utómunkáját, különösen olyan esetekben, amikor a résztvevők külön hang- és videófelvételekkel rendelkeznek.

A tervezett fő funkciók közé tartozik a médiafájlok importálása, közös idővonalon történő kezelése, szinkronizálása, vágása, valamint a kész videó előnézete és exportálása.

A projekt további tervezett funkciója az automatikus kameraváltás, amely a résztvevők külön mikrofonfelvételeinek hangaktivitását elemezve megpróbálja meghatározni az aktuális beszélőt, és annak kameraképét megjeleníteni.

A Pan & Zoom funkció lehetőséget biztosíthat különböző képkivágások és kameranézetek létrehozására, ezáltal dinamikusabb videók készítésére.

Az alkalmazás elsősorban podcastkészítők és több résztvevővel dolgozó tartalomgyártók számára készül.

---

# Fő felhasználói utak és követelmények

A felhasználó első lépésként betöltheti a podcast során rögzített hang- és videófelvételeket. A különböző médiaforrások egy közös idővonalon jelennek meg, ahol lehetőség van azok időbeli összehangolására.

A felhasználó a felvételeket szerkesztheti, vághatja, módosíthatja az időzítésüket, valamint kiválaszthatja, hogy egy adott időszakban mely hang- és videósávok legyenek aktívak.

A tervezett automatikus kameraváltás során a rendszer a résztvevők külön mikrofonfelvételeinek hangaktivitását elemezheti. A mikrofonfelvételekhez hozzárendelt kamerák közül a rendszer az aktuális beszélőhöz tartozó kameraképet választaná ki.

A Pan & Zoom funkció lehetőséget biztosítana a kameraképek különböző kivágásainak és nézeteinek kialakítására, például közelítésre, távolításra vagy a kép egy adott részére történő fókuszálásra.

A felhasználó a szerkesztés során előnézetben ellenőrizheti a végeredményt, majd a kész projektet egyetlen videófájlként exportálhatja.

Főbb követelmények:

- Több hang- és videófájl importálásának lehetősége
- Több médiaforrás egyidejű kezelése
- Felvételek szinkronizálása
- Timeline-alapú vágás és szerkesztés
- Hang- és videósávok kezelése
- Automatikus kameraváltás
- Pan & Zoom lehetőség
- Előnézet biztosítása
- Kész videó exportálása
- Projektek mentése és későbbi folytatása
- Manuális módosítás lehetősége az automatikus kameraváltások mellett

---

# Kezdeti technikai javaslat

A projekt megvalósításához egy asztali alkalmazás fejlesztése a cél.

A felhasználói felület kialakításához egy modern, komponensalapú technológia alkalmazása tervezett. Az alkalmazás médiafeldolgozási feladatait egy külön erre alkalmas technológia végezné.

A jelenlegi technológiai elképzelések:

- Electron az asztali alkalmazás kialakításához
- JavaScript vagy TypeScript az alkalmazás logikájához
- FFmpeg a videók és hangfelvételek feldolgozásához
- Waveform-generálás a hangfelvételek vizuális megjelenítéséhez
- Hangaktivitás-elemzés az automatikus kameraváltás támogatásához

Az alkalmazás működésének alapját egy közös idővonal képezné, amelyen a különböző médiaforrások elhelyezhetők és szerkeszthetők.

A kamera- és mikrofonfelvételek összekapcsolása egy közös résztvevőhöz tartozó adatok alapján történne. Az automatikus kameraváltás a mikrofonok hangaktivitásának elemzésével működhetne.

A Pan & Zoom funkció a videó képkivágásának és megjelenítési paramétereinek módosításával valósulhatna meg.

A technológiai döntések véglegesítése előtt szükséges megvizsgálni a különböző megoldások teljesítményét, kompatibilitását, memóriahasználatát és a több médiaforrás egyidejű kezelésének lehetőségeit.

---

# A 2. félév megvalósítási terve

A fejlesztés az alkalmazás alapjainak kialakításával kezdődne, majd fokozatosan kerülne sor a funkciók implementálására.

Tervezett fejlesztési lépések:

1. A felhasznált technológiák kiválasztása és tesztelése
2. Az alkalmazás alapstruktúrájának és felhasználói felületének kialakítása
3. Médiafájlok importálásának megvalósítása
4. Többsávos timeline kialakítása
5. Médiaforrások szinkronizálásának és vágásának megvalósítása
6. Hang- és videóelőnézet kialakítása
7. Automatikus kameraváltás és Pan & Zoom funkciók implementálása
8. Renderelés, exportálás, projektmentés és visszatöltés megvalósítása
9. Tesztelés, hibajavítás és teljesítményoptimalizálás

A fejlesztés során az egyes funkciók fokozatosan kerülnének megvalósításra, így a projekt már korai szakaszában rendelkezne egy működő alapverzióval.

A fejlesztés elsődleges célja egy stabil, alapvető szerkesztési funkciókat biztosító alkalmazás elkészítése, amely később további automatizált funkciókkal bővíthető.

---

# Nyitott kockázatok és következő lépések

A projekt megvalósítása során több technikai kihívás is felmerülhet.

A legfontosabb kockázatok közé tartozik a nagy méretű videófájlok kezelése, a több médiaforrás egyidejű feldolgozása, a megfelelő teljesítmény biztosítása, valamint az előnézet és a végleges renderelés közötti konzisztencia.

Az automatikus kameraváltás esetében további kihívást jelenthet a beszélő személyének megfelelő meghatározása, a több résztvevő egyidejű beszéde, valamint a kameraváltások időzítésének kialakítása.

A Pan & Zoom funkció megvalósítása során figyelembe kell venni a videók felbontását, a képkivágások minőségét és a renderelés során alkalmazott paramétereket.

A következő lépések:

- A projekt funkcionális hatókörének pontosítása
- Az automatikus kameraváltás működésének megtervezése
- A Pan & Zoom funkció részletes meghatározása
- A technológiai lehetőségek tesztelése
- A minimálisan működő verzió (MVP) meghatározása
- A fejlesztési feladatok prioritásának meghatározása
- A megvalósítás megkezdése

