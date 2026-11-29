# Úkol: Odkdy se dvorečtí Gillerové psali „von Lilienfeld“? (samostatné zadání)

**Model:** Opus se středním úsilím (německé a latinské matriky 18.–19. století, tisk ve švabachu).

## O co jde
Pomáháš Janovi s rodokmenem rodu **Gillernů**. Výzkum vede jiný asistent v cloudu, který tvé výsledky zpracuje. Pracuješ v Janově prohlížeči:
- **digitální archiv ZA Opava** (digi.archives.cz);
- **ANNO – rakouské digitalizované noviny** (anno.onb.ac.at);
- **Google Books** a **archive.org**.

Pravidla:
- Když web chce CAPTCHA nebo přihlášení, požádej Jana. Nic neobcházej.
- **Nic nekupuj, neobjednávej ani neodesílej a nikoho nekontaktuj.**
- Nic hromadně nestahuj.

## ⚠ ZA Opava – povinný postup proti zablokování (images.archives.cz)
Archiv dnes dvakrát zablokoval pomocníka asi na hodinu („DOČASNĚ BLOKOVÁNO / TEMP BLOCKED“). Poprvé kvůli souběžnému načítání dlaždic. Podruhé proto, že karta zamrzala a pomocník ji asi 15× znovu načetl; každé načtení stáhne desítky dlaždic najednou.
1. **Na ZA Opava pracuj sám.** Jiný pomocník tam teď nesmí.
2. **Mezi snímky pauza 20–30 s.** Počkej, až se změní `Z.imagePath`.
3. **Kartu archivu drž v popředí** (na pozadí Chrome brzdí časovače a karta zamrzá).
4. Dlaždice načítej **postupně, ne paralelně**. Rozměry ber z objektu `Z` (`Z.imageW`, `Z.imageH`, `Z.imagePath`). Nezkoušej naslepo, které dlaždice existují, a nepřidávej do adresy parametry.
5. Čti v nižším rozlišení (asi ¼ originálu). Plné rozlišení jen na řádky, které ověřuješ.
6. **Když karta zamrzne:** počkej 1–2 minuty a teprve pak ji jednou obnov. **Po druhém zamrznutí práci na ZA Opava ukonči** a pokračuj úkolem 4 (noviny).
7. **Kontrola:** dlaždice z posledního sloupce nebo řádku má mít menší rozměr než 256 px. Když vrací přesně 256 × 256 nebo nápis o blokaci, okamžitě přestaň, zavři kartu a nejméně hodinu na archiv nic neposílej.

**Proč:**
- Rod Gillernů (Janova linie) **nepochází** z opavských Gillerů „von Lilienfeld“ (erbovní list 1568). Odhad je asi 4 %: rychtářova rodina přídomek nikdy neužívala a roku 1700 dostala nové šlechtictví s novým erbem.
- Jediná výjimka: **Ignác Leopold Giller** ze Dvorců u Bruntálu je v letech 1822–1826 veden u moravského zemského soudu jako **„Ignác Giller v. Lilienfeld na Doloplazích“**. Šlo o spor o nucený prodej luk v Tršicích.
- Údaje o něm:
  - pokřtěn 12. 7. 1771 ve Dvorcích č. 15, syn měšťana a krejčího **Augustina Gillera** (* 30. 7. 1732 Dvorce, × 1755) a Anny Marie;
  - správce statku Doloplazy u Olomouce;
  - × 8. 2. 1803 Tršice Anna, dcera sedláka Johanna Schanze;
  - děti Ignác Leopold (25. 6. 1803 – † 3. 11. 1805) a Anna Amalia Leopoldina (6. 7. 1805; u otce „von Hof“).
- Jeho děd **Franciscus Giller**, měšťan ve Dvorcích, byl pohřben 20. 5. 1771 bez přídomku („Franciscus Giller Civis“).
- **Otázka: odkdy se tato rodina psala „von Lilienfeld“?**
  - Objeví-li se přídomek až po roce 1805, jde o pozdní osvojení a otázku Lilienfeldů uzavřeme.
  - Objeví-li se už před rokem 1800 (u Augustina nebo Franciscus Gillera), bude se hledat dál.

**Už prošlé (dřívější pomocník, jen přehledem):** Tršice VB XIII 4 (N 1803–1807), VB XIII 11 (O 1803), VB XIII 17 (Z 1796–1807), VB XIII 23 (rejstříky 1784–1808); Dvorce Dv I 2 (N 1771), Dv I 19 (rejstřík N).

## Pravidla výstupu
- Výstup ulož do **nového souboru `Lilienfeld_predomek.md`**. Výřezy dej do **nové složky `Lilienfeld_predomek_snimky`** (ZIP, nejvýš 30 MB). MD posílej zvlášť.
- U každého zápisu uveď:
  - knihu (signaturu), snímek, stranu a odkaz;
  - **doslovný přepis** celého označení Gillera (titul, přídomek, povolání, původ) a český překlad.
- **U každého zápisu výslovně napiš, zda tam „Lilienfeld“ je, nebo není.** Výřez dělej i tehdy, když tam není.
- Nejisté čtení označ (?) u slova. Nic nedomýšlej.

## Úkol 1 – Tršice 1803–1807 znovu, v plném rozlišení (ZA Opava)
Přepiš celé označení Ignáce Leopolda v těchto zápisech:
- oddavky 8. 2. 1803 (VB XIII 11);
- křty 25. 6. 1803 a 6. 7. 1805 (VB XIII 4);
- pohřeb syna 3. 11. 1805 (VB XIII 17).

Stojí tam „v. Lilienfeld“, „Edler von“, „von Hof“, nebo nic?

## Úkol 2 – Ignác Leopold po roce 1807 (ZA Opava)
Matriky Tršice (nebo farnosti, kam Doloplazy patřily) 1808–1840:
- **přes rejstříky** najdi jeho další děti, kmotrovství a **pohřeb** (zemřel po roce 1826) a pohřeb manželky Anny;
- u každého zápisu přepiš jeho označení.

## Úkol 3 – otec Augustin ve Dvorcích (ZA Opava)
- **Sňatek Augustina Gillera 1755** (Dv I 1 nebo navazující kniha) – přepiš označení ženicha a jeho otce.
- **Pohřeb Augustina** (asi 1775–1810; Dv I 2 a navazující knihy, přes rejstřík) – označení, věk.
- Pokud zbude čas: **pohřby Dv I 1, květen 1734 – 1740** (od snímku 858 dál), jen zápisy Gillerů. Minulý pomocník tu skončil kvůli blokaci.

## Úkol 4 – tisk a noviny (lze dělat i během pauzy na ZA Opava)
- **ANNO** (anno.onb.ac.at, fulltext): „Giller von Lilienfeld“, „Giller v. Lilienfeld“, „Lilienfeld Giller“, roky 1780–1840 (Brünner Zeitung, Wiener Zeitung, Amtsblatt).
- **Google Books / archive.org**: tytéž tvary + „Doloplaz“ / „Doloplass“; dále moravsko-slezské šematismy (Mährisch-Schlesischer Schematismus, Schematismus für Mähren und Schlesien) 1800–1835, kde by mohl být uveden správce statku.
- U každého nálezu: titul, rok, strana, odkaz a doslovná citace.

## Shrnutí na konec
- Nejstarší datovaný zápis, kde se Gillerové ze Dvorců píší „von Lilienfeld“ (přesná citace), a nejpozdější, kde ještě přídomek nemají.
- Pohřeb Ignáce Leopolda a Augustina (datum, označení).
- Prošlé knihy a snímky; zda se znovu objevila blokace.
