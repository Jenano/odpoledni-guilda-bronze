# Standard guildy Bronze

Společná pravidla guildy Bronze pro semestrální projekt předmětu 4IT433 Data Engineering.

> [!IMPORTANT]
> Verze 2.1, 2. 12. 2026. Verze 1.0, 1.1 a 2.0 jsou NEPLATNÉ, platí jen tato verze. Proti verzi 2.0 se změnilo jen uspořádání dokumentů, pravidla jsou stejná.

## Bronze na jednom obrázku

```mermaid
flowchart TB
    CFG["Konfigurace<br/>meta_ingest_config"]
    subgraph N["Načítání do bronze"]
        direction LR
        FAB[("Fabric SQL")]
        AZ[("Azure SQL")]
        API["Veřejná API"]
        OD["Otevřená data"]
        FILES["Soubory<br/>Files/bronze/…"]
        TAB["Tabulky<br/>bronze_…"]
        OD -- "každý zdroj jinak,<br/>viz přehled zdrojů" --> FILES
        API -- "každý zdroj jinak,<br/>viz přehled zdrojů" --> FILES
        FILES -. "u GTFS povinně,<br/>jinde dobrovolně" .-> TAB
        AZ -- "nejvýš dvakrát<br/>(podle rozpisu guildy)" --> TAB
        FAB -- "jednou celé" --> TAB
        %% P1 je prázdný uzel, drží databáze v levém sloupci vedle ostatních zdrojů
        FAB ~~~ P1[" "] ~~~ FILES
        AZ ~~~ P1
    end
    LOG["Log<br/>meta_ingest_log"]
    CFG -. "načítání podle ní běží" .-> N
    N -. "každé načtení zapíše jeden řádek" .-> LOG
    style P1 fill:none,stroke:none
    classDef zdroj fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef soubory fill:#dafbe1,stroke:#1a7f37,color:#1f2328
    classDef tabulky fill:#fff1e5,stroke:#bc4c00,color:#1f2328
    classDef technicke fill:#f6f8fa,stroke:#59636e,color:#1f2328
    class FAB,AZ,API,OD zdroj
    class FILES soubory
    class TAB tabulky
    class CFG,LOG technicke
```

## Co se načítá a kam

| Zdroj | Jak často | Kam v bronze | Doporučený nástroj | Pravidla |
|---|---|---|---|---|
| **Fabric SQL** | jednou celé | tabulky `bronze_…` | Copy job | [A2.1](prehled_zdroju.md#a21) až [A2.3](prehled_zdroju.md#a23) |
| **Azure SQL** | nejvýš dvakrát a pokaždé celá, termíny určuje rozpis guildy | tabulky `bronze_…`, obě načtení do stejné tabulky | Python notebook | [A3.1](prehled_zdroju.md#a31) až [A3.4](prehled_zdroju.md#a34) |
| **Veřejná API** | jednou, nebo denně, podle přehledu | soubory ve `Files/bronze/…` | Python notebook spouštěný z pipeline | [A4.1](prehled_zdroju.md#a41) až [A4.7](prehled_zdroju.md#a47) |
| **Otevřená data** | podle přehledu, GTFS přesně dvakrát | soubory ve `Files/bronze/…`, z GTFS navíc čtyři tabulky | stejný jako u API | [A5.1](prehled_zdroju.md#a51), [A5.2](prehled_zdroju.md#a52), [B3.4](standard_bronze.md#b34) |

Každý zdroj jednotlivě je v [Přehledu zdrojů](prehled_zdroju.md#2-přehled-zdrojů).

## Jak se co jmenuje

| Co | Název | Pravidlo |
|---|---|---|
| Kód zdroje | `zdroj.název`, například `fabricsql.cestujici` | [A1.2](prehled_zdroju.md#a12) |
| Tabulka načtená z databáze | `bronze_` a za ním název zdrojové tabulky malými písmeny, například `bronze_prepravni_kontrola` | [B1.1](standard_bronze.md#b11) |
| Tabulky z jízdních řádů GTFS | `bronze_pid_gtfs_agency`, `bronze_pid_gtfs_routes`, `bronze_pid_gtfs_route_sub_agencies` a `bronze_pid_gtfs_stops` | [B3.4](standard_bronze.md#b34) |
| Dobrovolná tabulka ze souboru | `bronze_<zdroj>_<název>` | [B3.4](standard_bronze.md#b34) |
| Složka se staženými soubory | `Files/bronze/<zdroj>/<název>/dt=RRRR-MM-DD/`, název souboru začíná označením běhu | [B1.3](standard_bronze.md#b13) |
| Log a konfigurační tabulka | `meta_ingest_log` a `meta_ingest_config` | [B1.2](standard_bronze.md#b12) |
| Technické sloupce každé tabulky | `_source`, `_ingested_at` a `_run_id`, u tabulky načítané víc než jednou navíc `_snapshot_date` | [B2.1](standard_bronze.md#b21), [B2.3](standard_bronze.md#b23) |

## Dokumenty

| Dokument | Co říká |
|---|---|
| [Přehled zdrojů](prehled_zdroju.md) | Které zdroje má tým načíst do bronze, odkud je vezme a jak často je stahuje. |
| [Standard pro bronze](standard_bronze.md) | Jak mají data v bronze vypadat: názvy tabulek a souborů, povinné sloupce, co se smí a nesmí, konfigurace a log. |

Oba dokumenty mají stejnou stavbu: nahoře krátká tabulka pravidel, pod ní tabulky a podrobnosti a na konci vysvětlení každého pravidla. U každého pravidla je uvedeno, ze které kapitoly zadání projektu nebo z které prezentace vyučujících vychází a co k ní přidává guilda.

Závazné je znění v obou dokumentech, tato stránka je jen jejich přehled. Kdo standard zadává AI asistentovi, dá mu oba dokumenty celé.

## Jak pravidla číst

- **Musí** platí pro každý tým. Odchylka je možná jen se souhlasem guildy a tým ji zapíše do svého README.
- **Doporučeno** smí tým změnit, když to ve svém README zdůvodní.
- **Když si pravidla odporují,** platí toto pořadí: pravidla šetření kapacity, zadání a rozhodnutí vyučujících, standardy guild, README týmu (prezentace Guildy a squady, review 4, slide 3).

## Otevřené body

- Prefix technických tabulek je `meta_` podle prezentace vyučujících (slide 10), nebo `log_`, který má jako návrh guilda Git, CI/CD a governance. Guildy se domluví na jednom z nich, do té doby platí `meta_`.
- Rozpis, kdy který tým načítá Azure SQL, vydá guilda zvlášť, dřív než týmy začnou načítat.
- Pravidla pro Golemio ([A4.1](prehled_zdroju.md#a41), [A4.6](prehled_zdroju.md#a46), [A4.7](prehled_zdroju.md#a47) a [oddíl 3.2 přehledu zdrojů](prehled_zdroju.md#32-jak-stáhnout-všechny-odjezdy-z-golemia-pravidlo-a41)) se změní podle toho, jestli bude sběr centrální, nebo po týmech.

## Jak navrhnout změnu

Změnu navrhne kdokoli jako Pull Request nebo issue v tomto repozitáři. O přijetí rozhoduje guilda Bronze.

## Historie verzí

**2.1, 2. 12. 2026.** Nové uspořádání dokumentů a diagramy. Žádné pravidlo se nezměnilo, u pravidla B3.4 je doplněné vysvětlení.

**2.0, 2. 12. 2026. NEPLATNÁ, nahrazená verzí 2.1.** Zapracovaná rozhodnutí a doporučení vyučujících z 1. 12.

- Azure SQL se načítá nejvýš dvakrát celá ze zrcadla vyučujících podle rozpisu guildy (A3.1 až A3.4).
- GTFS se stahuje dvakrát a do tabulek jdou jen `agency`, `routes`, `route_sub_agencies` a `stops` (A5.1, B3.4).
- Počasí se stahuje z archivu a pak denně jako nový zdroj `openmeteo.forecast`, svátky za roky 2024 až 2027 (A4.5).
- Technické tabulky mají prefix `meta_` (B1.2) a opakovaně načítané tabulky sloupec `_snapshot_date` (B2.3).
- Nový sloupec ve zdroji se zapisuje se `schema_mode="merge"` (B4.2), na tabulky Fabric SQL, Azure SQL a GTFS se nespouští VACUUM (B7.2) a tabulky ze souborů jde postavit znovu (B3.5).
- Konfigurační tabulka má novou hodnotu `manual` ([oddíl 2.4](standard_bronze.md#24-sloupce-konfigurační-tabulky-pravidlo-b51)).
- Nová doporučení: pojistka proti druhému načtení Fabric SQL (A2.3) a jeden denní běh na tým (A1.3).

**1.1, 1. 12. 2026. NEPLATNÁ, nahrazená verzí 2.0.** Mimořádnosti a výluky: doporučeny kanály RSS i hlášení z Golemia (A4.6). Počty řádků z Fabric SQL jsou orientační (A2.1). Upřesnění u jízdních řádů (A5.1) a u přírůstkového načítání a nástroje Copy job (A3.1, B4.1, B5.1, B6.3). U pravidel A2.2, B3.5, B3.6 a B7.1 doplněno, co přidává guilda.

**1.0, 30. 11. 2026. NEPLATNÁ, nahrazená verzí 2.0.** První vydání.
