# Standard guildy Bronze

Společná pravidla guildy Lakehouse, ingest a Bronze pro semestrální projekt předmětu 4IT433 Data Engineering. Platí pro všechny týmy.

Verze 2.0, 2. 12. 2026. Verze 1.0 a 1.1 jsou NEPLATNÉ, platí jen tato verze.

## Dokumenty

| Dokument | Co říká |
|---|---|
| [Přehled zdrojů](prehled_zdroju.md) | Které zdroje má tým načíst do bronze, odkud je vezme a jak často je stahuje. |
| [Standard pro bronze](standard_bronze.md) | Jak mají data v bronze vypadat: názvy tabulek a souborů, povinné sloupce, co se smí a nesmí, konfigurace a log. |

Oba dokumenty mají stejnou stavbu: tabulka pravidel, podrobnosti k pravidlům a vysvětlení pojmů. U každého pravidla je uvedeno, ze které kapitoly zadání projektu nebo z které prezentace vyučujících vychází a co k ní přidává guilda.

## Jak pravidla číst

- **Musí** platí pro každý tým. Odchylka je možná jen se souhlasem guildy a tým ji zapíše do svého README.
- **Doporučeno** smí tým změnit, když to ve svém README zdůvodní.
- **Když si pravidla odporují,** platí toto pořadí: pravidla šetření kapacity, zadání a rozhodnutí vyučujících, standardy guild, README týmu (prezentace Guildy a squady, review 4, slide 3).

## Otevřené body

- Prefix technických tabulek je `meta_` podle prezentace vyučujících (slide 10), nebo `log_`, který má jako návrh guilda Git, CI/CD a governance. Guildy se domluví na jednom z nich, do té doby platí `meta_`.
- Rozpis, kdy který tým načítá Azure SQL, vydá guilda zvlášť, dřív než týmy začnou načítat.
- Pravidla pro Golemio (A4.1, A4.6, A4.7 a oddíl 3.2 přehledu zdrojů) se změní podle toho, jestli bude sběr centrální, nebo po týmech.

## Jak navrhnout změnu

Změnu navrhne kdokoli jako Pull Request nebo issue v tomto repozitáři. O přijetí rozhoduje guilda Bronze.

## Historie verzí

| Verze | Datum | Co se změnilo |
|---|---|---|
| 1.0 | 30. 11. 2026 | **NEPLATNÁ, nahrazená verzí 2.0.** První vydání. |
| 1.1 | 1. 12. 2026 | **NEPLATNÁ, nahrazená verzí 2.0.** Mimořádnosti a výluky: doporučeny kanály RSS i hlášení z Golemia (A4.6). Počty řádků z Fabric SQL jsou orientační (A2.1). Upřesnění u jízdních řádů (A5.1) a u přírůstkového načítání a nástroje Copy job (A3.1, B4.1, B5.1, B6.3). U pravidel A2.2, B3.5, B3.6 a B7.1 doplněno, co přidává guilda. |
| 2.0 | 2. 12. 2026 | Zapracovaná rozhodnutí a doporučení vyučujících z 1. 12. Azure SQL se načítá nejvýš dvakrát celá ze zrcadla vyučujících podle rozpisu guildy (A3.1 až A3.4). GTFS se stahuje dvakrát a do tabulek jdou jen `agency`, `routes`, `route_sub_agencies` a `stops` (A5.1, B3.4). Počasí se stahuje z archivu a pak denně jako nový zdroj `openmeteo.forecast`, svátky za roky 2024 až 2027 (A4.5). Technické tabulky mají prefix `meta_` (B1.2) a opakovaně načítané tabulky sloupec `_snapshot_date` (B2.3). Nový sloupec ve zdroji se zapisuje se `schema_mode="merge"` (B4.2), na tabulky Fabric SQL, Azure SQL a GTFS se nespouští VACUUM (B7.2) a tabulky ze souborů jde postavit znovu (B3.5). Konfigurační tabulka má novou hodnotu `manual` (oddíl 2.4). Nová doporučení: pojistka proti druhému načtení Fabric SQL (A2.3) a jeden denní běh na tým (A1.3). |
