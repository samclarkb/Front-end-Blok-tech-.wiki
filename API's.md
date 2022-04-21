API is een afkorting voor application programming interface. Een API is een stukje software die ervoor zorgt dat twee applicaties met elkaar kunnen communiceren.

Met de fetch method kan je data uit een API halen.

``` js
fetch('https://ws.audioscrobbler.com/2.0/method=chart.gettopartists&limit=10&api_key=05064fdc55f8c3320ca9ed2c12ae1fa4&artist?&format=json') // Dit is de link van de externe API
  .then(response => response.json())
```


https://www.mulesoft.com/resources/api/what-is-an-api

https://www.youtube.com/watch?v=cuEtnrL9-H0