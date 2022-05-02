# Introductie

In dit onderzoek heb ik gedocumenteerd hoe de verschillende gebruikte technieken van HTML, CSS en JS worden ondersteund op verschillende browsers. Dit is belangrijk als je het Progressive Enhancement principe wilt toepassen op een website. Met behulp van https://caniuse.com/ heb ik onderzocht welke technieken mogelijk zijn op verschillende browsers.

## HTML

### h1
C.I.U Score: ` 49.96% %` 
Alle h-koppen krijgen een lage score, ondanks dat het gewoon werkt op alle browsers. De semantische waarde gaat alleen omlaag.

### div
C.I.U Score: `49.96%` wordt ondersteund door alle browsers waarvan het bij de rest onbekend is.

### form
C.i.U Score: `95.81%`
De form element wordt op alle browsers ondersteund behalve internet explorer. Misschien dat Fieldset hier een oplossing voor is.

### input
C.i.U Score: ` 96.36% `
Wordt op bijna alles ondersteund behalve op de eerste versies van internet explorer en opera.

### a
C.i.U Score: `46.64%` wordt ondersteund door alle browsers waarvan het bij de rest onbekend is. Hoogstwaarschijnlijk zal de a element altijd werken.

### img
C.i.U Score: `46.64%` wordt ondersteund door alle browsers waarvan het bij de rest onbekend is. Het lijkt mij dat de image element altijd wel zal werken. In de begindagen van het internet werden images namelijk ook gebruikt.


## CSS

### Flexbox
C.I.U Score: `96.5%`
Flexbox werkt niet op de eerste versies van internet explorer en opera. Met behulp van prefixes heeft flexbox gedeeltelijke ondersteuning op latere versies van internet explorer. In mijn project heb ik besloten om geen flexbox te gebruiken voor de layout maar om alle HTML elementen te positioneren met de css properties: position, float en margins. Deze worden namelijk wel op de eerste versies van internet explorer ondersteund.

### text-align
C.I.U Score: ` 94.13% `
Voor het horizontaal centreren van tekst in een div heb ik gebruik gemaakt van `text-align:center`. Deze property werkt op alle browsers nieuw en oud.

### transition
C.I.U Score: ` 94.37% `
Op de eerste versies van internet explorer, Firefox en Opera wordt transition niet ondersteund.

### grid
C.I.U Score: `93.53%`
Op oude versies van alle browsers wordt grid nog niet ondersteund. Ik heb daarom gekozen om geen grid te gebruiken voor het positioneren.

## Javascript

### fetch
C.I.U Score: `93.65%`
fetch wordt op eerste versies van veel browsers niet ondersteund en op internet explorer helemaal niet. Een techniek die je hiervoor in plaats voor zou kunnen gebruiken om wel met internet explorer te laten werken is om het via de server te laten afhandelen. 

### addEventListener
C.I.U Score: ` 96.56% `
addEventListener wordt alleen niet ondersteund op eerste versies van internet explorer. Een oplossing hiervoor is om de `onclick` event handler te gebruiken.

### querySelector
C.I.U Score: `96.58%`
Wordt niet ondersteund op de allereerste versies van internet explorer en firefox. Een oplossing hiervoor is om `getElementById` te gebruiken.

Voor het declareren van variabelen kun je beter `var` gebruiken in plaats van `let`. `var` wordt voor het grootste gedeelte ondersteund op eerste versies van browsers en `let` niet.