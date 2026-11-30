# Een toetsbare spec schrijven

In een specificatie (kortweg spec) spreek je af wat een gebruiker moet kunnen, binnen welke grenzen het team bouwt en waaraan je straks ziet dat de feature werkt.

## Wat staat er in een spec?

Neem een team dat inschrijvingen voor een sessie met tien plaatsen wil openen. Zo kan een korte spec eruitzien.

- **Doel en scope.** Een collega kan zelf een plaats reserveren en ziet meteen of dat gelukt is. Annuleren valt buiten deze eerste versie.
- **Randvoorwaarden (constraints).** Alleen collega’s met een werkaccount kunnen boeken. Er zijn maximaal tien bevestigde plaatsen, ook als twee mensen tegelijk de laatste plaats proberen te boeken.
- **Stack en libraries.** Dit team bouwt het formulier in de bestaande React-app, gebruikt React Hook Form zoals bij de andere formulieren en bewaart inschrijvingen in de bestaande PostgreSQL-database.
- **Succescriteria.** Laat bij negen bevestigde inschrijvingen twee collega’s tegelijk de laatste plaats boeken. Eén ziet een bevestiging, de ander ziet dat de sessie vol is. De deelnemerslijst telt nu tien namen. Probeer vervolgens bij een lege sessie te boeken zonder in te loggen. De app vraagt je aan te melden en de deelnemerslijst blijft leeg.
- **Open vraag.** Wil de organisator een wachtlijst aanbieden zodra de sessie vol is?

Een randvoorwaarde begrenst de mogelijke oplossingen voor deze feature. Een succescriterium geeft de klant en het team een situatie, een handeling en een uitkomst die ze kunnen controleren. Noem bij technische keuzes de taal, het framework of de library die het team heeft afgesproken. Verwijs naar de gebruikte versie als compatibiliteit meespeelt. Staat een keuze nog open, schrijf dan op wat het team nog moet beslissen.

## Voorbeeldvraag

> Schrijf op basis van onze briefing een spec voor de inschrijving. Neem de afgesproken capaciteitsgrens en de bestaande formulier- en opslagtechniek mee. Geef een acceptatievoorbeeld voor twee collega’s die tegelijk de laatste plaats proberen te boeken. Noteer wat de organisator nog moet beslissen.

## Wat krijg je?

Een spec waarmee de klant het gedrag kan beoordelen en het team kan bouwen en testen. Voor een bestaande feature volstaat het om te beschrijven wat er verandert en naar de geldende projectafspraken te verwijzen. Projectbrede kwaliteitsgrenzen kun je vastleggen met [constraint-driven-development](constraint-driven-development.md). Wil je een handeling samen uitproberen, dan kun je met [prototype-shell](prototype-shell.md) het scherm en de spec naast elkaar bespreken.
