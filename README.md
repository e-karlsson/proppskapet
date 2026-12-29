# Proppskåp

Rita av ett gammalt proppskåp, fyll i vad varje propp går till och skriv ut en gruppförteckning på A4 eller spara den som PDF.

**Använd det här: https://e-karlsson.github.io/proppskapet/**

Verktyget ligger i `index.html` och utseendet i `stil.css`, utan beroenden eller byggsteg. `gruppforteckning-mall/` är en tom mall att skriva ut; dess PDF är sidan utskriven från Chrome och behöver göras om när bladet ändras. Öppna filen i en webbläsare för att köra lokalt. Uppgifterna sparas i webbläsaren och kan exporteras och importeras som CSV.

Sidan publiceras med GitHub Pages från `main`.

## Versionsnummer

Numret i sidfoten höjs automatiskt vid varje commit som ändrar sidan. Slå på det en gång per klon:

    git config core.hooksPath .githooks

För en större ändring, skriv in numret själv på båda sidorna (t.ex. 1.1.0), så lämnas det orört.
