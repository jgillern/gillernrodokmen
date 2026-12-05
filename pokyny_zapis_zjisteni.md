# Jak zapisovat zjištění do repozitáře

Pokyny pro ChatGPT a jiné pomocníky, kteří ukládají výsledky výzkumu do tohoto repozitáře. Týkají se **jen toho, kam, co a jak zapsat**. Jak bádáš a s jakými archivy pracuješ, je na tobě.

**Proč tyto pokyny:** minule zůstala většina zjištění jen ve zprávách ve složce `data/badani` a nedostala se k osobám. K tomu chyběly výřezy, přepisy a rámečky, záznamy nebyly připojené k osobám a vznikly stovky drobných commitů a vedlejší větve. Úklid trval den. Cílem je, aby každé zjištění bylo na správném místě hned.

---

## 1. Git

- Pracuj **jen na aktivní větvi** `claude/nice-dirac-8inizg`. Nezakládej nové větve. Nepřepisuj historii (žádný force push, rebase ani amend už odeslaného commitu).
- Před prací stáhni aktuální stav (`git pull`).
- **Jeden commit za jedno kolo** (jedno zadání nebo téma), ne za každý zápis.
- Zprávu commitu piš česky a věcně: co a kde se zjistilo. Pokud se nemění nic z toho, co jde na web (`data/*.json`, `data/osoby.py`, `data/rod_gillernu.json`, `data/pribeh*`), přidej na konec `[skip netlify]`.
- **Neměň:** `tools/`, `web/`, `CLAUDE.md`, soubory `zadani_*.md`, `revize_*.md` ani tento soubor.
- Necommituj ZIPy ani obrázky větší než asi 5 MB. Do kořene repozitáře neukládej žádné nové soubory.

## 2. Kam co patří

| Co | Kam |
|---|---|
| Zpráva z kola: co se hledalo, přepisy, překlady, výřezy | `data/badani/RRRR-MM-DD-tema/` (oddíl 3) |
| Jeden řádek za každé hledání, i neúspěšné | `data/research_log.md` (oddíl 4) |
| Konkrétní doklad: zápis v matrice, gruntovní knize, závěti, tisku… | `data/zaznamy.json` + `data/prepisy.json` + `data/svazky.json` + výřez a rámeček (oddíl 5) |
| Nový fakt o přímém předkovi | `data/osoby.py`, slovník `P` (oddíl 6) |
| Nový fakt o bočním příbuzném přímé linie | `data/osoby.py`, seznam `SIDE` (oddíl 6) |
| Gillernové mimo přímou linii (větve, sourozenci, vojáci, baroni…) | `data/rod_gillernu.json`, část `profily` (oddíl 6) |
| Stav plánu výzkumu | `data/badani/2026-11-29-plan-celkovy/README.md`; hotové kroky do `historie.md` vedle něj (oddíl 7) |
| Doplňky k soupisům, co je prověřeno | `data/badani/2026-11-29-plan-celkovy/audit_tema1_maximilian.md`, `audit_tema2_nejstarsi_linie.md` (oddíl 7) |
| Krátké shrnutí důležitého kola | `data/STAV.md` (oddíl 7) |

**Hlavní pravidlo:** zjištění nesmí zůstat jen ve zprávě v `data/badani`. Každý nový doklad o osobě musí být jako záznam v `zaznamy.json` a musí ho citovat osoba nebo profil.

## 3. Složka kola (`data/badani`)

- Jedno kolo nebo zadání = jedna nová složka `data/badani/RRRR-MM-DD-tema`. Název piš malými písmeny, bez diakritiky, s pomlčkami, např. `2026-12-02-lotrinsky-okruh`.
- Starší složky nepřepisuj. Nové výsledky patří do nové složky.
- Obsah složky:
  - **`README.md`** – shrnutí kola. Obsahuje:
    - kde se četlo: archiv, kniha, signatura nebo DGS, snímky;
    - **rozsah přečteného**: roky a snímky, a zda se četl každý zápis, nebo se jen hledalo jméno;
    - nálezy s **doslovným přepisem** a **českým překladem**;
    - jak nález pomáhá k cíli;
    - co zbývá a jaké jsou další online cesty.
  - **`pracovni.md`** (nepovinné) – podrobné pracovní poznámky.
  - **`snimky/`** – výřezy. Název souboru: `NN_kniha_snimek_datum_obsah.png`, např. `07_StI1_img012_1641-07-03_Lipina_Matthias_gily.png`.
- Nevytvářej desítky dílčích `.md` souborů. Stačí `README.md`, případně `pracovni.md`.

## 4. Deník (`data/research_log.md`)

- Za každé hledání **přidej jeden řádek na konec souboru**, i když nic nenašlo.
- Číslo = poslední číslo v deníku + 1 (před zápisem ho zkontroluj).
- Staré řádky neměň a nepřečíslovávej. Oprava staršího údaje = nový řádek „OPRAVA k č. N: …“.
- Sloupce: `| # | datum | zdroj | rozsah | hledáno | výsledek | citace |`
  - **zdroj:** kdo hledal, portál, kniha, signatura nebo DGS, snímky;
  - **rozsah:** roky;
  - **hledáno:** otázka nebo osoba;
  - **výsledek:** začni slovem NALEZENO, NEGATIVNÍ, OVĚŘENO nebo OPRAVA. U negativního výsledku vždy uveď, které roky a snímky byly prošlé;
  - **citace:** odkaz na složku kola, např. `[Výsledek](badani/2026-12-02-lotrinsky-okruh/README.md)`.
- Celý řádek musí být na jednom řádku souboru (žádné zalomení uvnitř).

Příklad:
```
| 1080 | 2. 12. 2026 | ChatGPT, FamilySearch: Těšín N 1744–1749 (DGS 1234567 sn. 10–220) | 1744–1749 | křest Josefa | NEGATIVNÍ: každý zápis 1/1744–12/1749 přečten, Giller ani Maximilián × Johanna nejsou. | [Výsledek](badani/2026-12-02-tesin/README.md) |
```

## 5. Doklady: záznam, přepis, svazek, výřez, rámeček

Všechny JSON soubory piš v UTF-8 s českými znaky (ne `\u…`), s odsazením 1 mezera a s konci řádků LF. Formát a pořadí stávajících položek zachovej. Pokud umíš spustit Python, `tools/zapis.py`, `tools/vyrez.py` a `tools/ramecek.py` tohle udělají za tebe; `tools/kontrola.py` pak zkontroluje celek. Nástroje ale neupravuj.

### 5.1 Klíč záznamu
`druh_rok_obec_prijmeni_jmeno[_upresneni]` – malými písmeny, bez diakritiky, s podtržítky.

Druh:
- `n` = křest nebo narození;
- `o` = sňatek;
- `z` = úmrtí nebo pohřeb;
- `j` = jiný doklad (pozemková či sirotčí kniha, závěť, soupis, úřední spis, tisk).

Příklady: `o_1650_sternberk_christoph_gilgs_kolar`, `z_1775_podebrady_guller_sigisbert`.

Než klíč založíš, zkontroluj, že už neexistuje. Pokud existuje, záznam doplň, nezakládej druhý.

### 5.2 `data/zaznamy.json` (seznam)
```json
{
 "klic": "o_1650_sternberk_christoph_gilgs_kolar",
 "druh": "O",
 "datum": "2. 9. 1650",
 "nazev": "Krátký titulek: kdo, co, kde",
 "shrnuti": "Co zápis říká, česky, s citací klíčových slov v originále a s (?) u nejistých slov. Kdo to je a jak to souvisí s rodinou.",
 "strana": "kniha, strana nebo folio, snímek",
 "svazek": "id_svazku_ze_svazky_json",
 "odkaz": "trvalý odkaz na snímek (ark FamilySearch, permalink archivu)",
 "pozn": "nepovinné: kdo našel, kdo ověřil, nejistoty"
}
```
`druh` se píše velkým písmenem: N, O, Z nebo J.

### 5.3 `data/prepisy.json` (slovník podle klíče záznamu)
```json
"o_1650_sternberk_christoph_gilgs_kolar": {
 "orig": "doslovný přepis originálu, nejistá slova s (?)",
 "cs": "český překlad"
}
```

### 5.4 `data/svazky.json` (slovník podle id svazku)
Nejdřív zkontroluj, že svazek už není zapsaný.
```json
"st_i_1_7538": {
 "archiv": "archiv, fond, signatura",
 "portal": "portál, kde je online",
 "svazek": "název a roky knihy",
 "popis": "rozvržení knihy, mezery, čísla snímků",
 "url": "odkaz na knihu"
}
```

### 5.5 Výřez a rámeček
- **`vyrezy/<klic>.jpg`** – výřez zápisu pro web, delší strana nejvýš 1800 px.
- **`zdroje/<klic>.jpg`** – tentýž výřez v plném rozlišení.
- Jméno souboru se musí **přesně shodovat s klíčem záznamu**.
- Výřez dělej velkoryse: celý zápis včetně záhlaví sloupců a okrajových poznámek.
- **Rámeček** v `data/zvyrazneni.json`:
  ```json
  "<klic>": {"boxes": [[x0, y0, x1, y1]], "status": "ok", "note": ""}
  ```
  Souřadnice jsou zlomky 0–1 šířky a výšky výřezu a ohraničují samotný zápis. Když zápis zabírá celý výřez, použij `[[0.01, 0.02, 0.99, 0.98]]`.
- Když výřez pořídit nejde, napiš důvod do `pozn` záznamu.

## 6. Osoby a profily

### 6.1 Přímí předci – `data/osoby.py`, slovník `P`
- Klíčem je Kekulého číslo: 1 = Jan, 2 = otec, 3 = matka, otec osoby k = 2k, matka = 2k + 1.
- Pole:
  - `n` – jméno;
  - `krest` – plné křestní jméno;
  - `y` – roky;
  - `st` – stav;
  - `f` – seznam faktů (krátce, s datem a místem);
  - `note` – poznámka;
  - `r` – seznam klíčů záznamů, které osobu dokládají.
- Hodnoty `st`:
  - `doc` = doloženo zápisem; musí mít aspoň jeden záznam v `r`;
  - `prob` = pravděpodobně; v `note` uveď proč;
  - `lit` = jen z literatury;
  - `fam` = z rodinných dokladů;
  - `unk` = neznámo.
- Nový fakt přidej do `f` a klíč dokladu do `r`. **Nezakládej nového předka s Kekulého číslem bez dokladu, který vazbu prokazuje.** Kandidáta popiš jen v `note` nebo v `README.md` kola.

### 6.2 Boční příbuzní – `data/osoby.py`, seznam `SIDE`
Položka: `dict(k=<Kekulého číslo předka, ke kterému patří>, n="jméno (roky)", t="text", r=[klíče záznamů])`. Pokud položka pro tuto skupinu už existuje, doplň ji.

### 6.3 Rod Gillernů – `data/rod_gillernu.json`, část `profily`
Profil: `jmeno`, `krest`, `roky`, `stav` (`doc`, `prob`, `lit`, `hyp`), `vazba` (vztah k přímé linii), `fakta` (seznam vět s daty a prameny), `zdroje`. Existující profil doplň, nový založ jen pro novou osobu.

### 6.4 Opravy
Doložený údaj měň jen na základě nového dokladu. Opravu udělej na místě a zapiš ji do deníku jako „OPRAVA k č. N“ s důvodem.

## 7. Plán, soupisy, stav

- **Plán** (`data/badani/2026-11-29-plan-celkovy/README.md`) obsahuje **jen otevřené kroky**. Sloupce: `| # | Zadání | Téma | P | V | Archiv | Model | Stav |`.
  - **Hotový krok:** řádek z plánu odstraň a vlož do `historie.md` jako první řádek tabulky pod nadpisem „## Hotové kroky celkového plánu“. Do sloupce Stav napiš `hotovo (č. N): krátký výsledek ([výsledek](../složka/README.md))`.
  - **Nový krok:** přidej řádek s dalším volným číslem v tématu (např. T1-21).
  - **Sloupec Stav je krátký (nejvýš asi 350 znaků):** co je přečteno a jaký je další konkrétní online krok. Průběh kola (co se v kole četlo a našlo) patří do deníku a do složky kola, ne do plánu. Starší text ve Stav nahraď, nepřipisuj za něj další odstavec. Nad tabulku plánu nepřidávej nové volné odstavce; pořadí kroků je dané tabulkou.
  - Řádky drž seřazené podle čísla (T1-…, T2-…, T3-…) a každý řádek musí mít všech 8 sloupců.
  - **Žádný otevřený krok ani téma neuzavírej, neodkládej ani nemaž bez Janova výslovného pokynu.**
- **Soupisy** (`audit_tema1_maximilian.md`, `audit_tema2_nejstarsi_linie.md`): na konec připiš oddíl `### Doplněk D. M. RRRR (č. N)`. Uveď, co se nově prověřilo, s rozsahem, a co z toho plyne.
- **`data/STAV.md`:** neobsahuje zprávy z jednotlivých kol (ty jsou v deníku a ve složkách kol). Po kole s podstatným výsledkem uprav nejvýš 1–2 body v oddílu „Stav k …“ nahoře (nový doklad, změna kandidáta, oprava čtení) a datum v jeho nadpisu. Nové oddíly „## ★ …“ za každé kolo nepřidávej. Zprávy kol 30. 11.–5. 12. jsou přesunuty do `data/badani/2026-11-29-plan-celkovy/stav_kola_2026-11-30_az_2026-12-05.md`.

## 8. Jak psát

- Česky, stručně, srozumitelně pro člověka bez zkušeností s genealogií.
- Stupně jistoty: **doloženo – pravděpodobně – domněnka**. Vlastní závěry označ **[úsudek]**.
- **Rozliš katalogový popis, rejstřík a skutečně přečtený snímek.**
- Nejisté čtení označ **(?) přímo za slovem**. Nic nedomýšlej.
- Když něco nenajdeš, piš „v dosud prošlých pramenech není“ a uveď rozsah. „Nedohledatelné online“ piš jen po důkladném ověření.
- Datum piš `2. 9. 1650`, uvozovky „…“. Originál doslovně, překlad zvlášť.
- **Soukromí:** u žijících osob uváděj jen jméno a rok narození. Žádné e-maily ani kontakty. Text Janova deníku a rodinných dokladů nepatří do dat pro web.

## 9. Kontrola před commitem

- [ ] Složka kola má `README.md` s rozsahem přečteného a přepisy.
- [ ] Každé hledání má řádek v deníku.
- [ ] Každý nový doklad má záznam, přepis, svazek, oba výřezy a rámeček (nebo důvod v `pozn`).
- [ ] Každý nový záznam cituje osoba (`r` v `osoby.py`) nebo profil v `rod_gillernu.json`.
- [ ] Plán, `historie.md` a soupisy jsou aktualizované.
- [ ] JSON soubory jsou platné a klíče v `r` existují. Pokud umíš, spusť `python3 tools/kontrola.py` a oprav chyby v datech.
- [ ] `git status`: v kořeni nejsou nové soubory, nejsou tam ZIPy ani velké obrázky.
- [ ] Jeden commit s českou zprávou, push na `claude/nice-dirac-8inizg`.
