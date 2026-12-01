# Figment Årshjul

Sirkulært planhjul for året – aktiviteter plassert etter måned, med kategorier,
eier, gjentakende oppgaver, rutinebeskrivelser og sjekklister. Statisk
enkeltside-app (ingen byggesteg), publisert på GitHub Pages.

- **Hjul-visning:** aktivitetene tegnet som buer i et 12-måneders hjul.
- **Liste-visning:** dato-sortert tabell med filter på eier og kategori.
- **Gjentakelse:** månedlig / kvartalsvis / halvårlig / årlig, med markør per forekomst.
- **Rutine + sjekkliste** på hver aktivitet.

## Data og innlogging

Appen deler Supabase-prosjekt med resten av Figment-verktøyene. Uten innlogging
vises eksempeldata (demo) som ikke lagres. Med en `@figment.no`-konto lagres og
deles endringene via Supabase (rad-nivå-sikkerhet låser tabellen til Figment).
Den innebygde nøkkelen er Supabase sin offentlige *publishable key* og er trygg å
eksponere; all tilgangskontroll ligger i databasen.

## Slackbot-endepunkt

En Supabase Edge-funksjon (`arshjul-paminnelser`) returnerer oppgavene som
forfaller en gitt dato (inkludert rutine og sjekkliste), slik at en Slackbot kan
kjøre daglige påminnelser. Token sendes i `x-arshjul-token`-headeren.

## Utvikling

Alt ligger i `index.html`. Åpne filen i en nettleser, eller server mappa med en
hvilken som helst statisk server. Pages publiserer `main`-branchen fra rot.
