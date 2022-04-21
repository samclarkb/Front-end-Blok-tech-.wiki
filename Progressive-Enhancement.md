De kern functionaliteiten van een website moeten het ten alle tijden doen, dat is de gedachte achter progressive enhancement. Niet iedereen beschikt over de mooiste en beste computers/telefoons. Dit betekent dat niet alle fancy functionaliteiten die het op mijn mooie macbook werken, ook werken op andere devices. Precies hierom moet een applicatie dus in lagen opgebouwd zijn. Bepaalde 

De onderste foto illustreert het begrip progressive enhancement:

<img src='https://github.com/samclarkb/Front-end-Blok-tech-/blob/main/progressiveEnhancement.png' width='750px'/>

Een handige website die je kan gebruiken tijdens het maken van een progressive enhanced website, is caniuse.com. Deze website biedt een mooi overzicht van waar bepaalde methods en properties werken binnen het browser landschap. Deze website helpt je dus met het maken van de beste keuzes op het gebied van progressive enhancement.

En ander praktisch voorbeeld van progressive enhancement toevoegen is het gebruik CSS @supports. Sommige CSS properties worden niet ondersteund in bepaalde brouwers. Mocht je toch gebruik willen maken van CSS properties die niet overal ondersteund worden, is het zaak dat je hiervoor een fallback voor schrijft. @supports(display: flex) kijkt in dit geval of de browser display: flex ondersteund. Als dit het geval is wordt de code binnen de curly brackets uitgevoerd. Je kan ook kijken naar of een browser iets niet support. Dit doe je door @supports not() te gebruiken.

De onderstaande code komt uit een vorig project van mij. Hier wordt er dus gecheckt of display: flex wordt ondersteund.

``` css
@supports (display: flex) {
form > fieldset {
	display: flex;
	flex-direction: column;
}
form > fieldset input,
form > fieldset textarea {
	margin-bottom: 1em;
}
br {
	display: none;
}
}
```


