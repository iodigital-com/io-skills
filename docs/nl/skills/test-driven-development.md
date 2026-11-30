# Gedrag vastleggen in een test

Begin bij het resultaat dat je wilt kunnen aantonen wanneer je een fout herstelt of een bedrijfsregel wijzigt. Schrijf eerst een test die de ontbrekende werking zichtbaar maakt.

## Voorbeeldvraag

> Neem de geldigheidstermijn uit onze spec. Schrijf een test met een vaste klok die laat zien dat een uitnodiging vlak vóór het vervalmoment nog werkt en op het vervalmoment verlopen is. Laat de test falen, pas de geldigheidscontrole aan en voer de test opnieuw uit.

## Wat krijg je?

Een test die aantoonbaar faalt voor de wijziging en slaagt na de kleinste passende correctie. Daarna kun je de code vereenvoudigen en de tests opnieuw uitvoeren.
