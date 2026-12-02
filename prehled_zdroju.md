# Guilda Bronze: přehled zdrojů

_Standard guildy Bronze, verze 2.1, 2. 12. 2026._

Tento dokument je standard guildy Bronze a platí pro všechny týmy. Říká, které zdroje má každý tým načíst do bronze, odkud je vezme a jak často je stahuje. Bronze je první vrstva dat v lakehouse, tedy v úložišti týmu ve Fabricu, a zdroje se do ní ukládají tak, jak přišly. Jak mají data v bronze vypadat (názvy tabulek, povinné sloupce, log), říká druhý dokument, [Standard pro bronze](standard_bronze.md).

Zadáním se v celém dokumentu myslí Zadání semestrálního projektu ve verzi 4.

## 1. Pravidla

Pravidlo úrovně **Musí** platí pro každý tým. Od pravidla úrovně **Doporučeno** se tým smí odchýlit, když to zdůvodní v README, tedy v popisném souboru svého repozitáře. Tabulka uvádí jen znění pravidel. Číslo pravidla je odkaz na jeho vysvětlení v [oddíle 5](#5-vysvětlení-pravidel-a-kde-to-je-v-zadání), kde je i kapitola zadání, ze které pravidlo vychází, a co k ní přidává guilda. Některá pravidla vycházejí z rozhodnutí a doporučení vyučujících v prezentaci Guildy a squady, review 4, z 1. 12. 2026, a [oddíl 5](#5-vysvětlení-pravidel-a-kde-to-je-v-zadání) to u nich uvádí.

| Č. | Pravidlo | Úroveň |
|---|---|---|
| | **Všechny zdroje** | |
| [A1.1](#a11) | Každý zdroj se načítá tak, jak říká jeho řádek v přehledu, a nikdy častěji než jednou denně. | Musí |
| [A1.2](#a12) | Každý zdroj má kód z prvního sloupce přehledu a tým ho používá všude, kde zdroj pojmenovává. | Musí |
| [A1.3](#a13) | Všechny denní zdroje týmu stahuje jeden denní běh. | Doporučeno |
| | **Fabric SQL** | |
| [A2.1](#a21) | Fabric SQL se načte jednou celé a tým doloží, že v bronze nic nechybí. | Musí |
| [A2.2](#a22) | Po ověření je čtení Fabric SQL vypnuté. | Musí |
| [A2.3](#a23) | Položka, která z Fabric SQL čte, má pojistku proti druhému spuštění. | Doporučeno |
| | **Azure SQL** | |
| [A3.1](#a31) | Azure SQL se načte nejvýš dvakrát a pokaždé celá. Termíny obou načtení určuje rozpis guildy. | Musí |
| [A3.2](#a32) | Velké tabulky `APP_EVENT` a `TICKET_SALE` se načítají mimo výuku. Smí se načíst po částech, například po měsících, a každá část se načte jen jednou. | Musí |
| [A3.3](#a33) | Načtení Azure SQL se spouští ručně a žádnou část nenačte podruhé. | Musí |
| [A3.4](#a34) | Každá část se nejdřív uloží jako soubor Parquet do Files a bronze tabulka se postaví z něj. | Doporučeno |
| | **Veřejná API** | |
| [A4.1](#a41) | Z API se stahuje všechno, co přehled žádá. Neúplné stažení se zapíše do logu jako neúspěch. | Musí |
| [A4.2](#a42) | Tým dodržuje limity volání, které poskytovatel API uvádí. | Musí |
| [A4.3](#a43) | Volání, které skončí chybou, se zkouší znovu, celkem nejvýš třikrát, a jen po chybě, která může sama pominout. | Musí |
| [A4.4](#a44) | Token není v kódu, v Gitu, v adrese volání ani v logu. | Musí |
| [A4.5](#a45) | Počasí a svátky stahuje každý tým aspoň ve společném rozsahu. Počasí se stáhne jednou z archivu a pak denně za poslední dny. | Musí |
| [A4.6](#a46) | Polohy a zpoždění vozidel se berou ze souborů GTFS Realtime. Mimořádnosti a výluky se berou z kanálů RSS a k nim z hlášení Golemia (infotexts). | Doporučeno |
| [A4.7](#a47) | Zastávky pro odjezdy se vybírají podle počtu kontrol a stížností. | Doporučeno |
| | **Otevřená data** | |
| [A5.1](#a51) | Archiv jízdních řádů GTFS se stáhne přesně dvakrát, poprvé do 7. 12. 2026 a podruhé mezi 14. a 20. 12. 2026. Ukládá se celý a nerozbalený. | Musí |
| [A5.2](#a52) | Tým uvede v README licenci každého externího zdroje a odkaz na ni. | Musí |

## 2. Přehled zdrojů

Každý řádek přehledu je jeden zdroj, který se stahuje samostatně: jedna tabulka databáze, jedna adresa API nebo jeden soubor. První sloupec je kód zdroje podle pravidla [A1.2](#a12). Poznámka „nelze doplnit“ ve sloupci Jak často znamená, že zdroj nabízí jen aktuální stav, takže den, kdy sběr neběžel, už nikdo nezíská.

### A. Fabric SQL

```mermaid
flowchart LR
    SRC[("Fabric SQL<br/>9 tabulek")] -- "jednou celé" --> T["Tabulky v bronze<br/>bronze_cestujici<br/>bronze_revizor<br/>bronze_prepravni_kontrola<br/>a dalších 6"]
    T -- "ověřit počet řádků a klíč" --> OFF(["čtení zdroje vypnout"])
```

Fabric SQL je první databáze dopravce. Obsahuje cestující, revizory, přepravní kontroly, pohledávky, platby, vymáhání, reklamace, vratky a podněty cestujících. Data se v ní nemění, proto se načítá jen jednou (pravidla [A2.1](#a21) až [A2.3](#a23)). Doporučený nástroj je Copy job, který tabulky zkopíruje bez psaní kódu. Cílová tabulka se jmenuje `bronze_` a název za tečkou, například `bronze_cestujici`.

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

```mermaid
flowchart LR
    M[("Zrcadlo ve Fabricu<br/>DB_AZ_Mirrored_sqdb4it433")] -- "nejvýš dvakrát,<br/>pokaždé celá" --> T["Tabulky v bronze<br/>bronze_ticket_sale<br/>bronze_app_session<br/>bronze_app_event<br/>bronze_app_user<br/>bronze_app_campaign<br/>bronze_app_store_review"]
    M -. "doporučeno:<br/>nejdřív soubor" .-> P["Files/bronze/azuresql/…<br/>soubor Parquet"]
    P -.-> T
```

Azure SQL je druhá databáze dopravce. Obsahuje prodeje jízdenek a data z mobilní aplikace za období od 1. 1. do 1. 8. 2026. Načítá se nejvýš dvakrát a pokaždé celá, termíny určuje rozpis guildy (pravidla [A3.1](#a31) až [A3.3](#a33)). Rozpis guilda vydává zvlášť, protože se mění častěji než pravidla. Cílová tabulka se jmenuje stejně jako u Fabric SQL, například `bronze_ticket_sale`, a obě načtení se do ní přidají.

Data se čtou ze zrcadla databáze, které vyučující připravili ve Fabricu jako položku `DB_AZ_Mirrored_sqdb4it433`. Vlastní zrcadlení si tým nezakládá, zadání ho zakazuje. Doporučený nástroj je Python notebook, protože v jednom běhu uloží soubor, postaví z něj tabulku, porovná sloupce se zdrojem (pravidlo [B4.1](standard_bronze.md#b41) ve Standardu pro bronze) a zapíše log (pravidlo [B6.1](standard_bronze.md#b61)). Postup čtení ze zrcadla guilda zatím neověřila.

| Kód | Jeden řádek je |
|---|---|
| `azuresql.ticket_sale` | prodej jízdenky |
| `azuresql.app_session` | relace, tedy jedno otevření aplikace |
| `azuresql.app_event` | událost v aplikaci |
| `azuresql.app_user` | uživatelský účet aplikace |
| `azuresql.app_campaign` | marketingová kampaň nebo push notifikace |
| `azuresql.app_store_review` | recenze aplikace z obchodu |

Velké tabulky jsou podle zadání `azuresql.app_event` s asi 2,3 miliony řádků a `azuresql.ticket_sale` s asi 1 milionem řádků (pravidlo [A3.2](#a32)).

### C. Veřejná API

```mermaid
flowchart LR
    A["Veřejné API<br/>Open-Meteo, Nager.Date, Golemio"] -- "každá odpověď<br/>beze změny" --> F["Files/bronze/#lt;zdroj#gt;/#lt;název#gt;/<br/>dt=RRRR-MM-DD/"]
    F -. "dobrovolně" .-> T["Tabulka<br/>bronze_#lt;zdroj#gt;_#lt;název#gt;"]
```

Veřejná API jsou cizí služby na internetu, od kterých si program data vyžádá. Doporučený nástroj je Python notebook spouštěný z pipeline, protože upozornění na selhání posílá podle zadání pipeline. Každá odpověď se uloží beze změny do složky podle kódu zdroje, například `Files/bronze/golemio/departureboards/` (pravidlo [B1.3](standard_bronze.md#b13) ve Standardu pro bronze).

Polohy a zpoždění vozidel jde získat buď dvojicí souborů `gtfsrt_vehicle_positions` a `gtfsrt_trip_updates`, nebo dotazem `vehiclepositions`. Tým potřebuje jen jednu z těchto dvou cest. Mimořádnosti a výluky jsou v kanálech RSS v tabulce D a v dotazu `infotexts`. Tyto dva zdroje se doplňují. Co je doporučené, určuje pravidlo [A4.6](#a46).

| Kód | Co to je | Jak často | Formát | Co stáhnout aspoň |
|---|---|---|---|---|
| `openmeteo.archive` | počasí po hodinách z archivu | jednou | JSON | rozsah podle [oddílu 3.3](#33-společný-rozsah-počasí-a-svátků-pravidlo-a45) |
| `openmeteo.forecast` | počasí po hodinách za poslední dny z běžného API | denně | JSON | rozsah podle [oddílu 3.3](#33-společný-rozsah-počasí-a-svátků-pravidlo-a45) |
| `nager.holidays` | státní svátky | jednou | JSON | rozsah podle [oddílu 3.3](#33-společný-rozsah-počasí-a-svátků-pravidlo-a45) |
| `golemio.gtfsrt_vehicle_positions` | polohy vozidel, soubor GTFS Realtime | denně, nelze doplnit | protobuf | celý soubor |
| `golemio.gtfsrt_trip_updates` | zpoždění spojů, soubor GTFS Realtime | denně, nelze doplnit | protobuf | celý soubor |
| `golemio.gtfsrt_alerts` | hlášení o provozu, soubor GTFS Realtime, dobrovolný zdroj nad rámec zadání | denně, nelze doplnit | protobuf | celý soubor |
| `golemio.departureboards` | odjezdy ze zastávek | denně, nelze doplnit | JSON | odjezdy aspoň z 20 zastávek |
| `golemio.vehiclepositions` | polohy a zpoždění vozidel dotazem na API, druhá cesta k pravidlu [A4.6](#a46) | denně, nelze doplnit | JSON | všechna vozidla |
| `golemio.infotexts` | hlášení pro zastávkové tabule, doplněk ke kanálům RSS podle pravidla [A4.6](#a46) | denně, nelze doplnit | JSON | všechna platná hlášení |

### D. Otevřená data

```mermaid
flowchart LR
    G["pid.gtfs<br/>archiv ZIP"] -- "dvakrát" --> F["Files/bronze/pid/gtfs/<br/>dt=RRRR-MM-DD/<br/>celý nerozbalený archiv"]
    F -- "agency.txt" --> T1["bronze_pid_gtfs_agency"]
    F -- "routes.txt" --> T2["bronze_pid_gtfs_routes"]
    F -- "route_sub_agencies.txt" --> T3["bronze_pid_gtfs_route_sub_agencies"]
    F -- "stops.txt" --> T4["bronze_pid_gtfs_stops"]
    O["Ostatní otevřená data<br/>zastávky, RSS, městské části, ČSÚ"] --> F2["Files/bronze/#lt;zdroj#gt;/#lt;název#gt;/<br/>dt=RRRR-MM-DD/"]
```

Otevřená data jsou soubory, které poskytovatel nabízí volně ke stažení. Doporučený nástroj i způsob uložení jsou stejné jako u API.

| Kód | Co to je | Jak často | Formát | Co stáhnout aspoň |
|---|---|---|---|---|
| `pid.gtfs` | jízdní řády | dvakrát, do 7. 12. a 14. až 20. 12. | ZIP | celý archiv |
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
| Počasí: období | archiv od 28. 10. 2024 do dne stažení, potom denně až do konce výuky | Od 28. 10. 2024 jsou přepravní kontroly a od 1. 1. do 1. 8. 2026 prodeje jízdenek, které otázka dopravce č. 3 srovnává s počasím. Denní stažení pokryje dobu denního sběru. |
| Počasí: adresa | archiv na adrese `archive-api.open-meteo.com/v1/archive` s parametry `latitude`, `longitude`, `start_date`, `end_date` a `hourly`, denní stažení na adrese `api.open-meteo.com/v1/forecast` s parametry `latitude`, `longitude`, `hourly`, `past_days=7` a `forecast_days=0` | Archiv je historické počasí, na které odkazuje zadání (kapitola Datové zdroje, část C). Nejnovější dny v něm kvůli zpoždění chybí a běžné API je vrací přes `past_days`. Sedm dní pokryje zpoždění archivu i několik vynechaných běhů a `forecast_days=0` vynechá předpověď. Stejná hodina tak v bronze bude víckrát, z archivu a z běžného API i s jinými hodnotami. Kterou použít, rozhoduje silver. |
| Počasí: místo a krok | jeden bod v Praze, který si tým zvolí, hodnoty po hodinách | Hodinové počasí pro Prahu žádá zadání ve stejné části. |
| Počasí: veličiny | teplota (`temperature_2m`), srážky (`precipitation`) a kód počasí (`weather_code`) | Jsou to základní veličiny, ze kterých se pozná, jaké počasí v danou hodinu bylo. |
| Počasí: čas | UTC, tedy světový čas, který se v létě ani v zimě neposouvá. Stačí nechat parametr `timezone` na výchozí hodnotě GMT. | Při dotazu s pražským časem použila služba pro celé období posun platný v den dotazu, takže letní hodiny vyšly o hodinu vedle. V UTC tato chyba nevzniká. |
| Svátky | Česko, roky 2024 až 2027 | Otázka dopravce č. 4 srovnává se svátky i přepravní kontroly a ty začínají v říjnu 2024. Rok 2027 je potřeba, protože denní sběr běží do ledna. |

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

## 5. Vysvětlení pravidel a kde to je v zadání

U každého pravidla je jeho znění, vysvětlení a kapitola zadání nebo prezentace vyučujících, ze které vychází, s tím, co k ní přidává guilda.

### Všechny zdroje: A1.1 až A1.3

#### A1.1

**Pravidlo (Musí).** Každý zdroj se načítá tak, jak říká jeho řádek v přehledu, a nikdy častěji než jednou denně.

**Vysvětlení.** Přehled u každého zdroje říká, jak často se stahuje a kolik dat z něj musí tým mít aspoň. U databází to stojí nad tabulkou, u API a otevřených dat v jejích sloupcích. Jednou denně znamená, že se každý zdroj za den úspěšně stáhne nejvýš jednou. Běh přitom smí zdroj volat vícekrát, když ho jinak nejde stáhnout celý, například po stránkách. Po selhání se smí spustit znovu a doplní jen to, co chybí (pravidlo [B3.6](standard_bronze.md#b36) ve Standardu pro bronze). K tomuto výkladu zadání je poznámka pod tímto pravidlem. Kdo potřebuje něco udělat jinak, postupuje podle pravidla [C1.1](standard_bronze.md#c11) ve Standardu pro bronze. Doporučený nástroj závazný není, protože na volbě nástroje nezávisí nikdo další.

**Kde to je v zadání.** Strop jednou denně je v kapitole Pravidla pro šetření kapacity, část Zdroje dat. Guilda přidává, že je přehled závazný pro všechny týmy.

**Poznámka k výkladu zadání (pravidlo A1.1).** Zadání dovoluje stahovat každý zdroj nejvýš jednou denně a zakazuje průběžné stahování, včetně smyčky v notebooku, která opakovaně volá API. Guilda to chápe tak, že zakázané je stahovat totéž opakovaně v průběhu dne. Jeden denní běh, který zdroj zavolá vícekrát jen proto, aby ho stáhl celý, tedy kvůli stránkám jedné odpovědi nebo kvůli 20 zastávkám, za průběžné stahování nepovažuje. Stejně tak za ně nepovažuje zopakování běhu po selhání, které doplní jen to, co chybí.

#### A1.2

**Pravidlo (Musí).** Každý zdroj má kód z prvního sloupce přehledu a tým ho používá všude, kde zdroj pojmenovává.

**Vysvětlení.** Kód má tvar `zdroj.název`, například `fabricsql.cestujici`. Tým ho zapisuje do sloupce `_source` každého řádku, do názvu složky se staženými soubory a do logu. Od kteréhokoli řádku nebo souboru se tak dá dojít k řádku přehledu, ke kterému patří.

**Kde to je v zadání.** Sloupec `_source` předepisuje kapitola Architektura a požadované výstupy, řádek Bronze. Zadání neříká, co v něm má být, a to přidává guilda.

#### A1.3

**Pravidlo (Doporučeno).** Všechny denní zdroje týmu stahuje jeden denní běh.

**Vysvětlení.** Prezentace review 4 ho kvůli šetření kapacity doporučuje místo notebooku pro každý zdroj zvlášť. Všechna načtení jednoho běhu pak mají jedno `_run_id`.

**Kde to je v zadání.** Plánované běhy nejvýš jednou denně v čase přiděleném týmu chce kapitola Pravidla pro šetření kapacity, část Plánování a běh. Jeden běh na tým doporučuje prezentace review 4, slide 35.

### Fabric SQL: A2.1 až A2.3

#### A2.1

**Pravidlo (Musí).** Fabric SQL se načte jednou celé a tým doloží, že v bronze nic nechybí.

**Vysvětlení.** Po načtení se ke zdroji už nesmí přistupovat, takže úplnost musí jít doložit bez dalšího čtení zdroje. Tým proto u každé tabulky ověří, že počet řádků v bronze odpovídá počtu, který nástroj při načtení přečetl ze zdroje, a že se klíč neopakuje ani nechybí. Postup je v [oddíle 3.1](#31-jak-doložit-že-je-fabric-sql-načtené-celé-pravidlo-a21).

**Kde to je v zadání.** Jedno plné a ověřené načtení požaduje kapitola Datové zdroje, část A, a kapitola Pravidla pro šetření kapacity, část Zdroje dat. Guilda přidává, čím se načtení ověří.

#### A2.2

**Pravidlo (Musí).** Po ověření je čtení Fabric SQL vypnuté.

**Vysvětlení.** Položka, která z Fabric SQL čte, nemá nastavený žádný plán automatického spouštění a zdroj má v konfigurační tabulce ve sloupci `is_active` hodnotu ne. Zdroj se tak nemůže omylem načíst podruhé.

**Kde to je v zadání.** Kapitola Pravidla pro šetření kapacity ukládá v části Plánování a běh vypnout nepotřebné plány a v části Penalizace trestá opakovaný přístup k Fabric SQL srážkou bodů. Guilda přidává příznak v konfigurační tabulce.

#### A2.3

**Pravidlo (Doporučeno).** Položka, která z Fabric SQL čte, má pojistku proti druhému spuštění.

**Vysvětlení.** Notebook nebo pipeline před čtením zkontroluje, jestli bronze tabulka už existuje a má řádky, a pokud ano, skončí bez čtení zdroje. Copy job takovou kontrolu nemá a příznak v konfigurační tabulce si nepřečte, proto ho tým po ověřeném načtení spouští jen z pipeline s touto kontrolou, nebo ho odstraní.

**Kde to je v zadání.** Zadání to neřeší. Doporučuje to prezentace review 4, slide 25.

### Azure SQL: A3.1 až A3.4

#### A3.1

**Pravidlo (Musí).** Azure SQL se načte nejvýš dvakrát a pokaždé celá. Termíny obou načtení určuje rozpis guildy.

**Vysvětlení.** Vyučující 1. 12. rozhodli, že se Azure SQL nenačítá denně přírůstkem, ale nejvýš dvakrát, protože denní běhy všech týmů by stály kapacitu. Druhé načtení je ve druhé polovině prosince. Celá jsou obě načtení, protože přírůstek podle sloupce s časem by nezachytil změněné řádky, kterým se tento sloupec nezměnil. Obě načtení se přidají do stejné bronze tabulky a rozliší se podle sloupce `_snapshot_date` (pravidlo [B2.3](standard_bronze.md#b23) ve Standardu pro bronze). Úplnost každého načtení tým doloží počtem řádků podle pravidla [B6.3](standard_bronze.md#b63) ve Standardu pro bronze. Jedinečnost klíče se na rozdíl od Fabric SQL neověřuje, protože bronze přebírá i duplicity, které ve zdroji jsou.

**Kde to je v zadání.** Kapitola Datové zdroje, část B, a kapitola Pravidla pro šetření kapacity, část Zdroje dat, počítají s denním přírůstkem. Vyučující ho 1. 12. nahradili dvěma načteními (prezentace review 4, slidy 13 a 14). Druhé načtení ve druhé polovině prosince uvádí i harmonogram milníků. Guilda přidává, že obě načtení jsou celá, a rozpis.

#### A3.2

**Pravidlo (Musí).** Velké tabulky `APP_EVENT` a `TICKET_SALE` se načítají mimo výuku. Smí se načíst po částech, například po měsících, a každá část se načte jen jednou.

**Vysvětlení.** Úvodní načtení obou tabulek stálo podle zadání kolem 13 % kapacity, kterou sdílejí všechny týmy. Tým přitom smí za den spotřebovat nejvýš 5 % denní kapacity. Části dovolují rozložit načtení do víc dní, aby tým denní limit nepřekročil. Každá část je v logu samostatné načtení.

**Kde to je v zadání.** Kapitola Datové zdroje, část B, dovoluje začít menší částí dat. Denní limit týmu je v kapitole Pravidla pro šetření kapacity, část Limit spotřeby. Části a načítání mimo výuku uvádí prezentace review 4, slide 14.

#### A3.3

**Pravidlo (Musí).** Načtení Azure SQL se spouští ručně a žádnou část nenačte podruhé.

**Vysvětlení.** Položka, která z Azure SQL čte, nemá plán automatického spouštění a mezi oběma načteními má zdroj v konfigurační tabulce ve sloupci `is_active` hodnotu ne. Před čtením každé části se běh podívá do logu a část, která už v tomto načtení úspěšně proběhla, přeskočí. Přerušený běh tak jde spustit znovu, aniž by se cokoli četlo dvakrát. Kontrolu v logu umí Python notebook a pipeline. Copy job ji sám neudělá, proto ho tým spouští z pipeline s touto kontrolou.

**Kde to je v zadání.** Kapitola Pravidla pro šetření kapacity ukládá v části Plánování a běh vypnout nepotřebné plány. Guilda přidává příznak v konfigurační tabulce a kontrolu v logu.

#### A3.4

**Pravidlo (Doporučeno).** Každá část se nejdřív uloží jako soubor Parquet do Files a bronze tabulka se postaví z něj.

**Vysvětlení.** Když se tabulka poškodí nebo je potřeba změnit převod typu, postaví se znovu z uložených souborů a zdroj se už nečte (výjimka v pravidle [B3.5](standard_bronze.md#b35) ve Standardu pro bronze). U zdroje, který se smí načíst jen dvakrát, se tak oprava obejde bez dalšího načtení. Soubor se ukládá do složky podle pravidla [B1.3](standard_bronze.md#b13).

**Kde to je v zadání.** Zadání to neřeší. Doporučuje to prezentace review 4, slide 25.

### Veřejná API: A4.1 až A4.7

#### A4.1

**Pravidlo (Musí).** Z API se stahuje všechno, co přehled žádá. Neúplné stažení se zapíše do logu jako neúspěch.

**Vysvětlení.** API vrací dlouhé seznamy po částech, kterým se říká stránky. Plná stránka se proto nikdy nebere jako poslední a čte se dál, dokud nepřijde stránka neúplná. Bez této kontroly vypadají zkrácená data jako úplná: Golemio vrátí nejvýš 100 odjezdů na jedno volání a žádnou chybu přitom nehlásí. Počet stránek v jednom běhu má zároveň pevný strop, aby se při chybě nestahovalo donekonečna. Postup pro odjezdy je v [oddíle 3.2](#32-jak-stáhnout-všechny-odjezdy-z-golemia-pravidlo-a41).

**Kde to je v zadání.** Kapitola Datové zdroje, část E, chce každé stažení zapsat do logu a výpadky vykazovat jako úplnost a zakazuje nekontrolované stahování. Guilda přidává kontrolu stránek a jejich strop.

#### A4.2

**Pravidlo (Musí).** Tým dodržuje limity volání, které poskytovatel API uvádí.

**Vysvětlení.** Golemio dovoluje 20 požadavků za 8 sekund na jeden token. Open-Meteo v bezplatném přístupu dovoluje 600 požadavků za minutu, 5 000 za hodinu a 10 000 za den.

**Kde to je v zadání.** Kapitola Pravidla, tipy a zdroje, část Pravidla, bod Externí API.

#### A4.3

**Pravidlo (Musí).** Volání, které skončí chybou, se zkouší znovu, celkem nejvýš třikrát, a jen po chybě, která může sama pominout.

**Vysvětlení.** Opakuje se po přetížení služby (stav odpovědi 429), po chybě na straně služby (stavy od 500) a po výpadku sítě. Chybný dotaz nebo neplatný token (ostatní stavy od 400) se opakováním nespraví, proto se neopakují. Každé volání má mít časový limit, aby zaseknuté spojení nezdrželo celý běh. Doporučený limit je 10 sekund na spojení a 30 sekund na čtení.

**Kde to je v zadání.** Opakování po chybě požaduje kapitola Architektura a požadované výstupy, řádek Ingest. Guilda přidává, které chyby se opakují a kolikrát.

#### A4.4

**Pravidlo (Musí).** Token není v kódu, v Gitu, v adrese volání ani v logu.

**Vysvětlení.** Token je tajný klíč, kterým se tým u API prokazuje. Posílá se jen v hlavičce požadavku, což je údaj, který jde s voláním vedle adresy. Adresa volání se zapisuje do logu, hlavička ne. Token se ukládá do trezoru Azure Key Vault nebo do Fabric connection. Python notebook ho čte z Key Vault.

**Kde to je v zadání.** Kód a Git zakazuje kapitola Pravidla, tipy a zdroje, část Pravidla, bod Security, a jmenuje i obě místa pro uložení. Guilda přidává adresu volání a log.

#### A4.5

**Pravidlo (Musí).** Počasí a svátky stahuje každý tým aspoň ve společném rozsahu. Počasí se stáhne jednou z archivu a pak denně za poslední dny.

**Vysvětlení.** Otázka dopravce č. 3 srovnává prodeje jízdenek s počasím a otázka č. 4 prodeje a kontroly se svátky. Kdyby měl každý tým jiné období nebo jiné veličiny, vyšly by odpovědi každému týmu jinak. Archiv má zpoždění asi pět dní, proto se nejnovější dny berou z běžného API. Na denním stažení si tým zároveň vyzkouší přírůstkové zpracování v silver. Společný rozsah je v [oddíle 3.3](#33-společný-rozsah-počasí-a-svátků-pravidlo-a45).

**Kde to je v zadání.** Kapitola Datové zdroje, část C, chce hodinové historické i aktuální počasí pro Prahu a státní svátky ČR. Archiv jednou a pak denně a svátky i za rok 2027 doporučuje prezentace review 4, slidy 13, 14, 21 a 23. Guilda přidává období a veličiny.

#### A4.6

**Pravidlo (Doporučeno).** Polohy a zpoždění vozidel se berou ze souborů GTFS Realtime. Mimořádnosti a výluky se berou z kanálů RSS a k nim z hlášení Golemia (infotexts).

**Vysvětlení.** U poloh dovoluje zadání dvě cesty: dotaz na API Golemia, nebo stažení hotového souboru. Soubor nepotřebuje token a stáhne se celý jedním voláním, takže u něj nehrozí zkrácená odpověď. U mimořádností a výluk se obě cesty ze zadání nenahrazují, ale doplňují. Zadání chce u každé události dotčené linky i zastávky. Kanály RSS mají ve zvláštním poli linky, zastávky jen v textu. Hlášení z Golemia mají ve zvláštním poli zastávky a linky nemají. Zastávka v hlášení je ta, pro kterou text platí, a nemusí to být zastávka, které se událost týká. Zpětně stáhnout nejde ani jeden zdroj, proto je bezpečnější sbírat oba.

**Kde to je v zadání.** Obě cesty nabízí kapitola Datové zdroje, část E. U poloh chce, aby tým svou volbu zdůvodnil. U hlášení zadání oba zdroje spojuje slovem „nebo“. Guilda doporučuje oba, protože každý nese jinou část toho, co zadání chce v silver.

#### A4.7

**Pravidlo (Doporučeno).** Zastávky pro odjezdy se vybírají podle počtu kontrol a stížností.

**Vysvětlení.** Otázka dopravce č. 1 se ptá, na kterých linkách a zastávkách se nejčastěji jezdí načerno, a otázka č. 9, jestli stížnosti na zpoždění odpovídají skutečným zpožděním na daných linkách. Odjezdy se proto vyplatí sbírat tam, kde je nejvíc kontrol a stížností, a doplnit je o velké přestupní stanice. Tabulka `bronze_prepravni_kontrola` má zastávku ve sloupci `STATION_STOP_NAME`, tabulka `bronze_podnet_cestujiciho` má linku ve sloupci `LINE_ID`. Které zastávky to budou, si určí a zdůvodní každý tým sám.

**Kde to je v zadání.** Kapitola Datové zdroje, část E, chce odjezdy aspoň z 20 zastávek a zdůvodnění výběru.

### Otevřená data: A5.1 a A5.2

#### A5.1

**Pravidlo (Musí).** Archiv jízdních řádů GTFS se stáhne přesně dvakrát, poprvé do 7. 12. 2026 a podruhé mezi 14. a 20. 12. 2026. Ukládá se celý a nerozbalený.

**Vysvětlení.** Archiv vychází každý den znovu a převod jeho největších souborů do tabulek stojí hodně kapacity, proto vyučující určili dvě stažení. Druhé zachytí změnu jízdních řádů kolem 13. 12., takže silver uvidí skutečné změny linek a zastávek. Oba běhy tým spustí ručně a mimo výuku, položka nemá plán. Do tabulek jdou soubory podle pravidla [B3.4](standard_bronze.md#b34) ve Standardu pro bronze a řádky z obou stažení se v nich rozliší podle sloupce `_snapshot_date` (pravidlo [B2.3](standard_bronze.md#b23)). Archiv se ukládá celý, protože stažený soubor se podle pravidla [B3.3](standard_bronze.md#b33) nemění a ostatní soubory z něj jdou kdykoli načíst bez nového stažení.

**Kde to je v zadání.** Kapitola Datové zdroje, část D, chce denní snímky. Vyučující je 1. 12. nahradili dvěma staženími (prezentace review 4, slidy 19 a 20). Guilda přidává, že se ukládá celý nerozbalený archiv.

#### A5.2

**Pravidlo (Musí).** Tým uvede v README licenci každého externího zdroje a odkaz na ni.

**Vysvětlení.** Licence jsou podmínky, za kterých poskytovatel dovoluje data používat. Aby je nehledal každý tým zvlášť, je společná tabulka licencí s odkazy v [oddíle 3.4](#34-licence-externích-zdrojů-pravidlo-a52).

**Kde to je v zadání.** Kapitola Pravidla, tipy a zdroje, část Pravidla, bod Licence.
