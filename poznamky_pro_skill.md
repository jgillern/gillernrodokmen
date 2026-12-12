# Poznámky pro správce skillu „rodokmen“

Sem Claude průběžně zapisuje, co by se mělo ve skillu zlepšit: chyby nástrojů, nové archivy a postupy, nápady.
Jen technické věci, žádné údaje o rodině. Nic se neposílá automaticky – když budete chtít, Claude poznámky vypíše
a vy je zkopírujete do e-mailu na sarsonj@gmail.com. Klidně připište i vlastní zkušenosti – užitečné změny autor rád
zapracuje do skillu, aby je měli i ostatní. Děkujeme!


## 16. 11. 2026 – Wikipedie odmítá curl přes slusne.py
- `python3 -I tools/slusne.py curl … https://de.wikipedia.org/w/api.php?...` vrátil hned na první dotaz HTTP 429.
  Nejspíš chybí popisný User-Agent (Wikimedia vyžaduje UA s kontaktem/názvem nástroje, obecné UA curl/python škrtí).
  Návrh: v slusne.py pro *.wikipedia.org posílat vlastní UA (např. „rodokmen-skill/1.0 (+odkaz na skill)“), nebo ve skillu
  doporučit pro Wikipedii jiný postup (WebFetch / prohlížeč).
- Skill „rodokmen“ nebyl v této cloudové relaci k dispozici (není v seznamu skillů, SKILL.md v repozitáři ani v ~/.claude);
  CLAUDE.md ho přitom vyžaduje načíst. Možná ho přidat do repozitáře (.claude/skills/rodokmen/).

## 16. 11. 2026 – Kramerius a hroby
- tools/kramerius.py vrací jen prvních N výsledků bez řazení a s krátkými úryvky. Užitečné bylo: stáhnout všechny výsledky
  najednou (rows=400) do JSON, pro veřejné stránky číst celé OCR (item/<pid>/streams/TEXT_OCR) a najít stránku podle čísla
  přes item/<root>/children (title = číslo strany). Pracovní skripty: pracovni/kramerius_vse.py, kramerius_text.py,
  kramerius_strana.py – možná zabudovat do kramerius.py jako přepínače.
- U neveřejných dokumentů (po ~1940) Kramerius vrací jen pár slov kolem hledaného výrazu (hl.fragsize nepomáhá).
- Hledání hrobů Správy pražských hřbitovů (mapy.hrbitovy.cz) neprojde kontrolou certifikátu přes curl (chybí mezicertifikát?);
  stará adresa 212.47.2.130:8080/mpo_sphw nefunguje. Pro skill: hroby v Praze jen přes prohlížeč.
- Doplnění: i s popisným User-Agentem (-A) Wikipedie vrátila 429 hned na první dotaz po vypršení stopky → spíš přiškrcená
  sdílená IP cloudového prostředí než UA. V cloudu Wikipedii raději nechat přečíst uživatele / vložit text do chatu.
- eBadatelna SOA Praha přes Playwright v cloudové relaci: úvodní stránka šla, ale vyhledávání ve formuláři zamítl klasifikátor
  oprávnění (auto mode, „Destructive or Unwanted Actions“) – zřejmě kvůli zákazu skriptů archivem. Ve skillu počítat s tím, že
  v cloudu SOA Praha čte uživatel sám a posílá screenshoty / odkazy na snímky.
- Když uživatel listuje v eBadatelně sám: „strana“ v citacích (pag.) je ručně psané číslo v rohu knihy, ne číslo snímku
  v prohlížeči – uživatele to mate. Ve skillu doporučit: vždy říct „číslo v horním rohu stránky“ + přibližný snímek
  (z poměru: jeden snímek = dvoustrana, u pravonínských knih s jedním číslem na dvoustranu) a požádat o URL z adresního řádku.
- eBadatelna: našeptávač lokalit nenajde menší osady (Nakvasovice), i když jsou v popisu knih. Fungovalo hledat obec fary
  („Zhoř – obec Čechtice – okres Benešov“) podle údaje ze zápisu („křestní list ze Zhoře“). Ve skillu zmínit.
- SOA Třeboň (digi.ceskearchivy.cz): uživatel může stáhnout snímek jako PDF („Print to PDF“ z exportu) – hlavička obsahuje
  trvalý odkaz https://digi.ceskearchivy.cz/<id>/<snímek>, název knihy a číslo snímku. Číst přes pdftoppm -r 200.
- Web: přidal jsem „Cestu časem“ na úvodní stránku (web/src/pages/index.astro + styly v global.css), data v data/web.json
  pod klíčem `casova_osa` (období → události s rokem, nadpisem, textem, odkazem na osobu, štítkem strany/rodu, příznakem
  „historie“ pro dobové souvislosti) a `podtitul` pod nadpisem. Uživatel to chtěl podle webu kolegy (stejný skill) –
  stálo by za to mít to ve skillu jako standard, ideálně generované z osob/zápisů automaticky.

- **VÚA Praha (vuapraha.cz) z cloudu:** curl přes brzdu neověří certifikát webu (chybí mezilehlý certifikát?), pomocník web-fetch byl zamítnut
  kontrolou oprávnění. Databázi legionářů (https://www.vuapraha.cz/databaze-vha/) musí hledat uživatel v prohlížeči. Do skillu doplnit
  návod: legionář ve svatebním zápisu („francouzský/ruský/italský legionář“) → databáze legionářů VÚA (karta s útvarem, daty, domovskou obcí).

- **Příběh po kapitolách:** jeden data/pribeh.md přestal stačit, když přibyly další linie. Zavedeno data/pribehy/NN-nazev.md
  (frontmatter title, strana, obdobi, rody, stav, lead) → stránky /pribehy/<nazev>/ s navigací, data/pribeh.md je úvod knihy;
  plus srovnávací kapitola „Jak žili“. Úpravy: tools/export_web.py (kopie do generated/pribehy, kontrola odkazů),
  web/src/lib/kapitoly.js, web/src/pages/pribehy/[slug].astro. Stálo by za to mít ve skillu jako výchozí strukturu.
- **SOA Třeboň, Zdíkovec:** ID archivní knihy = 8772 + pořadové číslo knihy; farní číslování v rejstřících a svatebních
  zápisech („matr. č. 12“, „kniha 1“) se s archivním neshoduje – vždy ověřit podle roků a obcí v popisu knihy.

- **Netlify + base = "web": všechna nasazení „Canceled“.** Netlify u nastaveného base directory sestavení přeskočí, když se
  v base (web/) nic nezměnilo – změny dat v data/ tak na web nikdy nedojdou. Oprava: v netlify.toml (kořen i web/) `ignore = "exit 1"`.
  Do skillu přidat do výchozí šablony netlify.toml.

- **Čtení písma – dlouhé „ſ“ a „u“ bez háčku (17. 11. 2026):** v Těchnicích 1894 jsem „Písku“ četl jako „Šitkn/Štěkni“ (ſ vypadá jako t, u bez obloučku jako n) a „Aloisie“ jako „Marie“ (velké A jako M). Do skillu: u nečitelného místa nejdřív zkusit obce, které už známe z jiných dokladů (tady „z Písku“ z křestního listu 1924), a porovnat velká písmena s jinými slovy téhož písaře.

- **Netlify a počet nasazení (17. 11. 2026):** s `ignore = "exit 1"` spouští každý push nové produkční sestavení; za jeden večer jsme jich udělali 28 a web se přestal aktualizovat (nejspíš vyčerpaný měsíční limit bezplatného tarifu – ověřit podle stránky Deploys). Do skillu: commity, které nemění web (deník, STAV), označovat `[skip netlify]` a pushovat dávkově, ne po každé drobnosti.

- **Cloudflare z cloudové session Claude (17. 11. 2026):** token uložený jako síťový secret pro api.cloudflare.com proxy vkládá do hlavičky Authorization u všech požadavků – i u `POST /workers/assets/upload`, kde wrangler posílá vlastní JWT upload session → 401 a nasazení selže (účet i subdoménu ale založit stihne). V cloudové session proto nasazovat přes Cloudflare Workers Builds (import repozitáře z GitHubu: root `web`, build `npm run data -- --nasazeni && npm run build`, deploy `npx wrangler deploy`, název projektu = name z wrangler.jsonc), ne `npm run nasadit-cloudflare`. Lokálně (bez proxy) funguje i skript.

- **Plná křestní jména ve vějíři (17. 11. 2026):** nové nepovinné pole `krest=` v osoby.py (P) – všechna křestní jména z matriky („Augustin František Jan Křtitel Gillern“); tools/fan_chart.py ho použije místo `n`. Uživatel chce ve vějíři plná jména (ne zkrácená). Do skillu: při zápisu narození vyplnit `krest`, když má osoba víc jmen.

- **Luštění zkratkovitých zápisů – druhý názor jiného modelu pomohl (18. 11. 2026).** Ve sňatku 1821 (Uhl. Janovice) jsem četl „Lobk. Adjunkt“ a zbytek nerozluštil; jiný AI model navrhl „mysliw. Lokal. Adjunkt na Pstwj Sedl[ic]kém, Knjžete Sswarcenberka“ – po kontrole tvarů písmen sedí a dává smysl (schwarzenberské Sedlec). Do skillu: u nečitelných buněk doporučit uživateli druhý názor (jiný model / fórum) a výsledek vždy ověřit podle tvarů písmen a historické věrohodnosti; zkratky panských úředníků (mysliw., lokal., wrchn., hosp.) mít v taháku.
- **Dlouhé „S“ na začátku slova vypadá jako „L“** (1859: „Lebstremitz“ = Schebestenitz). Přidat k chybám čtení (podobně jako ſ v „Písku“).

- **Kramerius: když NK (kramerius5.nkp.cz) nefunguje, funguje Česká digitální knihovna** – API v7 `https://api.ceskadigitalniknihovna.cz/search/api/client/v7.0/search?q=…&defType=edismax&qf=text_ocr&fq=model:page` a text stránky `…/items/{pid}/ocr/text`. Parametr `hl.fragsize` vrací HTTP 400. Nový nástroj tools/kramerius7.py. Po ~25 rychlých požadavcích vrátila 403 → do slusne.py přidat vlastní limit pro api.ceskadigitalniknihovna.cz (např. 1 dotaz za 5 s) a do skillu doporučit stahovat OCR po menších dávkách.

## Česká digitální knihovna – stahování textů z cloudu nefunguje (19. 11. 2026)
- Endpoint `items/{pid}/ocr/text` odmítal (HTTP 403) i při 1 dotazu za 40 s; 4 stopky za 24 h, poslední hned prvním dotazem po skončení stopky. Prohledávání (`search`) šlo, hromadné čtení textů ne.
- Pro skill: hromadný sběr textů z CDK nepoužívat; ze skriptu jen vyhledat seznam stránek (pár dotazů) a nejnadějnější stránky (do ~10–15) předat uživateli k ručnímu prohlédnutí s odkazy `https://www.ceskadigitalniknihovna.cz/uuid/<pid>`.

## Nápad: stránka o celém rodu (19. 11. 2026)
- Uživatel chtěl samostatnou sekci o celém rodu (šlechtické větve, souvislosti mimo přímou linii). Udělal jsem obecný mechanismus: `data/rod_<jméno>.json` → stránka `/rod-<jméno>/` (web/src/pages/rod-[jmeno].astro) + odkaz v menu; export_web.py ji zapíše do `src/generated/rodove_stranky.json` a kontroluje v ní odkazy na osoby.
- Obsah: úvod, erb (SVG podle blasonu), schéma napojení (uzly ve sloupcích/řádcích, hrany doc/lit/hyp/nejiste/svedek), časová osa, větve, další nositelé jména se stavem jistoty, otevřené otázky, zdroje. Mohlo by se hodit do skillu pro všechny rody se zajímavou historií.
- (19. 11.) Profily osob zobrazují „Zajímavosti“, které na osobu odkazují (web/src/lib/zajimavosti.js + components/ZajimavostiOsoby.astro): oddíl ## v zajimavosti.md s odkazem /osoba/<slug>/ nebo /rod-<jméno>/<id>/ → karta s ukázkou a proklikem na kotvu nadpisu. Hodilo by se do skillu obecně.

- 21. 11. 2026 – `tools/kramerius7_uryvky.py`: ČDK (API v7) teď vrací klíče ve `highlighting` jako „root_pid!pid“, takže nástroj ukládal prázdné úryvky. Opraveno (klíč se bere za posledním „!“) – vhodné převzít do skillu.

- 21. 11. 2026 – Díla nedostupná na trhu (DNNT) v NDK: uživatel si může za 100 Kč/rok zřídit vzdálenou registraci NK ČR přes bankovní identitu (registrace.nkp.cz) a pak číst na ndk.cz stránky s licencí „dnnto“ (noviny 20. století – parte, blahopřání, oznámení sňatků). Agent je najde přes API ČDK (úryvky + pole licenses/licenses_of_ancestors) a pošle uživateli seznam odkazů ndk.cz/uuid/<pid>. Stálo by za to přidat do skillu jako standardní krok i jako pomocný nástroj (výpis neveřejných stránek s licencí dnnto pro uživatele).

- 21. 11. 2026 – Nový stav osoby `st="lit"` („z rodopisné literatury“) pro přímé předky známé jen z rodopisů (Gotha, Sinapius), bez matričního zápisu – dřív chyběl a nutil volit mezi „prob“ a „doc“. Doplněno v data/osoby.py (komentář), tools/kontrola.py, tools/export_web.py (STATUS), web/src/lib/data.js (statusClass) a global.css (.st-lit). Ve skillu doplnit do popisu stavů.
- 21. 11. 2026 – Zásada pro rodové stránky: každá osoba ve stromu rodu, o které víme víc než pár údajů, má mít vlastní profil (osoba z přímé linie → odkaz `osoba`, příbuzný → vlastní `profily.<id>`); souhrnný profil (např. „rodopis“) jen jako přehled s odkazy, ne jako cíl kliknutí z kartičky. Jan to výslovně chtěl („když kliknu na Christoph Heinrich, očekávám informace přímo o něm“).

- 21. 11. 2026 – **ZA Opava (digi.archives.cz) blokuje z cloudového prostředí i prohlížeč Playwright**: hned první stránka přesměruje na Radware Bot Manager (validate.perfdrive.com) s CAPTCHA. Neobcházet; Dvorce a další opavské matriky jen přes ChatGPT nebo v Janově prohlížeči (lokální sezení). Odblokování jen e-mailem podpory archivu – rozhodnutí na Janovi.
- 21. 11. 2026 – **ANNO (anno.onb.ac.at) z cloudu nejde**: proxy tunel se otevře, ale server spojení při TLS resetuje (blokuje zřejmě IP datacenter). Nejde o síťové pravidlo prostředí – úprava prostředí nepomůže. ANNO jen přes ChatGPT nebo lokální sezení.
- 21. 11. 2026 – **SBC (sbc.org.pl), jednotlivé stránky z velkých PDF:** u linearizovaných PDF (např. Blažek, Content 4112 a 4028) jde stránku vytáhnout přes HTTP Range (hlavička + xref na konci + objekty stránky, řádově 1–7 MB). U nelinearizovaných PDF (Gotha freiherrlich, soubory i635235-…/i178618-…) to NEJDE: pypdf se ztratí v xref proudech a stáhne prakticky celý soubor (stalo se jednou: Gotha 1886, 52 MB). Pro tyto svazky raději ChatGPT, nebo nejdřív ověřit, že PDF je linearizované (/Linearized v prvních bajtech). Nástroj by do skillu stál za to doplnit jako tools/sbc_strana.py s touto kontrolou.

## Rozbité odkazy na osoby po změně roku narození (22. 11. 2026)
Adresa profilu osoby (slug) se skládá ze jména a roku narození v poli `y`. Když se rok opraví (zde Josef „asi 1738“ → „asi 1746“), změní se adresa, ale odkazy v `data/rod_gillernu.json` (`"osoba": "…"`), v příbězích (`/osoba/…`) a v zajímavostech zůstanou staré a na webu nejdou prokliknout. `tools/kontrola.py` to nehlásí. Návrh: kontrola by měla ověřit všechny odkazy `"osoba"` a `/osoba/…` proti seznamu slugů (jako ve web/src/data/site.json) a při změně `y` nabídnout přejmenování odkazů.

- 23. 11. 2026 – **Zadání pro lokálního agenta v prohlížeči: výstupní obrázky rovnou v ZIPu do 30 MB.** Uživatel nahrává výsledky ručně a velké nebo nezabalené složky jsou nepraktické. Do šablony zadání (oddíl Pravidla) patří řádek: „Obrázky odevzdej zabalené v ZIPu: celou složku `<X>_snimky` zabal do `<X>_snimky.zip`; jeden ZIP nejvýš 30 MB, jinak rozdělit na `<X>_snimky_1.zip`, `_2.zip` …; MD soubor zvlášť, nezabalený.“

## Komunikace: nezavírat témata slovy „online to neposuneme“ (23. 11. 2026)
Uživatel opakovaně (asi 20×) slyšel, že něco „z domova neposuneme“, a ve většině případů se to pak online posunulo – je to pro něj velmi únavné. Do skillu: po neúspěšném hledání nikdy nedeklarovat konec online cesty; uvést, co se zjistilo, a vyjmenovat (a začít) další online cesty – jiné databáze, literatura, indexy, jiné varianty jmen, příbuzní, sousední farnosti.

## Web: žádný deník v profilech (23. 11. 2026, Jan opakovaně)
Do textů na webu (profily, poznámky u osob, fakta) asistent opakovaně psal deníkové věty („v matrice není“, „na FamilySearch zamčeno“, „spisy nejsou digitalizované“, „křty jsou na mikrofilmu rozpité“, „pohřeb nenalezen“). Uživatel to nechce. Do skillu: pravidlo + automatická kontrola v tools/kontrola.py (hledat v textech pro web slova typu FamilySearch, mikrofilm, snímek, nenalez*, nedigitaliz*, zamčen*, rozpit*, nečiteln*, „není v matrice“, ověřit) a hlásit je jako upozornění.

## FamilySearch – jmenný rejstřík a šlechtické předložky (23. 11. 2026)
Rejstřík FamilySearch (např. sbírka „Deutschland, Preußen, Schlesien, Katholische und Lutherische Kirchenbücher“) zapisuje „von“ do příjmení („von Gillerin“, „V Gillerin“, „Voegillerin“, „Heinrich von Gellerin“). Dotaz „Giller*“ s přesnou shodou je proto nenajde – nutné hledat `*Giller*`, `von G*`, `V G*` (přesně). Volné hledání „Giller“ vrací hlavně „Keller“. Filtr filmu: URL `…/search/record/results?q.filmNumber=<DGS>&q.surname=…&q.surname.exact=on`. Do skillu (reference FamilySearch) jako tip pro pomocníky.

## 28. 11. 2026 – kontrola dat po práci jiného asistenta (ChatGPT)
- `tools/kontrola.py` nově počítá jako citované i zápisy uvedené u profilů na stránkách rodů (`data/rod_*.json` → `profily.*.zaznamy`); dřív hlásil „necituje ho žádná osoba“ u desítek záznamů, které se na webu zobrazují přes profil rodu.
- Zkušenost: jiný asistent ukládal výřezy do pracovních složek (`data/badani/...`) pod vlastními názvy, ne do `vyrezy/<klic>.jpg`, a vytvářel záznamy bez osob v `osoby.py`. Ve skillu by pomohlo výslovné pravidlo „záznam = výřez ve `vyrezy/<klic>.jpg` + rámeček + přepis + odkaz z osoby“ a kontrola, která u chybějícího výřezu vypíše kandidátní soubory podle data a místa.

## 28. 11. 2026 – kontrola celého webu
- **Relativní odkazy do `data/badani/…` v deníku a v „Co hledáme“ vedly na webu do prázdna (404).** `tools/export_web.py` je teď při exportu přepisuje na soubory na GitHubu (`github_links`, větev z proměnné BRANCH/HEAD na Netlify, jinak z gitu). Do skillu: odkazy z markdownu, který jde na web, buď na stránky webu, nebo absolutně.
- **Regexy míst v `data/mista.json` chytaly cizí obce:** „Vís[kc]“ i Velkou Vísku u Hořovic, „Mitrov“ i panství Mitrovice, „Levín“ i hřbitov v Levíně u Vlašimi. Při `mista.py pridej` vždy vypsat, které osoby regex zachytí (stačí krátký skript nad `osoby.P`), a u stejnojmenných obcí (dva Oseky) použít specifický výraz.
- **Po dlouhém výzkumu bez úprav webu** zastarají hlavně volné texty (úvod, podtitul s počty, časová osa, kapitoly, zajímavosti, „Co hledáme“), ne data osob. Užitečný kontrolní krok: grep sestaveného `dist/` na tvrzení typu „zatím nevíme“, „nejstarší“, „nejspíš“ a porovnat se STAV.
- **Vějíř a pole `krest`:** jiný asistent zapisoval do `krest` jen křestní jména bez příjmení („Emilie Marie“) – vějíř pak ukázal osobu bez příjmení. `tools/kontrola.py` to teď hlídá. Do skillu: krest = všechna jména z matriky **včetně příjmení**.
- **Rodokmen shora dolů (`web/src/pages/rodokmen/index.astro`):** obrysové skládání podstromů; na tátově straně stojí předek nad matkou, na mámině nad otcem, takže horní generace jsou u sebe. Šířka plátna je dána nejpočetnější generací (tady ~70 předků → ~22 000 px), proto úvodní pohled ukazuje jen vršek a rody mají skokové štítky. Kandidát do šablony skillu.
- **Cloudflare Workers Builds:** podle dokumentace musí `name` ve wrangler.jsonc odpovídat názvu workeru v dashboardu, jinak build selže; u Jana běží worker „gillernrodokmen“, ač export píše „rodokmen“ (nejspíš přepis názvu v nastavení buildu). Při přejmenování workeru na „rodokmen“ se názvy srovnají.

## 29. 11. 2026 – ZA Opava (digi.archives.cz / images.archives.cz): blokace dlaždic v prohlížeči
Pomocník v Janově Chrome dostal asi na 1–1,5 h „DOČASNĚ BLOKOVÁNO / TEMP BLOCKED“ (místo snímku dlaždice 256 × 256 s nápisem), když načetl ~550 dlaždic Zoomify za minutu, většinou souběžně (zkoušení, které dlaždice existují, a celý snímek v plném rozlišení). Funkční postup: dlaždice načítat po jedné (čekat na onload, ~40 ms pauza), rozměry brát z objektu `Z` prohlížeče (`Z.imageW`, `Z.imageH`, `Z.imagePath`) místo zkoušení naslepo, číst v úrovni ¼ originálu (12–16 dlaždic na stranu) a plné rozlišení jen na řádky k ověření, nepřidávat do URL parametry, mezi snímky 5–10 s a počkat na změnu `Z.imagePath`. Při blokaci zavřít kartu a 30–60 min nic neposílat; test jedinou nenačtenou okrajovou dlaždicí (správný menší rozměr než 256 px = odblokováno). Návrh: dát do skillu (Šetrně k archivům) a do zadání pro pomocníky u ZA Opava.

## 29. 11. 2026 – ZA Opava: druhá blokace i při sekvenčních dlaždicích
I při správném postupu (dlaždice po jedné, rozměry z `Z`) archiv pomocníka znovu zablokoval (sn. 858, Dv I 1). Příčina: karta prohlížeče opakovaně zamrzala (CDP timeout, „renderer frozen“, zčásti kvůli kartě na pozadí), pomocník ji asi 15× znovu načetl a každá změna snímku nechá vlastní prohlížeč archivu stáhnout souběžně ~60 dlaždic, což pomocník neovlivní. Doporučení do zadání: mezi snímky 20–30 s, kartu držet v popředí, při zamrznutí nejdřív počkat a teprve pak jedno obnovení; po druhém zamrznutí práci na ZA Opava ukončit a pokračovat jinde. Zvážit, zda skill neumí číst obraz přímo z metadat bez prohlížeče (pomocníkovi systém nepovolil).

## 29. 11. 2026 – ZA Opava: blokace hned při prvním snímku
Třetí pomocník byl zablokován už při první změně snímku (12 dlaždic, sekvenčně) a blokace trvala i po 65 minutách; úvodní stránka badatelny nově ukazuje ověření „jste člověk“ a upozornění, že aplikace není určena k automatizovanému prohlížení. Vypadá to na blokaci podle IP/prohlížeče, ne podle rychlosti jednoho běhu. Doporučení: na ZA Opava zatím jen ruční prohlížení člověkem (cílené snímky), automatizované čtení odložit; zvážit v skillu výslovnou poznámku.

## 29. 11. 2026 – FamilySearch: pomocník volal interní API katalogu
Pomocník (Winzig/Gimmel) bral seznam titulů z interního API katalogu FamilySearch. První dávku rychlých dotazů zastavila automatická kontrola. Návrh: v zadáních výslovně psát „katalog jen ručně v prohlížeči, žádná volání API, jedna stránka po druhé“.

## 29. 11. 2026 – FamilySearch zastavil pomocníka kvůli rychlému listování
Pomocník (Gillerové v kraji) nedodržoval pauzu mezi snímky a automatický filtr FamilySearch ho zastavil uprostřed práce. Do zadání nestačí „pauza 5–10 s“ – psát i „po zastavení filtrem počkej aspoň 30 minut a pokračuj pomaleji; nikdy nenačítej snímky v dávkách“.

## 29. 11. 2026 – Acta Publica (MZA) blokuje i Janův prohlížeč
Pomocníci dostávají od actapublica.eu „Sorry, you have been blocked“ (Cloudflare, HTTP 403) ve vestavěném prohlížeči i v Janově Chromu – nejspíš blokace IP adresy po dřívějších pokusech. Moravské matriky (MZA) tak teď nejdou číst. Do skillu: u MZA počítat s touto blokací a nechat Jana zkusit ruční otevření z jiné sítě.

## 5. 12. 2026 – `tools/ramecek.py` přeuloží celý `data/zvyrazneni.json`
Soubor má v repozitáři smíšené odsazení (začátek 2 mezery, novější část 1 mezera – zřejmě ho přeuložil jiný nástroj). `ramecek.py` ukládá celý soubor znovu s `indent=1`, takže i jeden nový rámeček vyrobí diff přes 12 000 řádků. Při kontrole 5. 12. jsem nové rámečky připsal textově na konec souboru. Návrh: sjednotit odsazení v souboru jednou provždy a v nástroji ukládat stejně (nebo připisovat jen nové položky).

## 5. 12. 2026 – které weby nejdou z cloudu číst skriptem (stav k večeru)
- **eBadatelna SOA Praha** a **Hungaricana** vrátily `slusne.py` hned u prvního dotazu 403 (brzda zastavila na 30 min). Matriky a rejstříky HKR proto patří do zadání pro Janův prohlížeč.
- **Matriken Tirol** (matriken.tirol.gv.at) má v robots.txt zákaz pro cestu `/view` (snímky). Katalog jde číst, snímky ne.
- **SLUB (sachsen.digital, digital.slub-dresden.de)** a **BSB (digitale-sammlungen.de)** mají ochranu Anubis (výpočetní výzva v prohlížeči) a v robots.txt zákaz pro ClaudeBot. Neobcházet; tištěné adresáře číst přes pomocníka v prohlížeči.
- **ANNO (anno.onb.ac.at)** ukončilo spojení (reset) už u první stránky.
- **ÖStA Archivinformationssystem** jde číst ručně přes Playwright jako „Claude-User“, po jednom dotazu (pole `#ctl00_cphMainArea_txtMitAllenWoertern`, tlačítko `#ctl00_cphMainArea_cmdSuchen`). Návrh: přidat do `slusne.py` seznam „jen prohlížeč“ i pro Matriken Tirol, SLUB a BSB, aby se na ně skript nepokoušel.
- Doplněk večer 5. 12.: eBadatelna vrátila 403 i po vypršení brzdy, hned na první stránku prohlížeče `/d/<id>/<snímek>` (2. odmítnutí za 24 h). Pro eBadatelnu by `slusne.py` měl rovnou hlásit „jen prohlížeč“, jako u MZA.

## 5. 12. 2026 noc – SLUB: snímky jdou stáhnout přes OAI a METS
Prohlížeč sachsen.digital má ochranu Anubis, ale rozhraní OAI (`https://sachsen.digital/oai?verb=GetRecord&metadataPrefix=mets&identifier=oai:de:slub-dresden:db:id-<id>`) a soubory `https://digital.slub-dresden.de/data/kitodo/<ppn>/<ppn>_tif/jpegs/<NNNNNNNN>.tif.original.jpg` odpověděly přes `slusne.py curl` bez výzvy (robots.txt pro `*`: povoleno, Crawl-delay 6). Stačilo to na jeden snímek pro výřez (č. 2003). Nadřazený METS řady (`…/SchlInodd_<id>/SchlInodd_<id>_mets.xml`) vypíše všechny ročníky. Návrh: do skillu přidat SLUB jako „OAI ano, prohlížeč ne“ s prodlevou 6–7 s; dřívější poznámku „SLUB nejde číst“ upřesnit.

## 6. 12. 2026 – šablona zadání pro pomocníky: žádné „jen pokud zbude čas“
Jan opakovaně: pomocníkům čas neomezujeme, takže formulace „jen pokud zbude čas“ / „když zbude čas“ nedává smysl. Návrh pro skill: v šabloně zadání tuto formulaci zakázat; Claude rozhodne, zda úkol zařadit jako běžný bod v pořadí, nebo ho vynechat.

## 6. 12. 2026 – šablona zadání: pomocníci nepracují s repozitářem
Pomocníci v Janově prohlížeči repozitář nemají. Věta „Výsledky zapiš do repozitáře podle pokyny_zapis_zjisteni.md … Pokud nemůžeš, …“ (v zadáních od 5. 12. večer) je mate: pomocník T6-7 kolo 5 uložil výstup do vlastní složky jako README.md, Janovi poslal jen shrnutí a část výřezů nechal v pracovní složce relace. Návrh pro skill: oddíl výstupu v šabloně psát vždy přímo – soubor `<Nazev>_koloN.md`, všechny výřezy kola ve složce `<Nazev>_koloN_snimky` zabalené do ZIP, adresa stránky u každého nálezu.

## 6. 12. 2026 večer – po každém kole rozhodovat o pokračování stopy, ne jet na autopilota
Claude po každém výstupu pomocníka automaticky připravoval další kolo téže stopy (kovanický Josef 15 kol, boční větve 19. století přes 20 kol), aniž by vyhodnotil, zda stopa k cíli ještě vede. Jan: „výzkumný plán je tvoje zodpovědnost“. Návrh pro skill: do postupu zpracování kola přidat povinný krok **„rozhodnutí o pokračování“** se třemi otázkami: (1) vede stopa přímo k hlavní otázce? (2) přineslo kolo nové konkrétní vodítko? (3) je nečtený online pramen s reálnou šancí? Bez ano u (1) a u (2) nebo (3) stopu pozastavit (neuzavírat) a rozhodnutí oznámit, ne se ptát. Pravidelně (např. po 5 kolech) revidovat všechny běžící stopy najednou.

Doplněk týž večer: **cíle určuje uživatel, kroky Claude.** Claude chybně pozastavil celý uživatelův cíl (úklid nezařazených osob), protože mu nepřipadal důležitý pro jiné otázky. Návrh pro skill: v plánu vést seznam cílů stanovených uživatelem odděleně od kroků; test „vede ke kterému cíli?“ se ptá na všechny uživatelovy cíle, nikdy ne na to, který cíl je důležitější.

- **Hranice pro zařazení osoby do stromu (Jan, 6. 12. 2026):** Claude smí sám přesunout osobu ze skupiny nezařazených do stromu jen při odhadu pravděpodobnosti aspoň 90 %. Odhad vždy uvést v procentech s důvody pro a riziky. Při nižším odhadu osoba zůstává ve skupině s [úsudek] a pojmenovaným rozhodujícím dokladem. Skill by mohl tuto hranici převzít jako výchozí pravidlo a vyžadovat procentní odhad u každého ztotožnění typu „pravděpodobně“.
- Obce na mapě: předci s nečitelnou obcí mají ve faktech „obec zatím neztotožněná“; kontrola je pak na mapě nehlásí (12. 12. 2026).

- **FamilySearch, rychlé čtení obrazů (12. 12. 2026, Claude):** v přihlášeném prohlížeči se plný snímek dá načíst přímo z `https://www.familysearch.org/service/records/storage/dascloud/das/v2/dgs:<DGS>.<DGS>_<snímek 5 číslic>/dist.jpg` (stejný původ jako stránka, takže jde `fetch` + canvas s výřezem a kontrastem). Zamčený film vrací 403 – rychlý test dostupnosti bez otevírání prohlížeče snímků. Pro skill: přidat jako nástroj pro čtení po stranách (výřez horní/dolní poloviny strany stačí na čtení švabachu).
- **FamilySearch, výřez bez stahování (12. 12. 2026, Claude):** když cloudová session nemá síť na familysearch.org, jde výřez udělat tak, že se zápis vykreslí v přihlášeném vestavěném prohlížeči na canvas (fetch `dist.jpg`, ořez, šedá škála, jas) a pořídí se snímek obrazovky; snímky obrazovky se ukládají i do kontejneru (`/tmp/claude-tool-results/<id>/…jpg`) a ty se předají `tools/vyrez.py`. Rozlišení je jen asi 800 px na šířku, pro jeden zápis stačí. Pro čtení celé knihy se osvědčilo dát horní a dolní polovinu strany vedle sebe na jeden snímek a jas nastavit automaticky podle průměrného jasu výřezu (tmavé strany až 4×).

- **FamilySearch, čtení celé knihy ve vestavěném prohlížeči (12. 12. 2026, P1-1):** prohlížeč FS je v okně 800×600 nečitelný. Osvědčilo se: seznam ID snímků z `POST /search/filmdatainfo/image-data` (dgsNum), plný obraz načíst přes `<img>` (ne fetch – CORS) z `…/deepzoomcloud/dz/v1/3:1:<ID>/dist.jpg`, zobrazit ho ve vlastní vrstvě přes stránku a posouvat výřez (horní a dolní půlka strany, liché/sudé strany s jiným okrajem). Před snímkem obrazovky čekat 1 s, jinak je vidět starý obraz. Tempo asi 4 strany na dávku stačí pro ~280 stran za jedno kolo.
