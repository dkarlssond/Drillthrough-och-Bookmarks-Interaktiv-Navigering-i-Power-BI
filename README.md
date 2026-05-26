# Drillthrough och Bookmarks — Interaktiv Navigering i Power BI

Bygger vidare på Mini-projekt 2 (RLS) med fokus på
interaktiv navigering och fördefinierade vyer.

## Syfte

Demonstrera hur drillthrough och bookmarks förvandlar
en statisk dashboard till ett interaktivt verktyg där
användaren kan utforska data på olika nivåer utan att
manuellt konfigurera filter.

## Drillthrough

Drillthrough är en navigeringsteknik där kontexten
följer med till detaljsidan automatiskt.

Implementering:
  Trigger-fält: Butiksinformation → Butiksnamn
  Detaljsida: Butiksdetalj

Användaren högerklickar på ett butiksnamn var som helst
i dashboarden och väljer "Granska på samma nivå →
Butiksdetalj". Power BI navigerar till detaljsidan med
just den butikens data filtrerad automatiskt.

Detaljsidan innehåller:
  KPI-kort för Total Försäljning
  KPI-kort för Variance %
  Linjediagram — försäljningstrend per månad
  Stapeldiagram — försäljning per kategori

## Bookmarks

Tre sparade vyer kopplade till navigeringsknappar:

  Översikt
    Alla filter rensade, full dashboard
    Total försäljning: 37,54mn

  Svealand fokus
    Region filtrerad på Svealand
    Visar Stockholm City och Uppsala

  Underpresterade enheter
    Tabellen filtrerad på Variance % < 0
    Visar bara butiker som ligger under budget

## Teknisk implementation

Bookmarks sparar dashboardens fullständiga tillstånd:
  Aktiva filter och slicers
  Synliga visualiseringar
  Sidnavigering

Knappar kopplas till bookmarks via:
  Infoga → Knapp → Åtgärd → Bokmärke

## Filer

  Detaljhandel_med_RLS_Drivethrough.pbix
  screenshots/drillthrough_demo.png
  screenshots/bookmark_overview.png
  screenshots/bookmark_svealand.png
  screenshots/bookmark_underpresterade.png

## Portfolio

Mini-projekt 3 i en serie fokuserade Power BI-projekt:

  Mini-projekt 1: Power Query och datamodellering
  Mini-projekt 2: Row-Level Security
  Mini-projekt 3: Drillthrough och Bookmarks (detta projekt)
  Mini-projekt 4: Avancerad DAX
  Mini-projekt 5: SQL-koppling
  Mini-projekt 6: P&L Dashboard
