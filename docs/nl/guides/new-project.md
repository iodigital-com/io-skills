# Beginnen met een nieuw project

Leer hoe je een briefing omzet in een toetsbare spec, een functie samen met de klant uitprobeert en die in kleine stappen bouwt. Bij elke stap vind je de skill, een prompt en een resultaat dat je zelf kunt controleren.

Je werkt in deze tutorial aan een fictieve fietsenwebshop. De klant wil dat iemand die de webshop bezoekt twee producten uit dezelfde categorie kan vergelijken en er één kan bestellen. Je begint in een lege projectmap en maakt een lokale proefversie waarmee de klant deze functie kan beoordelen.

De [ingevulde briefing](briefing.md) bevat de voorbeeldproducten, prijzen en eigenschappen per categorie. Je volgt één aankoop van begin tot einde en kiest daarna een andere categorie om te toetsen of de vergelijker de juiste eigenschappen toont. Bestellen gebeurt lokaal met voorbeeldgegevens.

De demo gebruikt de iO-shell om te laten zien hoe een afspraak uit de spec uitpakt wanneer je een lamp bestelt. In je eigen project kun je vanuit de spec meteen bouwen en testen. Wil je eerst een interactie met de klant uitproberen, dan kun je de shell gebruiken of een prototype maken dat beter bij die interactie past.

[Probeer de webshop in de prototypeshell](/prototypes/bike-shop/index.html?lang=nl&screen=store&role=cyclist&state=ready&record=categories&format=phone&scenario=buy-light). Open ‘Front lights’, selecteer twee producten naar keuze en kies ‘Compare lights’. Plaats vanuit de vergelijking een testbestelling met één van beide. De webshop, de reviewomgeving, de productspec en de designspec in deze demo zijn Engelstalig. De functionele uitleg en de voorbeeldresultaten lees je hier in het Nederlands.

[Installeer de iO-skills](install.md) met het onderstaande commando in een lege projectmap. Kies je agent als daarom wordt gevraagd en start in die map een sessie. Neem de prompts één voor één over. Werk je aan een eigen project, kies dan één taak uit je briefing. Gebruik je eigen gebruikers, hun handelingen en het resultaat dat ze verwachten.

```sh
npx skills add iodigital-com/io-skills --skill '*'
```

Wil je meteen je eigen idee uitproberen? Gebruik de [startprompt voor een lege projectmap](../skills/prototype-shell.md#je-begint-in-een-lege-projectmap) om je agent het project te laten opzetten en het eerste klikbare scenario te laten bouwen.

## Ontdek wat de bezoeker wil weten

De klant vraagt om “producten vergelijken”. Om gericht te kunnen ontwerpen, wil je eerst weten welke keuze de bezoeker probeert te maken. Gebruik [interview-me](../skills/interview-me.md) tijdens het gesprek met de klant.

```prompt
Gebruik interview-me. Ik speel de klant die de webshop laat uitbreiden. Bezoekers willen op hun telefoon twee producten vergelijken. Vraag me naar een recente aankoop. Wat wilde de bezoeker weten om te kunnen kiezen? Vraag daarna naar een aankoop uit een andere categorie. Vat samen welke gegevens bij elke vergelijking terugkomen en welke afhangen van de categorie.
```

[Bekijk voorbeeldoutput · briefing voor de productvergelijker](/prototypes/bike-shop/index.html?lang=nl&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=briefing)

Speel de klant met de [ingevulde briefing](briefing.md) bij de hand. Licht toe welke eigenschap de doorslag gaf bij de aankoop. Bewaar het bevestigde doel, de voorbeeldproducten en de open vraag over drie producten tegelijk in `briefing.md`.

## Schrijf het acceptatievoorbeeld vóór het eerste scherm

Zodra de klant de kooproute bevestigt, leg je met [spec-driven-development](../skills/spec-driven-development.md) vast wat de bezoeker kan doen, welke technische afspraken gelden en hoe je controleert of de juiste bestelling doorkomt.

```prompt
Gebruik spec-driven-development. Lees briefing.md en schrijf de Engelstalige productspec in spec/product-comparison.md. Beschrijf hoe een webshopbezoeker twee producten uit dezelfde categorie vergelijkt en er één bestelt.

Gebruik twee acceptatievoorbeelden uit de briefing. Controleer in het eerste of de winkelmand en de bestelbevestiging elk één exemplaar van het gekozen product tonen tegen de prijs uit de vergelijking. Kies in het tweede twee producten uit een andere categorie en vergelijk hun prijs en inhoud in liters.

Leg vast dat de checkout lokaal werkt met fictieve gegevens, dat de webshop HTML, CSS en JavaScript-modules gebruikt en dat je de browsertests met Playwright uitvoert. Noteer als open vraag of bezoekers drie producten tegelijk willen vergelijken.
```

[Bekijk voorbeeldoutput · productspec met acceptatievoorbeelden](/prototypes/bike-shop/index.html?lang=nl&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=spec)

Bespreek het eerste voorbeeld met de klant. Laat die één van de twee producten aanwijzen. Kun je uit de spec afleiden welk artikel, welk aantal en welk bedrag straks op de bevestiging moeten staan?

## Bepaal wat op een telefoon naast elkaar moet staan

De koopflow ligt vast. Nu moet de klant kunnen beoordelen of de bezoeker op een smal scherm ziet welke waarde bij welk product hoort. Geef de spec aan [design-spec](../skills/design-spec.md).

```prompt
Gebruik design-spec met spec/product-comparison.md. Schets in spec/product-comparison.design.md de winkel, categorie, vergelijking en mand op telefoon en desktop, in het Engels. Laat zien hoe de bezoeker per eigenschap de twee waarden vergelijkt en het gewenste product kiest. Werk de twee voorbeelden uit de spec uit. Welke rijen veranderen als je van categorie wisselt?
```

[Bekijk voorbeeldoutput · designspec van het vergelijkingsscherm](/prototypes/bike-shop/index.html?lang=nl&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=design)

Bekijk de telefoonschets en zoek dezelfde gegevens op het scherm. Vraag een collega welk product meer kost, wat je voor het prijsverschil krijgt en met welke knop je dat product kiest. Als de kolommen verwarring opleveren, pas je de schets aan.

## Laat de klant de koopflow uitproberen

Met [prototype-shell](../skills/prototype-shell.md) maak je een projectkopie van de meegeleverde starter. De starter bevat een ander voorbeeld. De volgende prompt laat je agent in die kopie de schermen en voorbeeldgegevens van de fietsenwinkel maken.

```prompt
Gebruik prototype-shell. Maak een projectkopie in prototype-review/ met de voorbeeldproducten uit briefing.md. Bouw volgens de spec en het ontwerp de selectie van twee producten binnen één categorie en de vergelijking met de bijbehorende rijen. Laat elke bestelknop één gekozen artikel toevoegen. Verbind de mand met een lokale testcheckout met voorbeeldgegevens. Geef me een startlink naar de winkel en een deelbare link die de vergelijking uit het eerste acceptatievoorbeeld op telefoonbreedte opent.
```

[Bekijk voorbeeldoutput · klikbare vergelijking van beide lampen](/prototypes/bike-shop/index.html?lang=nl&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light)

De voorbeeldoutput opent een vergelijking. [Probeer een andere categorie](/prototypes/bike-shop/index.html?lang=nl&screen=catalog&role=cyclist&state=ready&record=bags&format=phone&scenario=buy-light) en kies zelf twee producten. Komen de waarden in beide kolommen overeen met de briefing? Kies ‘Copy situation link’ en open de link in een ander venster. Controleer of je dezelfde twee producten terugziet.

## Leg de beslissing uit de review vast

Stel dat een winkelmedewerker tijdens de review “3 hours” leest en vraagt bij welke stand dat hoort. De klant wil dat de meetstand ook na het scrollen bij elke waarde leesbaar blijft. Leg deze verfijning eerst vast met [spec-driven-development](../skills/spec-driven-development.md).

```prompt
Gebruik spec-driven-development om deze bevestigde beslissing in spec/product-comparison.md te verwerken. Op een telefoon staat de meetstand direct bij de brandduur van elke lamp, bijvoorbeeld ‘3 hours on the highest setting’. Voeg een acceptatievoorbeeld voor beide modellen toe. Werk vervolgens met design-spec en prototype-shell de schets en de mobiele vergelijking in de projectkopie bij.
```

[Bekijk voorbeeldoutput · afspraak over de brandduur op de hoogste stand](/prototypes/bike-shop/index.html?lang=nl&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=review-decision)

Open de vergelijking op een telefoon en scroll naar de brandduur. Blijft bij beide waarden zichtbaar op welke stand ze zijn gemeten? Wil de klant de ervaring achteraf aan collega's laten zien? Kopieer de gecontroleerde link naar deze vergelijking en vervang `<reviewlink>` in deze optionele prompt voor [functional-analysis](../skills/functional-analysis.md).

```prompt
Gebruik functional-analysis met spec/product-comparison.md. Schrijf in spec/FA.md een korte Nederlandse uitleg voor de winkelmedewerker die de koopflow wil demonstreren. Gebruik de zichtbare labels. Zet <reviewlink> naast de stap waar de bezoeker de brandduur vergelijkt. Open de link in een nieuwe sessie om te controleren dat de juiste vergelijking verschijnt.
```

[Bekijk voorbeeldoutput · functionele uitleg voor de klant](/prototypes/bike-shop/index.html?lang=nl&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=fa)

## Kies een eerste onderdeel dat je kunt demonstreren

Zodra de klant het ontwerp heeft goedgekeurd, gebruik je [planning-and-task-breakdown](../skills/planning-and-task-breakdown.md). Maak de stappen klein genoeg om de categorieafhankelijke rijen vroeg te kunnen bespreken.

```prompt
Gebruik planning-and-task-breakdown met spec/product-comparison.md. Plan een lokale browserapp in app/. Begin bij de winkel en bouw eerst selectie en vergelijking voor één categorie. Laat in de tweede demonstratie zien hoe de vergelijkingsrijen meeveranderen met de categorie. Plan daarna de winkelmand en lokale testcheckout. Geef per taak een handeling, een zichtbare uitkomst en een test.
```

[Bekijk voorbeeldoutput · bouwplan van selectie tot testbestelling](/prototypes/bike-shop/index.html?lang=nl&screen=catalog&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=plan-new)

De eerste taak is klein genoeg als je twee producten vanuit de categorie kunt selecteren en op de telefoon kunt vergelijken zonder dat je al een checkout nodig hebt.

## Bouw de vergelijking en daarna de aankoop

Gebruik [incremental-implementation](../skills/incremental-implementation.md) na goedkeuring van het plan. Met [test-driven-development](../skills/test-driven-development.md) maak je eerst duidelijk welk gedrag in de werkende app nog ontbreekt.

```prompt
Gebruik incremental-implementation en test-driven-development in app/. Schrijf eerst een falende gedragstest voor de twee vergelijkingen uit de spec. Controleer per paar of de categorie de juiste rijen bepaalt en of de prijs en de waarden in elke kolom overeenkomen met dat product in de briefing. Bouw deze stap, draai de tests opnieuw en geef me het testcommando.
```

[Bekijk voorbeeldoutput · gedragstest voor de vergelijkingsrijen](/prototypes/bike-shop/index.html?lang=nl&screen=compare&role=cyclist&state=ready&record=lights&format=phone&scenario=buy-light&doc=output&example=test-compare)

Controleer beide schermen op telefoonbreedte met de [productgegevens uit de briefing](briefing.md). Kies vervolgens een ander paar uit één categorie. Verschijnen de gegevens van precies die twee producten?

```prompt
Gebruik test-driven-development om de bestelling uit het eerste acceptatievoorbeeld te testen. Begin met een lege mand, vergelijk twee producten en kies bij één ervan ‘Add to basket’. Controleer dat de mand precies één exemplaar van het gekozen product bevat voor de prijs uit de briefing. Rond de lokale testbestelling af met fictieve gegevens en controleer hetzelfde artikel, aantal en bedrag op de bevestiging. Laat eerst de fout zien, bouw de interactie en draai ook de vergelijkingstests opnieuw.
```

[Bekijk voorbeeldoutput · test of alleen het gekozen model op de bevestiging staat](/prototypes/bike-shop/index.html?lang=nl&screen=confirmation&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&doc=output&example=test-order)

## Controleer de wijziging tegen de koopafspraak

Wanneer de tests slagen, gebruik je [code-review-and-quality](../skills/code-review-and-quality.md). Laat de reviewer het gekozen product volgen van de vergelijking tot de bevestiging.

```prompt
Gebruik code-review-and-quality op de wijziging in app/. Vergelijk de implementatie en tests met spec/product-comparison.md. Controleer de vergelijkingsrijen per categorie, de product-ID achter elke bestelknop en de bron van het bedrag op de bevestiging. Geef per bevinding de plek in de code, het gevolg voor de bezoeker en een manier om het te reproduceren.
```

[Bekijk voorbeeldoutput · codereview van vergelijking, mand en bevestiging](/prototypes/bike-shop/index.html?lang=nl&screen=basket&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&doc=output&example=review)

Los bevindingen over de afgesproken werking op en draai de betrokken tests opnieuw. Komt de vraag naar drie modellen tegelijk terug, leg dan eerst het besluit van de klant vast in de spec. Werk bij een nieuwe afspraak ook de betrokken schermen, tests en eventuele FA bij.

## Beslis of de oefenversie klaar is voor overdracht

Gebruik [shipping-and-launch](../skills/shipping-and-launch.md) wanneer je iemand anders de geteste versie wilt laten beoordelen.

```prompt
Gebruik shipping-and-launch voor de lokale overdracht. Loop de koopflow op een telefoon door vanaf de winkel. Bestel één van de twee vergeleken koplampen en controleer op de bevestiging het gekozen model, aantal en bedrag. Vergelijk daarna twee fietstassen en twee sloten en controleer of de eigenschappen per categorie kloppen. Koppel elk acceptatiepunt aan een waarneming of test, noteer versie en startinstructies en geef aan welke beslissing nog bij de klant ligt.
```

[Bekijk voorbeeldoutput · overdracht van de geteste koopflow](/prototypes/bike-shop/index.html?lang=nl&screen=confirmation&role=cyclist&state=ready&record=route-800&format=phone&scenario=buy-light&doc=output&example=handover)

Een collega kan de overdracht nu zelf toetsen door vanaf de startpagina twee producten te vergelijken, er één te bestellen en de bevestiging naast de verwachte uitkomst uit de spec te leggen.
