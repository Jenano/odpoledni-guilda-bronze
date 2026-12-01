# Standard guildy Bronze

Společná pravidla guildy Lakehouse, ingest a Bronze pro semestrální projekt předmětu 4IT433 Data Engineering. Platí pro všechny týmy.

Verze 1.1, 1. 12. 2026.

## Dokumenty

| Dokument | Co říká |
|---|---|
| [Přehled zdrojů](prehled_zdroju.md) | Které zdroje má tým načíst do bronze, odkud je vezme a jak často je stahuje. |
| [Standard pro bronze](standard_bronze.md) | Jak mají data v bronze vypadat: názvy tabulek a souborů, povinné sloupce, co se smí a nesmí, konfigurace a log. |

Oba dokumenty mají stejnou stavbu: tabulka pravidel, podrobnosti k pravidlům a vysvětlení pojmů. U každého pravidla je uvedeno, ze které kapitoly zadání projektu vychází a co k ní přidává guilda.

## Jak pravidla číst

- **Musí** platí pro každý tým. Odchylka je možná jen se souhlasem guildy a tým ji zapíše do svého README.
- **Doporučeno** smí tým změnit, když to ve svém README zdůvodní.

## Otevřené body

- Prefix `ops_` u tabulek `ops_ingest_log` a `ops_ingest_config` ještě není domluvený s guildou Git, CI/CD a governance. Názvy obou tabulek se mohou po dohodě změnit.

## Jak navrhnout změnu

Změnu navrhne kdokoli jako Pull Request nebo issue v tomto repozitáři. O přijetí rozhoduje guilda Bronze.

## Historie verzí

| Verze | Datum | Co se změnilo |
|---|---|---|
| 1.0 | 30. 11. 2026 | První vydání. |
| 1.1 | 1. 12. 2026 | Mimořádnosti a výluky: doporučeny kanály RSS i hlášení z Golemia (A4.6). Počty řádků z Fabric SQL jsou orientační (A2.1). Upřesnění u jízdních řádů (A5.1) a u přírůstkového načítání a nástroje Copy job (A3.1, B4.1, B5.1, B6.3). U pravidel A2.2, B3.5, B3.6 a B7.1 doplněno, co přidává guilda. |
