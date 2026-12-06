# Hatzfeld / komorní lesy – dvorní schematismus, pražský kalendář, slezský adresář (5. kolo, krok T1-42)

**Datum:** 2026-12-06
**Metoda:** Chrome (Claude in Chrome), ručně, strana po straně, s pauzami; žádné skripty v prohlížeči, žádné stahování celých knih. Výřezy = snímky obrazovky prohlížeče, složka `Hatzfeld_kalendare_kolo5_snimky` (31 souborů), ZIP `Hatzfeld_kalendare_kolo5_snimky.zip` (6,9 MB – pod limitem 30 MB, není třeba dělit). **Aktualizace po doplňujícím čtení (tentýž den):** doplněny Wien 1752 s. 441–448 a Prag 1753 Consignation s. 17–19 (výřezy H5-21 až H5-31).
**Terminologie:** „katalog" = jen záznam; „scany jsou online" = obrazy lze otevřít; „přečteno" = záznam otevřen na straně, výřez uložen, přepis uveden níže. Co jsem nečetl, píšu „v prošlém rozsahu není" nebo „neověřeno" – nikdy „neexistuje".

## 0. Co se v tomto kole nepovedlo / co jsem neobešel (hlášení Janovi)

| Překážka | Co jsem udělal |
|---|---|
| Google Search (tbm=bks) ukázal reCAPTCHA („google.com/sorry") | **Neobešel.** Dál jen přímé odkazy na Google Books podle ID známého z dřívějších kol. Fulltextové hledání Google Books je tím pro toto kolo vyřazeno. |
| sachsen.digital (SLUB) – Anubis „Making sure you're not a bot", zůstal viset na „Calculating…" | **Neobešel.** SLUB 1747/1748/1752 jsem v tomto kole znovu neotevíral (1747/1748 četl již 1. kolo). SLUB 1744/1746: nezjištěno. |
| Dávka ~26 rychlých kliků byla zamítnuta kontrolou prohlížeče (porušovala pravidlo „jedna strana po druhé, pauza") | Pokračováno po jednotlivých stranách s pauzami 4–8 s. |
| Google Books API (googleapis) – HTTP 429 kvóta | Nepoužito. |

Jan: pokud chcete, aby kolo 6 zkusilo fulltext Google Books / SLUB, bude potřeba, abyste v Chromu ručně prošel Google reCAPTCHA / Anubis kontrolu.

## 1. Souhrnná tabulka

| Zdroj | Rok | Online? | Co přečteno | Hatzfeld | Giller / Rohrscheidt / Nerlich | Lesní správa komorních panství |
|---|---|---|---|---|---|---|
| Wien „Hof- und Staats-Schematismus" (ÖNB ALEX) | 1750 | scany ano | rejstřík (scany 3–7), s. 89 (scan 171) | v přečtených stranách není | nenalezeno | ne (jen vídeňské Directorium + „Böhmische Hof-Agenten") |
| totéž (ÖNB ALEX) | 1752 | scany ano | rejstřík (scany 3–6), titul | – | – | – |
| Wien „Staats-Calender / Hof-Schematismus" 1752 (Google Books `sY9kAAAAcAAJ`) | 1752 | ano | s. 432–448 (celá česká část: Repräsentation und Cammer, Confessus delegatus, Fiscal-Amt, Landes-Officiere, Appellations-Tribunal; s. 448 končí začátkem Moravy), s. 178–179 | **ano**, s. 433 a s. 436 | Giller: jen *Johann Baptist Giller*, Wien (s. 179) – jiná osoba | v přečtených stranách žádný lesní úřad ani Poděbrady |
| Wien-kalendáře 1749, 1751, 1753 | – | **nenalezeny** | – | – | – | – |
| Prager Titular-/Logiaments-Calender (Google Books `4YuyC4kyiI4C`) = „Consignation … pro Anno 1753" | 1753 | ano | Consignation s. 1 (titul), s. 14–15, **s. 17–19 (Repräsentation, výřezy H5-29 až H5-31)**, s. 20–24 čteno dříve bez výřezu | **ano**, s. 17 (Repräsentations- und Cammer-Rath, Præses komisí) a s. 19 (Præses Confessus delegatus), bydliště Kleinseite, Kolloredo-Haus | žádný Giller | žádné lesní úřady, Poděbrady, Giller na s. 14–24 |
| Prager Calender 1749 a 1752 | – | **volné scany nenalezeny** (viz paměť: 1749 bez držitele ZDB, 1752 fyzicky HAAB Weimar) | – | – | – | – |
| Schlesische Instantien-Notitz (Polona `1ef5fde9-…`) | 1745 | ano, 328 scanů | Trachenberg s. 243–244; Giller s. 34; Nerlich s. 169; Rohrscheidt s. 190; rejstřík G/N/R | – (kníž. Hatzfeld = vláda Trachenbergu) | Giller ano (s. 34); Nerlich ano (s. 169); Rohrscheidt ano (s. 190) | Trachenberg: viz 4.1 |
| Instantien-Notitz 1744, 1746 | – | **nenalezeny online** (archive.org: název „Instantien" → jen ročník 1780 [BSB 10019832, bub_gb_6W8AAAAAcAAJ]; HathiTrust katalog: 0 výsledků) | – | – | – | – |
| Instantien-Notitz 1747, 1748 | – | SLUB (už čteno 1. kolo) | v tomto kole znovu neotevřeno | – | – | – |

## 2. Úkol 1 – dvorní schematismus (Wien) 1749–1753

### 2.1 Které ročníky jsou online
- **1750**: ÖNB ALEX, `https://alex.onb.ac.at/cgi-content/alex?aid=shb&datum=1750&page=N&size=45` (tisk. s. P = scan P+82; rejstřík scany 3–7).
- **1752**: ÖNB ALEX, `…datum=1752&page=N…` (rejstřík scany 3–6; scan 450 = s. 300, 500 = s. 350, konec cca scan 507). Dále kopie Google Books `sY9kAAAAcAAJ` (`https://books.google.cz/books?id=sY9kAAAAcAAJ&pg=PA432&hl=cs`).
- **1749, 1751**: ALEX tyto ročníky nemá (tabulka `static_tables/shb.htm`). BSB v prošlém rozsahu jen 1722/1723. **1753**: vídeňský kalendář v tomto kole nenalezen (v kole 1 jen Silesian 1753 BSB `bsb10015100`). 1754 má Google ID `bZsAAAAAcAAJ` – neotevřeno.

### 2.2 1750 – výsledek
Rejstřík („Register") a scan 171 = tisk. s. 89 (ALEX): vídeňské Directorium, na konci „Böhmische Hof-Agenten". Žádná sekce „Repraesentation und Cammer in Böhmen" v tomto ročníku nenalezena (rejstřík bez ní). Výřez: `H5-01_HofSchematismus1750_s89_Directorium_Boehmische_Hof-Agenten.jpg`.
Výřez s. 89 je malý (celé okno ALEX), jména na něm jsem nepřepisoval; při čtení jsem Hatzfelda ani Gillera na s. 89 nezaznamenal.

### 2.3 1752 – „Repraesentation und Cammer im Königreich Böheim"
Pozn.: v tomto exempláři je horní záhlaví „Staats-Calender" / „oder Hof-Schematismus"; tisk. strany podle Google Books.

**s. 432** (`H5-03_…s432…`):
> „Bey der Hochlöbl. Kayserl. Kön. Repræsentation und Cammer im Königreich Böheim seynd folgende. Titl. Herr, Herr Wentzl Casimir Netolitzky, Freyherr von Eysenberg, Herr der Herrschaft Kost, Ihro Kayserl. Königl. Majestät würckl. geheimer Rath, Obrister Hoff-Lehn-Richter, und der Hochlobl. Kayserl. Königl. Repræsentation und Cammer im Königreich Böheim, dann deren Invaliden-Hauses, Versatz-Amts, Spinn-Haus, und Fundations … Commissionen Præses."
CZ: U c. k. Reprezentace a Komory v Království českém jsou tito: Václav Kazimír Netolický, svobodný pán z Eisenbergu, pán panství Kost, tajný rada, nejvyšší dvorský lenní soudce, a předseda Reprezentace a Komory, jakož i komisí pro invalidovnu, zastavárnu, přádelnu a fundace.

**s. 433** – Hatzfeld (verbatim z čtení Google Books, výřez s. 433 nemám samostatně; s. 436 viz níže):
> „Der Tit. Herr, Herr Carl Fridrich, des Heil. Röm. Reichs Graf von Hatzfeld und Gleichen, Edler Herr zu Wildenburg, Herr zu Planckenheim, Cranichfeld, Wandesleben, Crottorfs, Schupf, Waldmannshofen, Dlaskowitz, Podseditz, und Skalken, Ihro Kayserl. Königl. Majest. geheimer Rath, würckl. Cammerer, dann Repræsentations- und Cammer-Rath im Königreich Böh. wie auch des in Causis Summi Principis, & Commissorum Confessûs delegati, und Judicii delegati, nicht minder deren Policey-, Victual- und œconomischer Directions deren Prager- und anderen privilegirten Königl. Städten Commissionen Præses."
CZ: Karel Bedřich, svaté říše říšský hrabě z Hatzfeldu a Gleichenu, … tajný rada, komoří, rada Reprezentace a Komory v Čechách, předseda delegovaného konsesu in causis summi principis, delegovaného soudu a policejní, potravní a hospodářské direkce pražských a ostatních privilegovaných královských měst.
→ Hatzfeld je v r. 1752 formálně **rada Reprezentace a Komory** (a předseda několika komisí). Žádná zmínka o lesích/myslivosti.

**s. 434** (`H5-04_…s434…`, čteno): mezi radami Reprezentace a Komory: Franz Joseph Joachim Anton Pantaleon Graf von Sinzendorf a Thanhausen („Reprezentations- und Cammer-Rath … Assessor"), Johann Nepomuk Freyherr von Mitrowsky und Nemischl („Reprezentations- und Cammer-Rath, wie auch Obrist-Münz-Meister-Amts-Administrator im Königreich Böheim"), Franz Joseph Liebsteinsky Graf von Kollowrat (Cammerer, Reprezentations- und Cammer-Rath).
**s. 436** (`H5-05_…s436…`):
> „Kayserl. Königl. Confessus Delegatus in Causis summi Principis, & Commissorum in dem Königreich Böheim. PRÆSES: Der Tit. Herr Carl Friedrich des Heil. Röm. Reichs Graf von Hatzfeld, und Gleichen, Edler Herr zu Wildenburg, Herr zu Flanckenheim, Cranichfeld, Wandesleben, Crottorfs, Schupf, Waldmannshofen, Dlaskowitz, Podse-ditz, und Skalken, Ihro Kayserl. Königl. Majest. geheimer Rath, würckl. Cammerer, dann Repræsentations- und Cammer-Rath im Königreich Böheim, wie auch des in Causis summi Principis & Commissorum Confessus Delegati, und Judicii Delegati, nicht minder deren Policey-, Victual- und Oeconomischer Directions deren Prager und anderen privilegirten Königl. Städten-Commissionen, Præses."
(Zlom řádku na výřezu: „Podse-" / „ditz"; v textu s. 433 „Podseditz".) Na s. 436 začíná výčet Assessores (Sinzendorf …).

**s. 437** (`H5-06_…s437…`): Assessores Consessu delegati, mj. „Titl. Herr Johann Joseph von Schumann, … Appellations-Rath", „Franz Ernst Graf von Wallis, … Appellations-Rath", „Ernst Malowetz von Chegnow und Winterberg, Herr auf Skalitz, Bohumielitz und Kunkowitz, … Repräsentations- und Cammer-Rath und Königl. Landes-Unter-Cammerer" (pokračuje s. 438).

**s. 439** (`H5-07_…s439…`): „Titl. Herr Carl Arnold von Dobroslaw, J. U. D., … Königl. Cammer-Procurator im Königreich Böheim"; Adjuncti: Ernst Norbert Schutzbreth von Schutzwerth, Franz Joseph Hoffmann, Thaddäus Oppelt von Werthenfeld, Joseph Azzoni; dále záhlaví „Bey einem Hochlöbl. Kays. Königl. Conses derer (Tit.) Königl. Herren Obristen Landes-Officirern im Königreich Böheim sitzen der Zeit folgende": Philipp Krakowsky Graf von Kollowrath (Horelitz, Schizelitz, Swietla), … Land-Rechts-Beysitzer, und Königl. Haupt-Rectifica[tions-…] (věta pokračuje na s. 440; zbytek na výřezu s. 440 jen částečně).

**s. 440** (`H5-08_…s440…`, čteno): „… Obrister Land-Hofmeister im Königreich Böheim, dann der allergnädigst angestellten Universitäts-Restaurations-Commission Præses"; „Der Tit. Herr, Herr Franz Leopold de Lonqueval, des Heil. R. Reichs Graf von Buquoi, Freyherr von Veaux, Herr deren Herrschaften Gratzen, Rosenberg, Liebegitz …, Obrister Land-Marschall und Land-Cammerer im Königreich Böheim, … wie auch Commendant zweyer Compagnien von der Ordonanz in Flandern, und **Erb-Land-Obrist-Jägermeister in der Provinz Arthois**" (= Artois ve Flandrech, **ne** české lesy); „Der Tit. Herr, Herr Carl Gotthard Schafgotsch genannt, des Heil. Röm. Reichs Graf und Semper-frey, von und auf …" (pokračuje na s. 441, viz dále).

**s. 441** (`H5-09_…s441…`): „… Netolitzky … Obrister Hof-Lehn-Richter … Præses", „Der Tit. Hochwürdigste Herr, Herr Wenzel Joachim Czeyka Graf von Olbramowitz, S. Joannis Hierosolym. Ordens-Ritter … Grand-Prior …, Herr auf Strakonitz … Generalfeldwachtmeister", „Joseph Wilhelm Graf von Nostitz und Rheineck" (pokračuje s. 442).

**s. 441 – dokončení Schaffgotsche** (`H5-21_…`):
> „… auf Künast, Freyherr zu Trachenberg, Greiffenstein und Giersdorf, Herr auf Bober-Röhrsdorf, Ihro Kays. Königl. Maj. würckl. geheimer Rath, Cammerer, und Obrister Land-Richter in Königreich Böheim, wie auch der Landes-Ordnungs-Compilations-Commission Assessor, dann Præses deren allergnädigst angestellten Censurirungs-, alten Cameral-Schulden-Untersuchungs, Taxarum Stollæ und Apothecken Tax-Commissionen."
CZ: Carl Gotthard Schaffgotsch, hrabě, svobodný pán na Trachenbergu, Greiffensteinu a Giersdorfu, pán na Bober-Röhrsdorfu, tajný rada, komoří a **nejvyšší zemský soudce** Království českého, přísedící komise pro kompilaci zemského zřízení, předseda komisí cenzurní, pro vyšetřování starých komorních dluhů, pro taxy a pro lékárnické taxy. (Titul „Freyherr zu Trachenberg" je tu pouze titulem rodu Schaffgotsch; nic neříká o správě panství Trachenberg, to patřilo r. 1745 Hatzfeldům.) Lesní funkce žádná.

**s. 442** (`H5-22_…`): Joseph Wilhelm Graf von Nostitz und Rheineck, „Herr deren Herrschaften Rockitnitz, Neuland, Wiesau und Thann [?], … Præsident über denen Appellationen auf dem Königl. Prager Schloß"; Procop Krakowsky Graf von Kollowrath (Hradischt, Deschenitz, Janowitz, Sechs-König-Wald(?), Hwozder-Gerichtern, Lehn-Guth Řitka(?)), Beisitzer Landes-Officiere; Franz Adam Graf von Sternberg (Serowitz, Potschatek); Joseph Joachim Wanzura von Rzehnitz, „Obrister Land-Schreiber im Königreich Böheim". **Žádná lesní funkce** (zmínka „Sechs-König-Wald, Hwozder-Gerichtern" je jen v titulu panství Kolowrata).
**s. 443** (`H5-23_…`): Ernst Wilhelm Malowetz von Chynow und Winterberg (Repräsentations- und Cammer-Rath, Landes-Unter-Cammerer), Johann Christoph Boreck Dohalsky von Dohalitz (Repräsentations- und Cammer-Rath, Burggraf Königgrätzer Kreis); „Bey dem Hochlöbl. Königl. Appellations-Tribunal sitzen": Joseph Wilhelm Nostitz (Präsident).
**s. 444–447** (`H5-24_…` až `H5-27_…`): Appellations-Räte (Franz Carl Wratislaw Graf von Mitrowitz = Vice-Präsident, Colonna, Mönnich, Wrtby, Morzin, Sporck, Schumann, Krakowsky, Czenka, Lichnowsky, Nostitz, Wallis, Kufstein, Johann Carl Joseph Zitschy(?) von Znorza, Adalbert Procop von Höpfling und Bergendorf, Liebhold Maximilian Pada von Creutzenstein, Joseph Logdmann von Auen, Johann Franz von Desgen, Johann Wenzel Bechinie von Lazan, Johann Wenzel von Waßmuth, Franz Xaver von Turba, Emmanuel Johann Ubelj von Siegburg, Anton Edler von Ehelin, Georg Gustav von Skronsky und Budkow, Joseph Curto von Mosrenbach(?); „Auf der Gelehrten Banck": Johann Franz Pötsch(?), Carl Arnold von Dobroslaw, Johann Hart, Wenzel Augustin Klausal(?), Franz Kunz, Ignaz Cajetan Veith, Johann Bernhard Zenscker(?), Franz Joseph Heincke). Jména čtena z výřezů; kde je (?) není jisté. **Žádné lesní nebo myslivecké úřady, žádný Giller, žádné Poděbrady.**
**s. 448** (`H5-28_…`): konec české části, následuje „In dem Marggraftum Mähren …" – tj. **česká část s. 432–448 je přečtena celá**, bez lesního úřadu komorních panství (pozn.: u Reprezentace a Komory jsou uvedeni jen rady a komise, ne správci panství).

**Nepřečteno:** vídeňské Directorium 1752 (rejstřík „Directorium in publicis et cameralibus" – neotevřeno).

### 2.4 Giller ve Vídni 1752 (s. 179, `H5-10_…s179…`)
> „Hr. Johann Baptist Giller, log. auf dem alten Fleischmarckt, in dem Zwölfferischen Haus." (Landschafts-Canzley / Canzlisten, Wien.)
CZ: p. Johann Baptist Giller, bytem na Starém masném trhu v Zwölfferově domě. **Žádný doložený vztah k Maximiliánovi** (jen shoda příjmení).

### 2.5 Výsledek úkolu 1
- Vídeňský dvorní schematismus **1750 a 1752 je online** (ALEX; 1752 navíc Google Books), **1749, 1751, 1753 ne** (v prošlém rozsahu).
- 1752 obsahuje sekci o české Reprezentaci a Komoře. V přečtených stranách (432–441) je **Hatzfeld (Carl Friedrich) rada Reprezentace a Komory** a předseda delegovaného konsesu; **žádný lesní/myslivecký úřad českých komorních panství ani Poděbrady** jsem tam nečetl. Poznámka: tisk uvádí jen rady/komise, ne správu panství.

## 3. Úkol 2 – Prager Titular-/Logiaments-Calender / Consignation 1749–1752

- Google Books `4YuyC4kyiI4C` (v paměti „1753") = „Neuer Prager Tytular- und Logiaments Calender, zu Ehren des H. Wenceslai" s přiloženou **„CONSIGNATION derer im Königreich Böheimb, so wohl Geist- als Weltlichen Dicasterien, Gerichts-Instantien, und Lands-Aembtern, pro Anno 1753"** (Google scan 103 = s. 1; výřez `H5-11_…`). Stav: podzim 1752.
- **s. 14–15** (`H5-12_…`): „Geheimes Directorial Tax-Amt", „Alte Hof-Cammer-Registratur, oder Archiv", „Kayserl. Königl. Geheime Directorial-Buchhalterey" – vídeňští úředníci s bydlištěm („Log."). Giller/Hatzfeld zde nevidím (čteno).
- **s. 17–19 (doplněno, výřezy H5-29 až H5-31)**: „Bey der Hochlöbl. Kayserl. Königl. Repræsentation und Cammer im Königr. Böh. sitzen der Zeit (c.p. Tit.) Ihro Excell. und Gnad. wie folget."
  **Hatzfeld, s. 17 (levý sloupec):**
  > „Der Tit Herr Herr, Carl-Fridrich des Heil. Röm. Reichs Graf von Hatzfeld und Gleichen, Edler Herr zu Wildenburg, Herr zu Plancken-heim, Cranichfeld, Wandesleben, Crottorffs, Schupf, Waldmanns-hoffen, Dlaskowitz, Podsedits, und Skalken, Ihro Kayß. Königl. Maj. Geheim-Rath, würckl. Cammerer, dann Repræsentations- und Cammer-Rath im Königr. Böh. wie auch des Confessus Delegati in Causis Summi Principis, & Commissiorum(?), Commercialis, dann wegen Bergoldungs- und Gold- und Silber Tragen, nicht minder deren Juden, Policey, Sicherheits- [und] Rauchfangkehrers allergnädigst angestellten Commissionen Præses, und bey der Versatz-Commission Assessor. Log. auf der Kleinseit im Graf Kollo-redischen Haus."
  CZ: … rada Reprezentace a Komory v Čechách, předseda delegovaného konsesu a komisí obchodní, pro pozlacování a zlatá/stříbrná přízdoba, pro židy, policii, bezpečnost a kominíky; přísedící u zastavárenské komise. **Bydlí na Malé Straně v Kolloredově domě** (údaj o bydlišti – nové oproti vídeňskému tisku 1752).
  Na s. 17 dále (čteno): Wenzl Casimir Netolitzky (Präses, bydlí „auf der Klein-Seithen in seinem Hauß"), Franz Xaver Graf von Wieschnick(?) (Wischelitz, Bukowan), Franz Joseph Joachim Anton Pantaleon Graf von Sinzendorf, Franz Joseph Graf Pachta Freyherr von Rayhofen (Groß-Bezno, Groß-Horta, Drahobusch, Gabel, Wolte), Johann Nepomuk Freyherr von Mitrowsky (Obrist-Münzmeister-Amts-Administrator).
  **s. 18:** Franz Joseph Liebsteinsky Graf von Kollowrat, Ernst Malowetz von Chegnow (Landes-Unter-Cammerer), Carl Egon Landgraf zu Fürstenberg, Johann Christoph Borek Dohalsky von Dohalitz, Vincenz Ignaz Wratislaw Graf von Mitrowitz (Obrister Erb-Küchel-Meister), Franz Ignaz von Terror(?), Johann Georg Hilkebrandt von Brandau.
  **s. 19:** Otto Ludwig von Toscani(?), Anton Ferdinand von Eur…(?) (Ober-Kriegs-Commissarius), dále „Bey dem allergnädigst aufgestellten Confessu delegato in causis Summi Principis, & Commissorum": „Der Tit. Herr Herr Carl Friedrich des Heil. Röm. Reichs Graf von Hatzfeld und Gleichen, Præses. Wie oben." (výřez H5-31), Assessoren Sinzendorf, Mitrowsky, Wratislaw Mitrowitz, Schumann, Wallis, Malowetz, Dohalsky, Terror, Wieschnick, Franz Anton von Nell (Nellenberg), Franz Kunz, Franz Joseph Heincke, Anton Schabsky; „Königliches Fiscal-Amt": Carl Arnold von Dobroslaw (Procurator, bydlí „auf der Kleinseithner Ring"), Adjuncti Ernst Norbert Schutzbreth von Schutzwerth, Franz Joseph Hoffmann.
  **Žádný lesní/myslivecký úřad, žádné Poděbrady, žádný Giller na s. 17–19.** Stejný okruh osob jako ve vídeňském tisku 1752.
- s. 20 (Expedition), 22 (Cameral-Buchhalterey), 23 (Zahl-Amt/Münzmeister): čteno, **žádné lesní úřady, žádné Poděbrady, žádný Giller**.
- **Register úřadů 1753 nečten** (konec Consignation jsem v tomto kole nenašel; u Consignation 1753 není mimo s. 14–24 nic čteno).
- **1749 a 1752**: volné scany nenalezeny (1749 žádný držitel v ZDB, 1752 jen fyzicky HAAB Weimar).

**Výsledek úkolu 2:** online jsou 1750, 1751 (kola 1–4) a 1753 (toto kolo); 1749 a 1752 ne. V přečtených částech není správa lesů komorních panství ani Gill(er)ové.

## 4. Úkol 3 – Schlesische Instantien-Notitz 1744–1748

### 4.1 1745 (Polona `1ef5fde9-3b37-4e94-ad35-6291a5d345ee`; tisk. s. = ?page − 3; scan = ?page + 1)
**Trachenberg, s. 243** (`?page=246`, `H5-13_…`):
> „Fürstenthum Trachenberg. Trachenbergischen Fürstenthums Fürstlich Hatzfeldische Regierung. Der Hochgebohrne Fürst und Herr, Herr Frantz Adrian, zu Trachenberg, und des H. R. Reichs Graf von Hatzfeld und Gleichen, Edler Herr zu Wildenberg, Herr zu Crottorff, Schönstein, Blanckenhayn, Kranichfeld, Schüpf, Lautenbach, Waldmannshofen, Haltenberg-Stetten, Dlaskowitz, Podsedlitz, und Sckalcken, [ac.] Herr Johann Carl Neumann, Hochfürstl. und Hoch-Reichs-Gräfl. Hatzfeld- und Gleichischer Rath, und Cantzeley-Director. Herr Johann Frantz Beck, Regierungs-Beysitzer, und Hochfürstlicher Rentmeister. Anton Joseph Stablowsky, Protocollist und Cancellist. Johann Pappe, Landes-Cämmerer, und Pfänderer. Alle Mittwochen und Sambstäge wird in der Stadt Trachenberg … Amts-Tag gehalten. Stadt Trachenberg. Stadt-Magistrat. Herr Joseph Anton Thaler, Consul. Johann Hauff, Rathmann und Wald-Inspector. Christian Kalibabka, Rathm. Bau- u. Mühlen-Verw. Frantz Martin Haubner, Notarius. Joseph Lauffer, Rathmann und Brau-Inspector. Gottfried Wierschich, Supernumerarius. Accise-Amt. Herr Samuel Gröning, Einnehmer. Daniel Gottlieb Leuschner, Controlleur."
CZ: Knížectví Trachenberg – knížecí hatzfeldská vláda: Franz Adrian kníže (hrabě) Hatzfeld; Johann Carl Neumann, rada a kancléř; Johann Franz Beck, přísedící vlády a knížecí **rentmistr**; Anton Joseph Stablowsky, protokolista a kancelista; Johann Pappe, zemský komoří a vymáhač. Městská rada: Joseph Anton Thaler (konšel), **Johann Hauff, radní a „Wald-Inspector"** (lesní inspektor), Christian Kalibabka (radní, stavby a mlýny), Franz Martin Haubner (notář), Joseph Lauffer (radní, pivovarský inspektor), Gottfried Wierschich (supernumerář); akcízní úřad: Samuel Gröning (výběrčí), Daniel Gottlieb Leuschner (kontrolor).
→ V r. 1745 je jediný **lesní** titul v Trachenbergu *Johann Hauff, Rathmann und Wald-Inspector*. **Žádný Forstmeister, Jäger ani Giller/Rohrscheidt/Nerlich** nenalezen.
**s. 244** (`?page=247`, `H5-14_…`): čteno – pokračování (úřady a zdroje města); žádný Giller/Nerlich/Rohrscheidt.

**Giller, s. 34** (`?page=37`, `H5-15_…`): „Herr Carl Heinrich von Giller, auf Hammer, Königl. Justitz-Rath und Commiss. perpet." (kraje Wohlau a Steinau); rejstřík: „v. Giller 34". Je to **jediný** Giller v rejstříku G (`H5-18_…`). → Příbuzný z linie Hammer (Wohlau/Steinau), ne Trachenberg.
**Nerlich, s. 169** (`?page=172`, `H5-16_…`): Polnisch Wartenberg, Stadt-Magistrat: „Herr Johann Stephan Stolpe, Consul; Zacharias Richter, Senior; Johann Carl Nerlich, Franz Anton Kahl, Johann Georgi (Rathmänner); Anton Joseph Breitenwald, Rathm. u. Stadt-Schreib." – rejstřík „Nerlich 169" (`H5-19_…`).
**Rohrscheidt, s. 190** (`?page=193`, `H5-17_…`): Fürstenthum Neisse, biskupská vláda: „Herr Peter von Rohrscheidt, zu Jäglitz(?), Hochfürstl. Bischöffl. Regierungs-Rath." Rejstřík: „v. Rohrscheidt 190" (`H5-20_…`). → Rohrscheidt v r. 1745 u biskupské vlády v Neisse, ne v Trachenbergu.

### 4.2 1744, 1746, 1747, 1748
- **1744, 1746**: žádný online exemplář nenalezen (archive.org title search → jen 1780; HathiTrust katalog → 0 výsledků; BU Wrocław má podle dřívějších kol 1748 tištěný a MF 20246 = 1744–45 – **jen katalog**). 
- **1747, 1748**: SLUB (ID 143022, 143359), čteno v 1. kole (viz `Hatzfeld_kalendare.md`), v tomto kole znovu neotevřeno (Anubis).
- 1749–1751: viz dřívější kola (SBC, FBC, DBC, Polona, Europeana, HathiTrust, KVK) – v tomto kole neopakováno.

## 5. Závěrečné odpovědi

1. **Je dvorní schematismus / pražský kalendář 1749–1753 online?** Wien-Schematismus: **1750 a 1752 ano** (ALEX, 1752 i Google Books), 1749/1751/1753 v prošlém rozsahu ne. Pražský kalendář s Consignation: **1753 ano** (Google Books `4YuyC4kyiI4C`), 1749 a 1752 volné scany nenalezeny; 1750/1751 jsou z dřívějších kol.
2. **Kdo spravuje lesy komorních panství a jsou tam Hatzfeld či Giller?** V přečtených stranách (Wien 1752 s. 432–448 = celá česká část, Prag 1753 s. 14–24) **není žádný lesní úřad českých komorních panství ani Poděbrady ani Giller**. Hatzfeld (Carl Friedrich) tam je jako **rada Reprezentace a Komory** a předseda delegovaného konsesu a policejních/hospodářských komisí (s. 433, 436). Jediný „Jägermeister" je Buquoi (Artois, s. 440). Giller ve Vídni 1752 = Johann Baptist Giller, kancelista Landschafts-Canzley (s. 179). **Tisk neříká nic o osobě, která by Maximiliána zaměstnala.**
3. **Je slezský adresář 1744–1748 online?** 1745 ano (Polona, 328 scanů), 1747 a 1748 ano (SLUB, kolo 1), 1744 a 1746 ne (v prošlém rozsahu).
4. **Kdo sloužil v Trachenbergu (lesy/panství) a je tam Giller?** 1745: vláda (Neumann, Beck, Stablowsky, Pappe), město (Thaler, **Hauff „Wald-Inspector"**, Kalibabka, Haubner, Lauffer, Wierschich), akcíz (Gröning, Leuschner). **Žádný Giller.** Giller 1745 = Carl Heinrich v. Giller auf Hammer (s. 34), Nerlich = Johann Carl Nerlich, Pohlnisch Wartenberg (s. 169), Rohrscheidt = Peter v. Rohrscheidt, Neisse (s. 190).
5. **Co existuje jen v katalogu?** Instantien-Notitz 1744–45 (BU Wrocław MF 20246), 1748 tištěný (BU Wrocław GSL P 26045 II), 1749 a 1752 Prager Calender (HAAB Weimar fyzicky), Jena 1751; AP Wrocław 82/145 (Trachenberg, katalog). Nic z toho jsem v tomto kole nečetl.

## 6. Co zbývá
- (Hotovo po doplnění: Prag 1753 s. 17–19 s Hatzfeldem; Wien 1752 s. 441–448 včetně funkce Carla Gotthard Schaffgotsche = Oberster Landrichter.)
- Register úřadů Consignation 1753 (konec Consignation) a Vídeň 1752 Directorium (rejstřík) – dosud nečteno.
- Vídeň 1749/1751/1753 – jen přes Google fulltext (reCAPTCHA – potřebuje Jana) nebo jiné knihovny.
- 1744/1746 Instantien-Notitz (BU Wrocław digitální knihovna, FBC) a SLUB 1747/1748 při průchodu Anubis (Jan se nabídl projít kontroly v Chromu).

## 7. Seznam výřezů (`Hatzfeld_kalendare_kolo5_snimky`)
H5-01 HofSchematismus1750 s89 (ALEX scan 171) · H5-02 HofSchematismus1752 Register (ALEX scan 3) · H5-03 StaatsCalender1752 s432 · H5-04 s434 · H5-05 s436 (Hatzfeld) · H5-06 s437 · H5-07 s439 · H5-08 s440 · H5-09 s441 · H5-10 s179 (Giller Wien) · H5-11 PragerCalender1753 Consignation titul · H5-12 s14–15 · H5-13 InstantienNotitz1745 s243 Trachenberg · H5-14 s244 · H5-15 s34 Giller · H5-16 s169 Nerlich · H5-17 s190 Rohrscheidt · H5-18/19/20 rejstřík G/N/R · H5-21 StaatsCalender1752 s441 Schaffgotsch · H5-22 s442 · H5-23 s443 · H5-24 s444 · H5-25 s445 · H5-26 s446 · H5-27 s447 · H5-28 s448 (konec české části) · H5-29 PragerCalender1753 Consignation s17 Hatzfeld · H5-30 s18–19 · H5-31 s19 Confessus delegatus Præses Hatzfeld.
Pozn.: výřezy jsou snímky celého okna prohlížeče (ne ořezané), transkripce výše pochází z těchto snímků a z čtení na obrazovce; kde je (?) nebo „nepřečteno", nebylo čitelné.
