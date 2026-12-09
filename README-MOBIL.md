# Red Card Predictor PRO – Udvidet kampsøgning

Upload alle filer i denne mappe direkte til roden af GitHub-repository'et og commit. GitHub Pages skal være `main` / `/(root)`.

## Ny udvidet søgning
- Søg efter hjemmehold eller udehold.
- Søg efter begge hold i en bestemt kamp.
- Kampen kan matches uanset hjemme-/udeholdsrækkefølge.
- Udvid datovinduet til 7, 14 eller 30 dage.
- Tryk på en kamp for detaljer: modelestimat, datakvalitet, holdenes seneste tilgængelige kampe og indbyrdes møder.
- Live-visningen kan filtreres med samme søgefelter.

## Dataforbehold
Søgningen finder kun kampe, som de tilgængelige fixturedata indeholder i det valgte datovindue. Historik og kortdata har ujævn dækning. Manglende værdier er ikke nul. Modellen er eksperimentel og ikke kalibreret til bettingbrug. Live-feedet er uofficielt og kan være utilgængeligt eller ufuldstændigt.


## Rettelse i v5
League-index parseren genkender nu både tre- og firebogstavsforbundskoder (fx UEFA), og de kendte UEFA-ligamapper tilføjes også som fallback. Dette retter en fejl, hvor europæiske UEFA-kampe kunne blive udeladt fra kampsøgningen.
