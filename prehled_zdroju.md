# Guilda Bronze: přehled zdrojů

_Standard guildy Bronze, verze 1.1, 1. 12. 2026._

Tento dokument je standard guildy Bronze a platí pro všechny týmy. Říká, které zdroje má každý tým načíst do bronze, odkud je vezme a jak často je stahuje. Bronze je první vrstva dat v lakehouse, tedy v úložišti týmu ve Fabricu, a zdroje se do ní ukládají tak, jak přišly. Jak mají data v bronze vypadat (názvy tabulek, povinné sloupce, log), říká druhý dokument, [Standard pro bronze](standard_bronze.md).

Zadáním se v celém dokumentu myslí Zadání semestrálního projektu ve verzi 4.

## 1. Pravidla

Pravidlo úrovně **Musí** platí pro každý tým. Od pravidla úrovně **Doporučeno** se tým smí odchýlit, když to zdůvodní v README, tedy v popisném souboru svého repozitáře. Poslední sloupec tabulky říká, ze které kapitoly zadání pravidlo vychází a co k ní přidává guilda.

| Č. | Pravidlo | Úroveň | Vysvětlení | Kde to je v zadání |
|---|---|---|---|---|
| | **Všechny zdroje** | | | |
| A1.1 | Každý zdroj se načítá tak, jak říká jeho řádek v přehledu, a nikdy častěji než jednou denně. | Musí | Přehled u každého zdroje říká, jak často se stahuje a kolik dat z něj musí tým mít aspoň. U databází to stojí nad tabulkou, u API a otevřených dat v jejích sloupcích. Jednou denně znamená, že se každý zdroj za den úspěšně stáhne nejvýš jednou. Běh přitom smí zdroj volat vícekrát, když ho jinak nejde stáhnout celý, například po stránkách. Po selhání se smí spustit znovu a doplní jen to, co chybí (pravidlo B3.6 ve Standardu pro bronze). K tomuto výkladu zadání je poznámka pod tabulkou. Kdo potřebuje něco udělat jinak, postupuje podle pravidla C1.1 ve Standardu pro bronze. Doporučený nástroj závazný není, protože na volbě nástroje nezávisí nikdo další. | Strop jednou denně je v kapitole Pravidla pro šetření kapacity, část Zdroje dat. Guilda přidává, že je přehled závazný pro všechny týmy. |
| A1.2 | Každý zdroj má kód z prvního sloupce přehledu a tým ho používá všude, kde zdroj pojmenovává. | Musí | Kód má tvar `zdroj.název`, například `fabricsql.cestujici`. Tým ho zapisuje do sloupce `_source` každého řádku, do názvu složky se staženými soubory a do logu. Od kteréhokoli řádku nebo souboru se tak dá dojít k řádku přehledu, ke kterému patří. | Sloupec `_source` předepisuje kapitola Architektura a požadované výstupy, řádek Bronze. Zadání neříká, co v něm má být, a to přidává guilda. |
| | **Fabric SQL** | | | |
| A2.1 | Fabric SQL se načte jednou celé a tým doloží, že v bronze nic nechybí. | Musí | Po načtení se ke zdroji už nesmí přistupovat, takže úplnost musí jít doložit bez dalšího čtení zdroje. Tým proto u každé tabulky ověří, že počet řádků v bronze odpovídá počtu, který nástroj při načtení přečetl ze zdroje, a že se klíč neopakuje ani nechybí. Postup je v oddíle 3.1. | Jedno plné a ověřené načtení požaduje kapitola Datové zdroje, část A, a kapitola Pravidla pro šetření kapacity, část Zdroje dat. Guilda přidává, čím se načtení ověří. |
| A2.2 | Po ověření je čtení Fabric SQL vypnuté. | Musí | Položka, která z Fabric SQL čte, nemá nastavený žádný plán automatického spouštění a zdroj má v konfigurační tabulce ve sloupci `is_active` hodnotu ne. Zdroj se tak nemůže omylem načíst podruhé. | Kapitola Pravidla pro šetření kapacity ukládá v části Plánování a běh vypnout nepotřebné plány a v části Penalizace trestá opakovaný přístup k Fabric SQL srážkou bodů. Guilda přidává příznak v konfigurační tabulce. |
| | **Azure SQL** | | | |
| A3.1 | Azure SQL se načte jednou celé a potom se čtou jen nové a změněné řádky, nejvýš jednou denně. | Musí | Čtení jen nových a změněných řádků se říká přírůstek. Nové řádky se poznají podle sloupce s časem. Zadání jmenuje `UPDATED_AT` a `CREATED_AT` a u dat z aplikace čas relace nebo události. Které z těchto sloupců jednotlivé tabulky mají, zjistí tým při přípravě prvního načtení. Přírůstek podle sloupce s časem nepozná řádky, které ve zdroji někdo smazal, a změněný řádek načte, jen když se mu změní hodnota v tomto sloupci. | Kapitola Pravidla pro šetření kapacity, část Zdroje dat, a kapitola Architektura a požadované výstupy, řádek Ingest. Jak úvodní načtení rozložit do přidělených termínů, popisuje kapitola Datové zdroje, část B. |
| | **Veřejná API** | | | |
| A4.1 | Z API se stahuje všechno, co přehled žádá. Neúplné stažení se zapíše do logu jako neúspěch. | Musí | API vrací dlouhé seznamy po částech, kterým se říká stránky. Plná stránka se proto nikdy nebere jako poslední a čte se dál, dokud nepřijde stránka neúplná. Bez této kontroly vypadají zkrácená data jako úplná: Golemio vrátí nejvýš 100 odjezdů na jedno volání a žádnou chybu přitom nehlásí. Počet stránek v jednom běhu má zároveň pevný strop, aby se při chybě nestahovalo donekonečna. Postup pro odjezdy je v oddíle 3.2. | Kapitola Datové zdroje, část E, chce každé stažení zapsat do logu a výpadky vykazovat jako úplnost a zakazuje nekontrolované stahování. Guilda přidává kontrolu stránek a jejich strop. |
| A4.2 | Tým dodržuje limity volání, které poskytovatel API uvádí. | Musí | Golemio dovoluje 20 požadavků za 8 sekund na jeden token. Open-Meteo v bezplatném přístupu dovoluje 600 požadavků za minutu, 5 000 za hodinu a 10 000 za den. | Kapitola Pravidla, tipy a zdroje, část Pravidla, bod Externí API. |
| A4.3 | Volání, které skončí chybou, se zkouší znovu, celkem nejvýš třikrát, a jen po chybě, která může sama pominout. | Musí | Opakuje se po přetížení služby (stav odpovědi 429), po chybě na straně služby (stavy od 500) a po výpadku sítě. Chybný dotaz nebo neplatný token (ostatní stavy od 400) se opakováním nespraví, proto se neopakují. Každé volání má mít časový limit, aby zaseknuté spojení nezdrželo celý běh. Doporučený limit je 10 sekund na spojení a 30 sekund na čtení. | Opakování po chybě požaduje kapitola Architektura a požadované výstupy, řádek Ingest. Guilda přidává, které chyby se opakují a kolikrát. |
| A4.4 | Token není v kódu, v Gitu, v adrese volání ani v logu. | Musí | Token je tajný klíč, kterým se tým u API prokazuje. Posílá se jen v hlavičce požadavku, což je údaj, který jde s voláním vedle adresy. Adresa volání se zapisuje do logu, hlavička ne. Token se ukládá do trezoru Azure Key Vault nebo do Fabric connection. Python notebook ho čte z Key Vault. | Kód a Git zakazuje kapitola Pravidla, tipy a zdroje, část Pravidla, bod Security, a jmenuje i obě místa pro uložení. Guilda přidává adresu volání a log. |
| A4.5 | Počasí a svátky stahuje každý tým aspoň ve společném rozsahu. | Musí | Otázka dopravce č. 3 srovnává prodeje jízdenek s počasím a otázka č. 4 prodeje a kontroly se svátky. Kdyby měl každý tým jiné období nebo jiné veličiny, vyšly by odpovědi každému týmu jinak. Společný rozsah je v oddíle 3.3. | Kapitola Datové zdroje, část C, chce hodinové počasí pro Prahu a státní svátky ČR. Guilda přidává období a veličiny. |
| A4.6 | Polohy a zpoždění vozidel se berou ze souborů GTFS Realtime. Mimořádnosti a výluky se berou z kanálů RSS a k nim z hlášení Golemia (infotexts). | Doporučeno | U poloh dovoluje zadání dvě cesty: dotaz na API Golemia, nebo stažení hotového souboru. Soubor nepotřebuje token a stáhne se celý jedním voláním, takže u něj nehrozí zkrácená odpověď. U mimořádností a výluk se obě cesty ze zadání nenahrazují, ale doplňují. Zadání chce u každé události dotčené linky i zastávky. Kanály RSS mají ve zvláštním poli linky, zastávky jen v textu. Hlášení z Golemia mají ve zvláštním poli zastávky a linky nemají. Zastávka v hlášení je ta, pro kterou text platí, a nemusí to být zastávka, které se událost týká. Zpětně stáhnout nejde ani jeden zdroj, proto je bezpečnější sbírat oba. | Obě cesty nabízí kapitola Datové zdroje, část E. U poloh chce, aby tým svou volbu zdůvodnil. U hlášení zadání oba zdroje spojuje slovem „nebo“. Guilda doporučuje oba, protože každý nese jinou část toho, co zadání chce v silver. |
| A4.7 | Zastávky pro odjezdy se vybírají podle počtu kontrol a stížností. | Doporučeno | Otázka dopravce č. 1 se ptá, na kterých linkách a zastávkách se nejčastěji jezdí načerno, a otázka č. 9, jestli stížnosti na zpoždění odpovídají skutečným zpožděním na daných linkách. Odjezdy se proto vyplatí sbírat tam, kde je nejvíc kontrol a stížností, a doplnit je o velké přestupní stanice. Tabulka `bronze_prepravni_kontrola` má zastávku ve sloupci `STATION_STOP_NAME`, tabulka `bronze_podnet_cestujiciho` má linku ve sloupci `LINE_ID`. Které zastávky to budou, si určí a zdůvodní každý tým sám. | Kapitola Datové zdroje, část E, chce odjezdy aspoň z 20 zastávek a zdůvodnění výběru. |
| | **Otevřená data** | | | |
| A5.1 | Archiv jízdních řádů GTFS se ukládá každý den celý a nerozbalený. | Musí | Zadání chce sledovat, jak se linky a jejich dopravci mezi dny mění, a k tomu je potřeba archiv z každého dne. Druhým důvodem je denní sběr: stažená zpoždění odkazují na spoje z jízdního řádu, a proto je k nim potřeba jízdní řád, který ten den platil. Archiv z téhož dne to zaručí i tehdy, když se jízdní řád mezi dny změní. Ukládá se celý, protože stažený soubor se podle pravidla B3.3 ve Standardu pro bronze nemění. | Denní snímky a historii změn požaduje kapitola Datové zdroje, část D. Guilda přidává, že se ukládá celý nerozbalený archiv. |
| A5.2 | Tým uvede v README licenci každého externího zdroje a odkaz na ni. | Musí | Licence jsou podmínky, za kterých poskytovatel dovoluje data používat. Aby je nehledal každý tým zvlášť, je společná tabulka licencí s odkazy v oddíle 3.4. | Kapitola Pravidla, tipy a zdroje, část Pravidla, bod Licence. |

**Poznámka k výkladu zadání (pravidlo A1.1).** Zadání dovoluje stahovat každý zdroj nejvýš jednou denně a zakazuje průběžné stahování, včetně smyčky v notebooku, která opakovaně volá API. Guilda to chápe tak, že zakázané je stahovat totéž opakovaně v průběhu dne. Jeden denní běh, který zdroj zavolá vícekrát jen proto, aby ho stáhl celý, tedy kvůli stránkám jedné odpovědi nebo kvůli 20 zastávkám, za průběžné stahování nepovažuje. Stejně tak za ně nepovažuje zopakování běhu po selhání, které doplní jen to, co chybí.

## 2. Přehled zdrojů

Každý řádek přehledu je jeden zdroj, který se stahuje samostatně: jedna tabulka databáze, jedna adresa API nebo jeden soubor. První sloupec je kód zdroje podle pravidla A1.2. Poznámka „nelze doplnit“ ve sloupci Jak často znamená, že zdroj nabízí jen aktuální stav, takže den, kdy sběr neběžel, už nikdo nezíská.

### A. Fabric SQL

Fabric SQL je první databáze dopravce. Obsahuje cestující, revizory, přepravní kontroly, pohledávky, platby, vymáhání, reklamace, vratky a podněty cestujících. Data se v ní nemění, proto se načítá jen jednou (pravidla A2.1 a A2.2). Doporučený nástroj je Copy job, který tabulky zkopíruje bez psaní kódu. Cílová tabulka se jmenuje `bronze_` a název za tečkou, například `bronze_cestujici`.

| Kód | Jeden řádek je | Počet řádků (orientačně) | Klíč |
|---|---|---|---|
| `fabricsql.cestujici` | osoba | 61 964 | `PERSON_SK` |
| `fabricsql.revizor` | revizor | 300 | `INSPECTOR_SK` |
| `fabricsql.prepravni_kontrola` | kontrola | 5 000 | `INSPECTION_CASE_SK` |
| `fabricsql.pohledavka` | pohledávka | 5 000 | `RECEIVABLE_SK` |
| `fabricsql.platba` | platba | 4 582 | `PAYMENT_SK` |
| `fabricsql.collection_vymahani` | krok vymáhání | 976 | `COLLECTION_ACTION_SK` |
| `fabricsql.claim_reklamace_pokuty` | reklamace | 450 | `CLAIM_SK` |
| `fabricsql.refund` | vratka včetně neúspěšných pokusů | 147 | `REFUND_SK` |
| `fabricsql.podnet_cestujiciho` | podnět cestujícího | 809 | `SUBMISSION_SK` |

Počty řádků jsou orientační a slouží k porovnání. Zadání říká, že se data ve Fabric SQL nemění, takže by je měl mít každý tým stejné. Komu vyjde jiný počet, pravidlo neporušuje a dá guildě vědět.

### B. Azure SQL

Azure SQL je druhá databáze dopravce. Obsahuje prodeje jízdenek a data z mobilní aplikace za období od 1. 1. do 1. 8. 2026 a podle zadání v ní data během semestru mohou přibývat. Proto se čte opakovaně (pravidlo A3.1). Cílová tabulka se jmenuje stejně jako u Fabric SQL, například `bronze_ticket_sale`.

Doporučený nástroj je Copy job v režimu přírůstku, spouštěný z pipeline. První běh načte celou tabulku, každý další jen nové a změněné řádky, a Copy job si sám pamatuje, kde skončil. Pipeline kolem něj zajistí dvě věci, které Copy job sám neumí: před načtením porovná sloupce zdroje s bronze (pravidlo B4.1 ve Standardu pro bronze) a po načtení zapíše řádek do logu (pravidlo B6.1). Klíč tabulky a sloupec pro přírůstek zapíše tým do své konfigurační tabulky.

Podle ceníku Microsoftu má Copy job v režimu přírůstku dvojnásobnou sazbu spotřeby kapacity proti aktivitě Copy v pipeline (3 a 1,5 CU hodiny, kde CU je jednotka spotřeby kapacity), a to i při úvodním plném načtení. Tým, který chce kapacitu šetřit, může místo něj použít pipeline s aktivitou Copy. Hranici, odkud se má příště číst, si pak hlídá sám.

| Kód | Jeden řádek je | Co o tabulce říká zadání |
|---|---|---|
| `azuresql.ticket_sale` | prodej jízdenky | Má asi 1 milion řádků. Čte se přírůstkem podle `UPDATED_AT` nebo `CREATED_AT`. |
| `azuresql.app_session` | relace, tedy jedno otevření aplikace | Čte se přírůstkem podle času relace. |
| `azuresql.app_event` | událost v aplikaci | Má asi 2,3 milionu řádků. Čte se přírůstkem podle času události. |
| `azuresql.app_user` | uživatelský účet aplikace | Pokud se tabulka mění, čte se přírůstkem podle `UPDATED_AT` nebo `CREATED_AT`. |
| `azuresql.app_campaign` | marketingová kampaň nebo push notifikace | Pokud se tabulka mění, čte se přírůstkem podle `UPDATED_AT` nebo `CREATED_AT`. |
| `azuresql.app_store_review` | recenze aplikace z obchodu | Pokud se tabulka mění, čte se přírůstkem podle `UPDATED_AT` nebo `CREATED_AT`. |

Doporučené nastavení Copy jobu, které vychází z dokumentace Microsoftu:

1. Sloupec pro přírůstek je ten, který pro tabulku jmenuje zadání. Kde má tabulka `UPDATED_AT` i `CREATED_AT`, použije se `UPDATED_AT`, pokud je vyplněný u každého řádku, jinak `CREATED_AT`. Řádky s prázdnou hodnotou v tomto sloupci totiž Copy job při dalších bězích vynechá.
2. Data se zapisují přidáváním (Append).
3. Technické sloupce doplní funkce audit columns: čas načtení jako `_ingested_at`, označení běhu jako `_run_id` a pevnou hodnotu s kódem zdroje jako `_source`.
4. Volba vyprázdnit cíl před plným načtením zůstává vypnutá a přírůstek se neresetuje. Jinak by se všechno načetlo podruhé. Stejně dopadne pozdější změna sloupce pro přírůstek, proto ho tým vybere předem a už nemění.
5. Úvodní načtení velkých tabulek si tým rozloží do přidělených termínů podle kapitoly Datové zdroje, část B.

### C. Veřejná API

Veřejná API jsou cizí služby na internetu, od kterých si program data vyžádá. Doporučený nástroj je Python notebook spouštěný z pipeline, protože upozornění na selhání posílá podle zadání pipeline. Každá odpověď se uloží beze změny do složky podle kódu zdroje, například `Files/bronze/golemio/departureboards/` (pravidlo B1.3 ve Standardu pro bronze).

Polohy a zpoždění vozidel jde získat buď dvojicí souborů `gtfsrt_vehicle_positions` a `gtfsrt_trip_updates`, nebo dotazem `vehiclepositions`. Tým potřebuje jen jednu z těchto dvou cest. Mimořádnosti a výluky jsou v kanálech RSS v tabulce D a v dotazu `infotexts`. Tyto dva zdroje se doplňují. Co je doporučené, určuje pravidlo A4.6.

| Kód | Co to je | Jak často | Formát | Co stáhnout aspoň |
|---|---|---|---|---|
| `openmeteo.archive` | počasí po hodinách | jednou, později jen doplnit nové období | JSON | rozsah podle oddílu 3.3 |
| `nager.holidays` | státní svátky | jednou | JSON | rozsah podle oddílu 3.3 |
| `golemio.gtfsrt_vehicle_positions` | polohy vozidel, soubor GTFS Realtime | denně, nelze doplnit | protobuf | celý soubor |
| `golemio.gtfsrt_trip_updates` | zpoždění spojů, soubor GTFS Realtime | denně, nelze doplnit | protobuf | celý soubor |
| `golemio.gtfsrt_alerts` | hlášení o provozu, soubor GTFS Realtime, dobrovolný zdroj nad rámec zadání | denně, nelze doplnit | protobuf | celý soubor |
| `golemio.departureboards` | odjezdy ze zastávek | denně, nelze doplnit | JSON | odjezdy aspoň z 20 zastávek |
| `golemio.vehiclepositions` | polohy a zpoždění vozidel dotazem na API, druhá cesta k pravidlu A4.6 | denně, nelze doplnit | JSON | všechna vozidla |
| `golemio.infotexts` | hlášení pro zastávkové tabule, doplněk ke kanálům RSS podle pravidla A4.6 | denně, nelze doplnit | JSON | všechna platná hlášení |

### D. Otevřená data

Otevřená data jsou soubory, které poskytovatel nabízí volně ke stažení. Doporučený nástroj i způsob uložení jsou stejné jako u API.

| Kód | Co to je | Jak často | Formát | Co stáhnout aspoň |
|---|---|---|---|---|
| `pid.gtfs` | jízdní řády | denně | ZIP | celý archiv |
| `pid.stops` | seznam zastávek | aspoň jednou, doporučeno jednou týdně | JSON | celý soubor |
| `pid.rss_mimoradnosti` | hlášení mimořádností | denně, nelze doplnit | XML | celý kanál |
| `pid.rss_vyluky` | hlášení výluk | denně, nelze doplnit | XML | celý kanál |
| `praha.mestske_casti` | hranice městských částí | jednou | GeoJSON | všech 57 městských částí |
| `csu.cru02m` | návštěvnost ubytovacích zařízení po měsících a krajích | jednou | CSV | celý soubor |
| `csu.cruhvd3` | návštěvnost ubytovacích zařízení po letech, dobrovolný zdroj | jednou | CSV | celý soubor |
| `csu.porkr01` | počet obyvatel po krajích | jednou | CSV | celý soubor |

Zadání jmenuje ještě Roční statistiky PID. Tuto datovou sadu guilda v katalogu otevřených dat nenašla, proto v přehledu chybí.

## 3. Podrobnosti k pravidlům

### 3.1 Jak doložit, že je Fabric SQL načtené celé (pravidlo A2.1)

Tým u každé z devíti tabulek ověří dvě věci a výsledek zapíše do README:

1. Počet řádků v bronze se rovná počtu řádků, který nástroj při načtení přečetl ze zdroje.
2. Klíč z tabulky A je vyplněný v každém řádku a žádná jeho hodnota se neopakuje.

Počet řádků v bronze a kontrolu klíče ukáže jeden dotaz. Obě čísla, která vrátí, se musí rovnat sobě navzájem i počtu přečtenému ze zdroje. U cestujících je to podle tabulky A 61 964:

```sql
SELECT COUNT(*) AS radku, COUNT(DISTINCT PERSON_SK) AS ruznych_klicu
FROM bronze_cestujici;
```

### 3.2 Jak stáhnout všechny odjezdy z Golemia (pravidlo A4.1)

Dokumentace Golemia uvádí, že parametr `limit` smí být až 1 000. Měření ale ukázalo, že jedno volání odjezdových tabulí vrátí nejvýš 100 odjezdů, i když se jich žádá víc, a žádnou chybu nehlásí. Odjezdy se proto čtou po stránkách: každé volání má parametry `limit=100` a `total=1000` a parametr `offset`, který se s každou další stránkou zvyšuje o 100. Aby na sebe stránky navazovaly, mají všechna volání jedné série stejný výchozí čas v parametru `timeFrom` a řazení `order=timetable`.

Jedna taková série vydá nejvýš 1 000 odjezdů. Zastávka, která jich má ve sledovaném čase víc, potřebuje další sérii, která začíná časem posledního staženého odjezdu. Sérii, která všechny odjezdy nezískala, zapíše tým do logu jako `FAILED` u jejího posledního volání.

### 3.3 Společný rozsah počasí a svátků (pravidlo A4.5)

Tabulka říká, co musí stáhnout každý tým. Stáhnout víc tým smí.

| Co | Společný rozsah | Proč |
|---|---|---|
| Počasí: období | nejméně od 1. 1. do 1. 8. 2026 | Za toto období jsou podle zadání prodeje jízdenek (kapitola Datové zdroje, část B) a otázka dopravce č. 3 je srovnává s počasím. Když prodeje přibudou, tým chybějící období dostáhne. |
| Počasí: adresa | archiv na adrese `archive-api.open-meteo.com/v1/archive` s parametry `latitude`, `longitude`, `start_date`, `end_date` a `hourly` | Je to archiv historického počasí, na který odkazuje zadání (kapitola Datové zdroje, část C). |
| Počasí: místo a krok | jeden bod v Praze, který si tým zvolí, hodnoty po hodinách | Hodinové počasí pro Prahu žádá zadání ve stejné části. |
| Počasí: veličiny | teplota (`temperature_2m`), srážky (`precipitation`) a kód počasí (`weather_code`) | Jsou to základní veličiny, ze kterých se pozná, jaké počasí v danou hodinu bylo. |
| Počasí: čas | UTC, tedy světový čas, který se v létě ani v zimě neposouvá. Stačí nechat parametr `timezone` na výchozí hodnotě GMT. | Při dotazu s pražským časem použila služba pro celé období posun platný v den dotazu, takže letní hodiny vyšly o hodinu vedle. V UTC tato chyba nevzniká. |
| Svátky | Česko, roky 2024 až 2026 | Otázka dopravce č. 4 srovnává se svátky i přepravní kontroly a ty začínají v říjnu 2024. |

### 3.4 Licence externích zdrojů (pravidlo A5.2)

Licence jsou dohledané na stránkách poskytovatelů a v národním katalogu otevřených dat. Kde se licenci najít nepodařilo, uvede to tým v README také.

| Zdroj | Licence | Odkaz | Poznámka |
|---|---|---|---|
| Open-Meteo | CC BY 4.0, je nutné uvést zdroj | [open-meteo.com/en/terms](https://open-meteo.com/en/terms) | Bezplatný přístup je určený jen pro nekomerční užití. |
| Golemio, polohy vozidel | CC0 | [api.golemio.cz/api-keys](https://api.golemio.cz/api-keys/) | Licenci uvádí národní katalog otevřených dat u datové sady Polohy vozů PID. Podmínky služby zakazují předat přístupové údaje třetí osobě. |
| Golemio, ostatní data | nenalezena | [api.golemio.cz/api-keys](https://api.golemio.cz/api-keys/) | |
| Nager.Date | u dat není uvedena | [date.nager.at](https://date.nager.at/) | Zdrojový kód služby má licenci MIT. |
| PID: jízdní řády GTFS a seznam zastávek | CC BY 4.0 | [pid.cz/o-systemu/opendata](https://pid.cz/o-systemu/opendata/) | |
| PID: kanály RSS | CC BY | [pid.cz/rss-kanal](https://pid.cz/rss-kanal/) | Licenci uvádí národní katalog otevřených dat. |
| Městské části (IPR Praha) | CC BY 4.0 | [opendata.praha.eu](https://opendata.praha.eu/) | Licenci uvádí národní katalog otevřených dat. |
| ČSÚ | CC BY 4.0 | [csu.gov.cz, podmínky užití](https://csu.gov.cz/podminky_pro_vyuzivani_a_dalsi_zverejnovani_statistickych_udaju_csu) | Katalog u dvou sad uvádí volnější CC0. Do README patří přísnější CC BY 4.0. |

## 4. Pojmy

| Pojem | Význam |
|---|---|
| **API** | Rozhraní, přes které si program od cizí služby vyžádá data po internetu. |
| **Token** | Tajný klíč, kterým se tým u API prokazuje. |
| **Stav odpovědi** | Číslo, kterým API říká, jak volání dopadlo. Stav 200 znamená úspěch, stavy od 400 do 499 chybu v dotazu a stavy od 500 chybu na straně služby. |
| **GTFS** | Rozšířený formát jízdních řádů. Je to archiv ZIP s textovými soubory, například s linkami, zastávkami a spoji. |
| **GTFS Realtime** | Doplněk GTFS pro aktuální provoz. Jsou to soubory s polohami vozidel, zpožděními a hlášeními ve formátu protobuf, který se čte knihovnou. |
| **RSS** | Kanál novinek ve formátu XML. Tady nese hlášení mimořádností a výluk. |
| **Klíč** | Sloupec nebo skupina sloupců, jejichž hodnota je u každého záznamu ve zdroji jiná. |
| **Přírůstek** | Čtení jen těch řádků, které od minulého běhu přibyly nebo se změnily. |
| **Log** | Tabulka, do které se zapisuje, co se kdy stáhlo a jak to dopadlo. |
| **Konfigurační tabulka** | Tabulka se seznamem zdrojů, které má tým načítat. Popisuje ji Standard pro bronze. |
| **Copy job** | Položka Fabricu, která kopíruje data ze zdroje do lakehouse bez psaní kódu. |
| **Python notebook** | Položka Fabricu, ve které tým píše vlastní kód v Pythonu. Myslí se notebook bez Sparku, protože Spark zadání zakazuje. |
| **Pipeline** | Položka Fabricu, která spouští kroky za sebou, například notebook, a umí poslat upozornění, když krok selže. |
| **Golemio** | Datová platforma Prahy, kterou provozuje Operátor ICT. Nabízí data o provozu pražské dopravy. |
| **PID, ČSÚ** | Pražská integrovaná doprava a Český statistický úřad. |
| **CC BY, CC0** | Běžné licence otevřených dat. CC BY dovoluje data použít, když se uvede zdroj. CC0 neklade žádné podmínky. |
