# Urenregistratie App

Een simpele webpagina om je gewerkte uren bij te houden en op te slaan als CSV bestand.

## Wat doet het?

- Uren invullen via een formulier (naam, project, datum, tijden, omschrijving)
- Uren worden automatisch berekend
- Alles wordt opgeslagen in je browser (localStorage)
- Je kan de data downloaden als CSV bestand om te importeren in een database

## Hoe gebruik je het?

1. Download of clone dit project
2. Open `index.html` in je browser
3. Vul je uren in en klik op **Opslaan**
4. Klik op **Download CSV** om je data te exporteren

## Bestanden

```
uren-app/
│
├── index.html    ← de hele app zit hierin
└── README.md     ← dit bestand
```

## CSV formaat

Het gedownloade bestand ziet er zo uit:

```
naam,project,datum,start_tijd,eind_tijd,gewerkte_uren,omschrijving
Kevin,Afstudeerstage,2025-04-09,09:00,17:00,8.00,Database ontwerp gemaakt
```

## Gemaakt met

-html