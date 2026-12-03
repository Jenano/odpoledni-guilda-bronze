# Guilda Bronze: standard pro bronze

_Standard guildy Bronze, verze 2.1, 2. 12. 2026._

Tento dokument je standard guildy Bronze a platí pro všechny týmy. Říká, jak mají data v bronze vypadat: jak se jmenují tabulky a soubory, které sloupce musí mít každá tabulka, co se s daty smí a nesmí dělat a co se o každém načtení zapisuje. Bronze je první vrstva dat v lakehouse, tedy v úložišti týmu ve Fabricu. Které zdroje se do ní načítají a jak často, říká druhý dokument, [Přehled zdrojů](prehled_zdroju.md).

Zadáním se v celém dokumentu myslí Zadání semestrálního projektu ve verzi 4.

## 1. Pravidla

Pravidlo úrovně **Musí** platí pro každý tým. Od pravidla úrovně **Doporučeno** se tým smí odchýlit, když to zdůvodní v README, tedy v popisném souboru svého repozitáře. Tabulka uvádí jen znění pravidel. Číslo pravidla je odkaz na jeho vysvětlení v [oddíle 4](#4-vysvětlení-pravidel-a-kde-to-je-v-zadání), kde je i kapitola zadání, ze které pravidlo vychází, a co k ní přidává guilda. Pravidlo [C1.1](#c11) vychází z prezentace Guildy a squady, pravidlo [B3.4](#b34) zčásti z její verze review 4 z 1. 12. 2026.

| Č. | Pravidlo | Úroveň |
|---|---|---|
| | **Názvy** | |
| [B1.1](#b11) | Tabulka načtená z databáze se jmenuje `bronze_` a za ním název zdrojové tabulky malými písmeny. | Musí |
| [B1.2](#b12) | Log se jmenuje `meta_ingest_log` a konfigurační tabulka `meta_ingest_config`. | Musí |
| [B1.3](#b13) | Stažený soubor se ukládá do složky `Files/bronze/<zdroj>/<název>/dt=RRRR-MM-DD/` a jeho název začíná označením běhu. | Musí |
| | **Technické sloupce** | |
| [B2.1](#b21) | Každá bronze tabulka má sloupce `_source`, `_ingested_at` a `_run_id` a má je vyplněné v každém řádku. | Musí |
| [B2.2](#b22) | Časy v technických sloupcích a v logu jsou v UTC. | Musí |
| [B2.3](#b23) | Bronze tabulka, do které se načítá víc než jednou, má navíc sloupec `_snapshot_date` vyplněný v každém řádku. | Musí |
| | **Podoba dat** | |
| [B3.1](#b31) | Bronze tabulka je přesná kopie zdrojové tabulky: má všechny její řádky, všechny sloupce a stejné názvy sloupců. | Musí |
| [B3.2](#b32) | Datový typ sloupce se smí změnit jen tak, aby se žádná hodnota neztratila. Když to nejde, uloží se hodnota jako text. | Musí |
| [B3.3](#b33) | Odpověď API a stažený soubor se ukládají celé a beze změny, a to dřív, než se s nimi cokoli dalšího dělá. | Musí |
| [B3.4](#b34) | U dat z API a ze souborů končí bronze uloženým souborem. Tabulky z něj musí mít jen jízdní řády GTFS, a to ze souborů `agency.txt`, `routes.txt`, `route_sub_agencies.txt` a `stops.txt`. U ostatních zdrojů je tabulka dobrovolná. | Musí |
| [B3.5](#b35) | Do bronze se jen přidává. Nic se v ní nepřepisuje a do obhajoby 12. 1. 2027 se z ní nic nemaže. | Musí |
| [B3.6](#b36) | Když se běh týž den spustí znovu, doplní jen to, co chybí. | Musí |
| | **Změna struktury zdroje** | |
| [B4.1](#b41) | Před načtením tabulky tým porovná sloupce zdroje se sloupci bronze tabulky a výsledek zapíše do logu. | Musí |
| [B4.2](#b42) | Nový sloupec se do bronze přidá, zmizelý sloupec v ní zůstane a změna typu načtení tabulky zastaví. | Musí |
| | **Konfigurace** | |
| [B5.1](#b51) | Tým má jednu konfigurační tabulku `meta_ingest_config` s jedním řádkem na každý zdroj, který načítá. Co se načítá, je zapsané v ní, a ne v kódu. | Musí |
| | **Log** | |
| [B6.1](#b61) | Tým má jeden log `meta_ingest_log` a každé načtení v něm má jeden řádek. | Musí |
| [B6.2](#b62) | Výsledek načtení má v logu jen dvě možné hodnoty, `SUCCEEDED` a `FAILED`. | Musí |
| [B6.3](#b63) | Po načtení tabulky se počet řádků zapsaných do bronze porovná s počtem řádků přečtených ze zdroje. | Musí |
| | **Provoz** | |
| [B7.1](#b71) | Běh, ve kterém některé načtení selhalo, skončí jako celek chybou. | Musí |
| [B7.2](#b72) | Tabulky, do kterých se přidává každý den, například log a tabulky z denních stažení, se pravidelně slučují do větších souborů. Doporučený interval je jednou týdně. Na tabulky Fabric SQL, Azure SQL a GTFS se VACUUM nespouští. | Musí |
| | **Odchylky a starší data** | |
| [C1.1](#c11) | Tým, který se odchýlí od pravidla úrovně Musí, to zapíše do README. | Musí |
| [C1.2](#c12) | Data načtená před vydáním standardu platí. Tým je jednou uvede do podoby podle standardu. | Musí |

## 2. Podrobnosti k pravidlům

### 2.1 Technické sloupce (pravidla B2.1 a B2.3)

Tabulka říká, co má být v technických sloupcích bronze tabulek.

| Sloupec | Co v něm je | Typ |
|---|---|---|
| `_source` | Kód zdroje z Přehledu zdrojů, například `fabricsql.cestujici`. | text |
| `_ingested_at` | Okamžik, kdy běh data ze zdroje přečetl. | čas v UTC, doporučený typ je `timestamp` |
| `_run_id` | Označení běhu. Všechny řádky a soubory z jednoho běhu ho mají stejné a stejná hodnota je i v logu. Smí obsahovat jen písmena, číslice, pomlčku a podtržítko, protože je součástí názvů souborů. Doporučené je jedno UUID vytvořené na začátku běhu a předané všem jeho krokům (prezentace review 4, slide 23). | text |
| `_snapshot_date` | Den stažení podle pražského kalendáře, stejný jako ve složce `dt=`. Jen u tabulek podle pravidla [B2.3](#b23). | datum, doporučený typ je `date` |

Sloupec `_observed_at` (kdy API data vrátilo), který prezentace review 4 uvádí u dat z API, standard zatím nevyžaduje. Rozhodne se o něm s pravidly pro Golemio.

### 2.2 Datové typy (pravidlo B3.2)

Tabulka říká, jaký typ dostane sloupec v bronze podle svého typu ve zdroji. Převod, který v tabulce není, tým zapíše do README.

| Typ ve zdroji | Typ v bronze | Poznámka |
|---|---|---|
| `time`, tedy samotný čas dne | text ve tvaru `HH:MM:SS` | Delta tabulka typ pro samotný čas nemá. |
| `datetime2` a `datetime`, tedy datum s časem | `timestamp` | Delta tabulka drží čas na šest desetinných míst. Pokud má zdroj sedmé místo, ztratí se, a je to jediná povolená ztráta. Typ `timestamp_ntz`, tedy čas bez časového pásma, se nepoužívá, protože není mezi typy, které SQL analytics endpoint podle dokumentace Microsoftu zobrazuje. |
| čísla, texty a `date` | stejný typ jako ve zdroji | Převod je beze ztráty. |

### 2.3 Změna struktury zdroje (pravidlo B4.2)

Tabulka říká, co tým udělá, když kontrola podle pravidla [B4.1](#b41) najde změnu, a co se zapíše do sloupce `schema_change` v logu.

| Co se ve zdroji stalo | Co se udělá | Záznam v logu |
|---|---|---|
| Nic se nezměnilo. | Tabulka se načte jako obvykle. | `none` |
| Přibyl sloupec. | Sloupec se přidá do bronze a starší řádky ho mají prázdný. Python notebook to udělá zápisem s `schema_mode="merge"` a běh pokračuje. Nástroj, který sloupec přidat neumí, tabulku v tom běhu nenačte, aby se hodnoty nového sloupce neztratily, a tým sloupec doplní před dalším během. | `added`, při nenačtení stav `FAILED` |
| Sloupec zmizel. | Sloupec v bronze zůstává a nové řádky ho mají prázdný. Načítání pokračuje. Copy job s nastaveným mapováním sloupců se podle dokumentace Microsoftu v tomto případě zastaví, dokud tým mapování neupraví. | `removed` |
| Změnil se typ sloupce. | Tabulka se nenačte. Jak dál, rozhodne tým a zapíše to jako odchylku podle pravidla [C1.1](#c11). | `type`, stav `FAILED` |

Když se změní víc věcí najednou, zapíšou se do logu všechny. Přejmenování sloupce se projeví jako jeden zmizelý a jeden nový sloupec.

### 2.4 Sloupce konfigurační tabulky (pravidlo B5.1)

Že má být konfigurace zdrojů v tabulce, požaduje zadání. Její sloupce zadání neurčuje, určuje je guilda. Tabulka `meta_ingest_config` má aspoň tyto sloupce.

| Sloupec | Co v něm je |
|---|---|
| `source_code` | Kód zdroje z Přehledu zdrojů. V tabulce se neopakuje. |
| `source_location` | Odkud se čte: schéma a tabulka, nebo adresa bez tajemství. |
| `read_scope` | Kolik se čte. Hodnota `once` znamená vše a jen jednou, `incremental` přírůstek, `snapshot` celý aktuální stav a `range` zadané období. |
| `watermark_column` | Sloupec, podle kterého se při přírůstku poznají nové řádky. U ostatních zdrojů je prázdný. |
| `key_columns` | Klíč ve zdroji. U souborů je prázdný. |
| `target` | Kam se ukládá: název bronze tabulky, nebo složka. |
| `frequency` | Jak často se čte: `once`, `daily`, `weekly`, nebo `manual`. Hodnota `manual` znamená ruční spuštění v termínech podle Přehledu zdrojů, například u Azure SQL a GTFS. |
| `is_active` | Říká, jestli se má zdroj načítat. |
| `params` | Ostatní nastavení zdroje ve formátu JSON, například seznam zastávek. Tajemství se uvádí jen názvem, nikdy hodnotou. |

### 2.5 Sloupce logu (pravidlo B6.1)

Zadání chce v logu čas, počet řádků a výsledek každého načtení. Ostatní sloupce určuje guilda. Tabulka `meta_ingest_log` má aspoň tyto sloupce. Poslední sloupec tabulky říká, u kterých načtení musí být vyplněné.

| Sloupec | Co v něm je | Kde je povinný |
|---|---|---|
| `run_id` | Označení běhu, stejné jako `_run_id` v datech. | vždy |
| `batch_date` | Pražský kalendářní den, ve kterém běh začal. | vždy |
| `source_code` | Kód zdroje z Přehledu zdrojů. | vždy |
| `request` | Co se četlo: název tabulky, nebo adresa volání bez tajemství. | vždy |
| `started_at`, `finished_at` | Začátek a konec načtení v UTC. | vždy |
| `status` | Výsledek načtení, `SUCCEEDED`, nebo `FAILED`. | vždy |
| `attempt` | Kolikátý pokus o načtení to byl. První pokus má číslo 1. | vždy |
| `error_message` | Popis chyby. U úspěšného načtení je prázdný. | vždy |
| `rows_in` | Počet záznamů přečtených ze zdroje. | všude, kde ho jde zjistit |
| `rows_out` | Počet řádků zapsaných do bronze tabulky. | u tabulek |
| `schema_change` | Výsledek kontroly struktury podle [oddílu 2.3](#23-změna-struktury-zdroje-pravidlo-b42). | u tabulek |
| `bytes`, `sha256` | Velikost souboru a otisk jeho obsahu, obojí před zabalením gzipem. Podle otisku se pozná, že se soubor od stažení nezměnil. | u souborů |
| `file_path` | Cesta k uloženému souboru. | u souborů |

Názvy společných sloupců a obě hodnoty výsledku jsou převzaté z logu `ops_run_log` v šabloně guildy Git, CI/CD a governance, aby oba logy v lakehouse používaly stejné názvy.

### 2.6 Starší data (pravidlo C1.2)

Tým má dvě možnosti, jak starší data uvést do podoby podle standardu:

1. Data, která lze stáhnout znovu a je to dovolené, načte tým nově už podle standardu.
2. Data, která znovu stáhnout nelze nebo to není dovolené, tým převede. Patří sem Fabric SQL, kterou zadání dovoluje načíst jen jednou. Tabulkám doplní technické sloupce podle pravidel [B2.1](#b21) a [B2.3](#b23), soubory přesune do složek podle pravidla [B1.3](#b13) a log s konfigurací pojmenuje podle pravidla [B1.2](#b12).

Při převodu patří do `_ingested_at` čas původního načtení, pokud ho tým má zaznamenaný. Jako `_run_id` tým použije označení původního běhu, pokud ho dohledá. Jinak si označení zvolí a zapíše ho do README i do logu. Kterou cestou šel a co převedl, popíše tým v README.

## 3. Pojmy

| Pojem | Význam |
|---|---|
| **Technický sloupec** | Sloupec, který nepochází ze zdroje. Přidává ho načítání a říká, odkud a kdy řádek přišel. |
| **Copy job, pipeline, Python notebook** | Tři nástroje, které zadání pro načítání povoluje. Copy job kopíruje tabulky bez psaní kódu. Pipeline spouští kroky za sebou a jedním z nich může být aktivita Copy, která také kopíruje data. Notebook je vlastní kód v Pythonu bez Sparku, protože Spark zadání zakazuje. |
| **Mapování sloupců** | Nastavení, které říká, který sloupec zdroje jde do kterého sloupce cíle a s jakým typem. |
| **`timestamp`** | Typ Delta tabulky pro datum s časem. |
| **Přírůstek** | Čtení jen těch řádků, které od minulého běhu přibyly nebo se změnily. |
| **Gzip** | Zabalení souboru beze ztráty. Po rozbalení je obsah stejný jako před zabalením. |
| **SQL analytics endpoint** | Část lakehouse, přes kterou se nad tabulkami píšou dotazy v SQL. |
| **VACUUM** | Údržba tabulky, která z disku odstraní soubory, které k tabulce už nepatří. |
| **Time travel** | Návrat Delta tabulky do některé z jejích předchozích verzí. Funguje, dokud VACUUM nesmaže soubory, které k té verzi patří. |

## 4. Vysvětlení pravidel a kde to je v zadání

U každého pravidla je jeho znění, vysvětlení a kapitola zadání nebo prezentace vyučujících, ze které vychází, s tím, co k ní přidává guilda.

### Názvy: B1.1 až B1.3

#### B1.1

**Pravidlo (Musí).** Tabulka načtená z databáze se jmenuje `bronze_` a za ním název zdrojové tabulky malými písmeny.

**Vysvětlení.** Zdrojová tabulka `PREPRAVNI_KONTROLA` je v bronze `bronze_prepravni_kontrola`. Z jedné zdrojové tabulky vzniká jedna bronze tabulka, nic se neslučuje ani nedělí. Tabulky rozložené ze souborů se jmenují podle pravidla [B3.4](#b34). Prefix je potřeba, protože bronze i silver leží v jednom lakehouse a vrstva se pozná jen podle něj.

**Kde to je v zadání.** Zadání názvy tabulek neurčuje, pravidlo přidává guilda.

#### B1.2

**Pravidlo (Musí).** Log se jmenuje `meta_ingest_log` a konfigurační tabulka `meta_ingest_config`.

**Vysvětlení.** Log je tabulka, do které se zapisuje, co se kdy načetlo a jak to dopadlo. Konfigurační tabulka je seznam zdrojů, které má tým načítat. Obě mají vlastní prefix, aby prefix `bronze_` nesly jen tabulky s daty ze zdrojů. **Otevřený bod:** guilda Git, CI/CD a governance má pro technické tabulky jako návrh prefix `log_` a její kontrola názvů `meta_` nezná. Guildy se domluví na jednom z nich, do té doby platí `meta_`.

**Kde to je v zadání.** Logování běhů a konfiguraci zdrojů v tabulce požaduje kapitola Architektura a požadované výstupy, řádek Ingest. Prefix `meta_` pro technické tabulky odpolední skupiny uvádí prezentace Guildy a squady, review 4, slide 10. Guilda přidává názvy obou tabulek.

#### B1.3

**Pravidlo (Musí).** Stažený soubor se ukládá do složky `Files/bronze/<zdroj>/<název>/dt=RRRR-MM-DD/` a jeho název začíná označením běhu.

**Vysvětlení.** Části `<zdroj>` a `<název>` jsou kód zdroje z Přehledu zdrojů, jen s lomítkem místo tečky. Část `dt` je den, kdy běh soubor stáhl. Odjezdy z 23. 11. 2026 tak leží ve složce `Files/bronze/golemio/departureboards/dt=2026-11-23/`. Označení běhu je stejná hodnota jako ve sloupci `_run_id`. Uložený soubor se už nikdy nepřepisuje ani nepřejmenovává.

**Kde to je v zadání.** Odpovědi API uložené jako soubory požaduje kapitola Architektura a požadované výstupy, řádek Bronze. Guilda přidává, kam se ukládají a jak se jmenují.

### Technické sloupce: B2.1 až B2.3

#### B2.1

**Pravidlo (Musí).** Každá bronze tabulka má sloupce `_source`, `_ingested_at` a `_run_id` a má je vyplněné v každém řádku.

**Vysvětlení.** Tyto technické sloupce nepocházejí ze zdroje, přidává je načítání. Říkají, odkud řádek je, kdy ho běh ze zdroje přečetl a který běh ho zapsal. Co přesně v nich má být, je v [oddíle 2.1](#21-technické-sloupce-pravidla-b21-a-b23). Kdo má v tabulkách starší sloupec `_loaded_at`, nahradí ho sloupcem `_ingested_at`.

**Kde to je v zadání.** Tyto tři sloupce předepisuje kapitola Architektura a požadované výstupy, řádek Bronze. Guilda přidává jejich obsah a typ.

#### B2.2

**Pravidlo (Musí).** Časy v technických sloupcích a v logu jsou v UTC.

**Vysvětlení.** UTC je světový čas, který nemá letní a zimní čas. Pořadí běhů je v něm proto vždy jednoznačné, kdežto v místním čase se při podzimní změně času jedna hodina opakuje. Den ve složce `dt=`, ve sloupci `_snapshot_date` a v logu se naopak počítá podle pražského kalendáře, aby běh krátce po půlnoci patřil ke dni, kdy opravdu běžel.

**Kde to je v zadání.** Zadání to neřeší, pravidlo přidává guilda.

#### B2.3

**Pravidlo (Musí).** Bronze tabulka, do které se načítá víc než jednou, má navíc sloupec `_snapshot_date` vyplněný v každém řádku.

**Vysvětlení.** Sloupec nese den stažení podle pražského kalendáře, stejný jako ve složce `dt=`. Silver podle něj pozná, ze kterého stažení řádek je, a vybere novější verzi. Týká se to tabulek Azure SQL, tabulek GTFS a tabulek z denních stažení. Tabulky Fabric SQL, která se načítá jednou, ho nepotřebují. Copy job ho doplní jako vlastní pevnou hodnotu (audit columns), kterou tým nastaví před ručním spuštěním.

**Kde to je v zadání.** Zadání ho nežádá. Uvádí ho prezentace Guildy a squady, review 4, slide 9, a u GTFS slide 20. Guilda přidává, u kterých tabulek je povinný a že jde o pražský den.

### Podoba dat: B3.1 až B3.6

#### B3.1

**Pravidlo (Musí).** Bronze tabulka je přesná kopie zdrojové tabulky: má všechny její řádky, všechny sloupce a stejné názvy sloupců.

**Vysvětlení.** V bronze se nic nefiltruje, nečistí ani neopravuje, a to ani zjevné chyby. Co by se tady ztratilo nebo změnilo, už nikdo nedoplní. Opravy patří až do silver.

**Kde to je v zadání.** Věrnou kopii zdroje požaduje kapitola Rozsah, řádek Bronze, a kapitola Architektura a požadované výstupy, řádek Bronze.

#### B3.2

**Pravidlo (Musí).** Datový typ sloupce se smí změnit jen tak, aby se žádná hodnota neztratila. Když to nejde, uloží se hodnota jako text.

**Vysvětlení.** Příkladem je typ `time`, tedy samotný čas dne. Delta tabulka ho neumí, a proto je takový sloupec v bronze uložený jako text. Žádný sloupec se kvůli typu nevynechává. Přehled převodů a jedinou povolenou ztrátu popisuje [oddíl 2.2](#22-datové-typy-pravidlo-b32).

**Kde to je v zadání.** Zadání to neřeší. Pravidlo přidává guilda, protože guilda Silver žádá, aby v bronze nebyl převod, který ztrácí informaci.

#### B3.3

**Pravidlo (Musí).** Odpověď API a stažený soubor se ukládají celé a beze změny, a to dřív, než se s nimi cokoli dalšího dělá.

**Vysvětlení.** Jedna odpověď se ukládá jako jeden soubor. Jeho obsah se nemění, smí se jen zabalit gzipem. Z uložené odpovědi jde všechno ostatní kdykoli spočítat znovu, aniž by se API volalo podruhé.

**Kde to je v zadání.** Ukládat surové odpovědi požaduje kapitola Architektura a požadované výstupy, řádek Bronze, a kapitola Pravidla pro šetření kapacity, část Zdroje dat. Guilda přidává, že jedna odpověď je jeden soubor a že se ukládá před zpracováním.

#### B3.4

**Pravidlo (Musí).** U dat z API a ze souborů končí bronze uloženým souborem. Tabulky z něj musí mít jen jízdní řády GTFS, a to ze souborů `agency.txt`, `routes.txt`, `route_sub_agencies.txt` a `stops.txt`. U ostatních zdrojů je tabulka dobrovolná.

**Vysvětlení.** Tabulky GTFS se jmenují `bronze_pid_gtfs_agency`, `bronze_pid_gtfs_routes`, `bronze_pid_gtfs_route_sub_agencies` a `bronze_pid_gtfs_stops`. Ostatní soubory GTFS, například `stop_times.txt` a `trips.txt`, zůstávají jen v uloženém archivu, odkud jde tabulku kdykoli doplnit bez nového stažení. Když tým data z takového souboru potřebuje v silver, například z `trips.txt` nebo `stop_times.txt`, čte je v silver přímo z uloženého souboru, nebo si z něj napřed udělá dobrovolnou bronze tabulku. Obojí je v pořádku a bronze žádnou další tabulku nevyžaduje. Dobrovolnou tabulku pojmenuje tým `bronze_<zdroj>_<název>`. Každá tabulka ze souboru má jeden řádek na každou položku, technické sloupce podle pravidla [B2.1](#b21) a nic v ní nevynechává ani neopravuje.

**Kde to je v zadání.** Kapitola Datové zdroje, část E, uvádí tabulky z denního sběru ve sloupci Výstup v silver. Soubory `agency.txt`, `routes.txt` a `stops.txt` doporučuje prezentace Guildy a squady, review 4, slide 20. Soubor `route_sub_agencies.txt` s vazbou linek na dopravce jmenuje kapitola Datové zdroje, část D, a potřebuje ho guilda Silver.

#### B3.5

**Pravidlo (Musí).** Do bronze se jen přidává. Nic se v ní nepřepisuje a do obhajoby 12. 1. 2027 se z ní nic nemaže.

**Vysvětlení.** Pravidlo platí pro řádky tabulek, pro stažené soubory i pro log. Nemažou se ani řádky, které mezitím ze zdroje zmizely. Jen tak jde silver kdykoli celý spočítat znovu. Výjimky jsou dvě: tabulka postavená z uložených souborů podle pravidla [B3.4](#b34) nebo podle pravidla [A3.4](prehled_zdroju.md#a34) v Přehledu zdrojů, která se smí postavit znovu ze všech uložených souborů, a jednorázový převod starších dat podle pravidla [C1.2](#c12). Řádky postavené znovu mají technické sloupce z běhu, který soubor uložil, jinak by se ztratilo, kdy byla data stažená. Sloučení souborů podle pravidla [B7.2](#b72) výjimkou není, protože obsah tabulky nemění.

**Kde to je v zadání.** Bronze, do které se jen přidává, požaduje kapitola Rozsah, řádek Bronze. Kapitola Pravidla, tipy a zdroje k tomu v části Tipy dodává, že silver má jít kdykoli celý přepočítat. Guilda přidává, že se do obhajoby nic nemaže a že v bronze zůstávají i řádky, které ze zdroje zmizely.

#### B3.6

**Pravidlo (Musí).** Když se běh týž den spustí znovu, doplní jen to, co chybí.

**Vysvětlení.** Co je za ten den už úspěšně načtené, se podruhé nenačítá, a co chybí, se doplní. Které načtení bylo úspěšné, pozná běh z logu. Po selhání se tak dá běh spustit znovu, aniž by cokoli stáhl dvakrát.

**Kde to je v zadání.** Opakovaný běh bez duplicit požaduje kapitola Data availability, accessibility a usage, řádek Dostupnost. Guilda přidává, že opakovaný běh doplní jen to, co chybí.

### Změna struktury zdroje: B4.1 a B4.2

#### B4.1

**Pravidlo (Musí).** Před načtením tabulky tým porovná sloupce zdroje se sloupci bronze tabulky a výsledek zapíše do logu.

**Vysvětlení.** Zdroj může časem získat nový sloupec, o některý přijít nebo mu změnit typ. Copy job podle dokumentace Microsoftu nový sloupec zdroje nepřenese a běh přitom skončí úspěchem. Dokumentace to popisuje u režimu CDC, ve kterém databáze sama hlásí změny, pro čtení podle sloupce s časem chování neuvádí. Bez vlastní kontroly by se tedy změna ztratila a nikdo by se o ní nedozvěděl.

**Kde to je v zadání.** Kapitola Architektura a požadované výstupy, řádek Bronze, chce změnu struktury zachytit, ne ztratit. Guilda přidává, kdy se změna zjišťuje a kam se zapisuje.

#### B4.2

**Pravidlo (Musí).** Nový sloupec se do bronze přidá, zmizelý sloupec v ní zůstane a změna typu načtení tabulky zastaví.

**Vysvětlení.** Přidáním sloupce se nic neztratí a ponecháním zmizelého sloupce zůstanou zachované starší hodnoty. Python notebook přidá nový sloupec sám, když zapisuje přes `write_deltalake` s `schema_mode="merge"`, a běh kvůli němu nespadne. Změna typu se naopak nedá provést bez rizika, že se hodnoty zkreslí, proto o ní rozhoduje tým. Postup pro každý případ je v [oddíle 2.3](#23-změna-struktury-zdroje-pravidlo-b42).

**Kde to je v zadání.** Vychází ze stejného řádku zadání jako pravidlo [B4.1](#b41). Zápis se `schema_mode="merge"`, aby běh kvůli novému sloupci nespadl, doporučuje prezentace Guildy a squady, review 4, slide 23. Guilda přidává postup pro jednotlivé změny.

### Konfigurace: B5.1

#### B5.1

**Pravidlo (Musí).** Tým má jednu konfigurační tabulku `meta_ingest_config` s jedním řádkem na každý zdroj, který načítá. Co se načítá, je zapsané v ní, a ne v kódu.

**Vysvětlení.** Přidat nebo vypnout zdroj pak znamená změnit jeden řádek tabulky, a ne kód. Řádky tabulky vznikají ze souboru uloženého v repozitáři, aby byla každá změna vidět v Gitu. Copy job si seznam tabulek z konfigurační tabulky číst neumí, má ho ve vlastním nastavení. Tým, který ho používá, hlídá, že se obojí shoduje. Sloupce tabulky jsou v [oddíle 2.4](#24-sloupce-konfigurační-tabulky-pravidlo-b51).

**Kde to je v zadání.** Konfiguraci zdrojů v tabulce požaduje kapitola Architektura a požadované výstupy, řádek Ingest. Guilda přidává název tabulky a její sloupce.

### Log: B6.1 až B6.3

#### B6.1

**Pravidlo (Musí).** Tým má jeden log `meta_ingest_log` a každé načtení v něm má jeden řádek.

**Vysvětlení.** Načtením se myslí nejmenší kus práce, který může sám uspět nebo selhat: jedna tabulka v jednom běhu, jedno volání API nebo jeden stažený soubor. Řádek se zapisuje až po skončení načtení a pak se už nemění. Copy job do logu sám nezapisuje, řádek za něj doplní pipeline, která ho spouští, nebo notebook. Sloupce logu jsou v [oddíle 2.5](#25-sloupce-logu-pravidlo-b61).

**Kde to je v zadání.** Zapsat každé stažení do logu požaduje kapitola Datové zdroje, část E. Tabulku běhů s časem, počtem řádků a výsledkem požaduje kapitola Data availability, accessibility a usage, řádek Dostupnost. Guilda přidává název a sloupce.

#### B6.2

**Pravidlo (Musí).** Výsledek načtení má v logu jen dvě možné hodnoty, `SUCCEEDED` a `FAILED`.

**Vysvětlení.** Úspěch znamená, že načtení proběhlo celé. U volání API k tomu patří, že služba odpověděla stavem 200 a že odpověď jde přečíst v očekávaném formátu, například jako platný JSON nebo XML. Všechno ostatní je neúspěch, i stažení, které skončilo dřív, než získalo všechna data. Platná odpověď bez jediného záznamu je úspěch, protože prázdná odpověď není chyba. Z těchto dvou hodnot se počítá úplnost sběru.

**Kde to je v zadání.** Úplnost jako podíl úspěšných stažení za den zavádí kapitola Datové zdroje, část E. Guilda přidává, co je úspěch a co neúspěch.

#### B6.3

**Pravidlo (Musí).** Po načtení tabulky se počet řádků zapsaných do bronze porovná s počtem řádků přečtených ze zdroje.

**Vysvětlení.** Oba počty se zapisují do logu. Počet zapsaných řádků se spočítá v bronze tabulce podle hodnoty `_run_id`. Když se počty liší, je načtení `FAILED`. Počet přečtených řádků ukazuje nástroj sám: aktivita Copy ho vrací ve svém výstupu a Copy job ho uvádí v přehledu běhů. Z přehledu běhů ho tým do logu přepíše, protože jak ho převzít automaticky, dokumentace nepopisuje. Další dotaz na zdroj proto není potřeba.

**Kde to je v zadání.** Tabulku běhů s počtem řádků požaduje kapitola Data availability, accessibility a usage, řádek Dostupnost. Guilda přidává porovnání obou počtů.

### Provoz: B7.1 a B7.2

#### B7.1

**Pravidlo (Musí).** Běh, ve kterém některé načtení selhalo, skončí jako celek chybou.

**Vysvětlení.** Upozornění na selhání posílá podle zadání pipeline. Ta selhání pozná jen podle toho, že její krok skončil chybou. Běh, který by chybu jen zapsal do logu a skončil úspěchem, by žádné upozornění nevyvolal.

**Kde to je v zadání.** Kapitola Pravidla pro šetření kapacity, část Plánování a běh, říká, že upozornění na selhání posílá pipeline. Guilda přidává, že běh s neúspěšným načtením skončí chybou jako celek.

#### B7.2

**Pravidlo (Musí).** Tabulky, do kterých se přidává každý den, například log a tabulky z denních stažení, se pravidelně slučují do větších souborů. Doporučený interval je jednou týdně. Na tabulky Fabric SQL, Azure SQL a GTFS se VACUUM nespouští.

**Vysvětlení.** Každé přidání řádků vytvoří v tabulce nový malý soubor a mnoho malých souborů čtení zpomaluje. Sloučení obsah tabulky nemění a dělá se v Python notebooku, například knihovnou `deltalake`. Jiný interval tým zdůvodní v README. Staré soubory, které po sloučení zbudou, se u denních tabulek smí odstranit operací VACUUM nejdřív po sedmi dnech. Data Fabric SQL, Azure SQL a GTFS už znovu stáhnout nejde a po chybném zápisu se jejich tabulka vrátí do předchozí verze přes time travel. VACUUM by staré verze smazal.

**Kde to je v zadání.** Pravidelnou údržbu Delta tabulek v Python notebooku požaduje kapitola Datové zdroje, část E, řádek Uložení. Lhůtu sedmi dnů uvádí prezentace review 4, slide 16. Nespouštět VACUUM u dat, která už znovu nenačtete, doporučuje slide 25. Guilda přidává doporučený interval.

### Odchylky a starší data: C1.1 a C1.2

#### C1.1

**Pravidlo (Musí).** Tým, který se odchýlí od pravidla úrovně Musí, to zapíše do README.

**Vysvětlení.** V README je k tomu oddíl „Odchylky od standardu Bronze“. U každé odchylky uvádí číslo pravidla, co tým dělá jinak, proč a kdo z guildy to schválil.

**Kde to je v zadání.** Prezentace Guildy a squady říká, že odchylka je možná jen se souhlasem guildy a musí být zdokumentovaná. Guilda přidává, kde a jak se zapisuje.

#### C1.2

**Pravidlo (Musí).** Data načtená před vydáním standardu platí. Tým je jednou uvede do podoby podle standardu.

**Vysvětlení.** Den sběru už nejde stáhnout znovu, a proto starší data nesmí propadnout jen kvůli tomu, že mají jiné názvy nebo jim chybí sloupce. Při převodu se smí v bronze výjimečně přepisovat. Původní podobu tým smaže až po kontrole, že se nic neztratilo. Postup je v [oddíle 2.6](#26-starší-data-pravidlo-c12).

**Kde to je v zadání.** Zadání to neřeší, pravidlo přidává guilda.
