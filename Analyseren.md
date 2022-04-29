# Opdracht

In deze deeltaak staat Progressive Enhancement centraal. Progressive Enhancement is een bepaald manier van ontwerpen waarbij je zoveel mogelijk gebruikers probeert  te bereiken. Je hebt dan een minimale versie met de essentiële inhoud en functionaliteit voor gebruikers met oudere browsers en een trage internetsnelheid, en een geavanceerde versie voor gebruikers die gebruik maken van nieuwere browsers en een snellere internetsnelheid hebben.

De opdracht is om de Progressive Enhancement principe te laten zien in de vorm van een CRUD form. Deze opdracht wordt uitgevoerd met NodeJS, client-side rendering en server-side rendering. Om erachter te komen welke features niet worden ondersteund op oudere browsers heb ik gebruik gemaakt van [caniuse.com](https://caniuse.com/). In het onderzoek kun je zien welke features wel of niet worden ondersteund door oudere browsers.

Om te bepalen of de minimale of de geavanceerde versie wordt uitgevoerd maak ik gebruik van `feature detection`. Dit detecteert of er een feature zoals `addEventListener` ondersteund wordt door de browser van de gebruiker. Als dit niet het geval is dan wordt de minimale versie uitgevoerd. Als dit wel het geval is dan wordt de geavanceerde versie uitgevoerd.

De **core functionality** van de CRUD form is het kunnen invullen van een input veld en kunnen posten naar de jeugdzorg API. En om user feedback te krijgen zodra je op submit klikt. Is het succesvol gepost naar de API of is er een iets mis gegaan. 