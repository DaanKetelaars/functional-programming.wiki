Alles over de eerste week van functional programming
* [leuke easteregg om mee te beginnen](https://www.youtube.com/watch?v=dQw4w9WgXcQ)


# Maandag 25-10-2021 😎

### Mood:
![neon cat](https://media.giphy.com/media/sIIhZliB2McAo/giphy.gif)

### Samenvatting dag:
Maandag begonnen wij met het onderdeel, functional programming. Die dag kregen wij een introductie over functional programming, een enquete die wij moesten invullen om zo onze eerste data te verzamelen en je Github klaarzetten. Je kon ook al een klein deel aan je code doen, maar het was meer het idee om je repository en project klaar te hebben voor de volgende dag. 

### Reflectie:
Persoonlijk had ik er wel veel zin in, maar was het functional programming toch erg nieuw en was het wel wat aan de spannende kant om daar mee aan de slag te gaan.


# Dinsdag 26-10-2021 🙃

### Mood:
![excited](https://media.giphy.com/media/7eAvzJ0SBBzHy/giphy.gif)

### Samenvatting dag:
Vandaag kregen wij een kleine recap van block tech. Zelf heb ik die niet gevolgd, dus was dit college wel even handig om te krijgen. Gewoon wat handige tips en tricks. Verder mocht je beginnen aan het binnen halen van je data en het returnen van je data. Dit mocht je doen op jou manier, of dat met een fetch ging, async of via een require/import. Zelf ben ik gegaan voor een async functies omdat ik online gelezen had dat dit uiteindelijk beter is en sneller. 

```javascript
const { default: data } = await import("./data.json", {
  assert: {
    type: "json",
  },
});
```

> Even in het kort wordt hier gebruik gemaakt van een async import, doormiddel van await. Daarnaast roep ik een default op om zo later ook de data te kunnen returnen en een assert om de file type aan te geven. Dit waren allemaal elementen die ik nodig had om de import te laten werken.

👉 [import json](https://stackoverflow.com/questions/34944099/how-to-import-a-json-file-in-ecmascript-6)

### Reflectie:
Het was echt even wennen. Ik had via een JS cursus al iets gedaan hiermee, alleen was dit al weer een tijdje geleden. Ik heb deze cursus ook even terug gekeken om een kleine opfrisser te hebben over de theorie. Uiteindelijk heb ik ook mijn code opgezocht om te lezen wat alles nou precies inhoud. Dit probeer ik altijd te doen als ik de code niet helemaal begrijp. Want kopiëren en plakken is leuk, maar zelf leer ik daar vrij weinig van.

# Woensdag 27-10-2021 😫

### Mood:
![fake excited](https://media.giphy.com/media/3oz8xVvbfTOntKLtx6/giphy.gif)

### Samenvatting dag:
Deze dag was het de dag van de wiki en readme. Wij kregen van Suus een kort college hierover en hoe de wiki/readme in elkaar zitten. Ook dat hoort bij het proces en moet je goed bijhouden. Verder was het aan de slag met je code. Ik heb op dit moment geen grote progressie op de dagen hiervoor. Het is vooral dingen uitproberen en kijken hoe alles werkt.

### Reflectie:
Nou... het bijhouden van je wiki en readme is belangrijk zoals ik aangaf. Alleen is dit nog wel een lastig puntje. Ik moet echt proberen om per dag een korte samenvatting te schrijven en dit later dan wat uitgebreider en netter neerzetten. Zo weet je tenminste nog wat er die dag gebeurd is.


# Donderdag 28-10-2021 🤩

### Mood:
![thumbs up](https://media.giphy.com/media/awXuQy3EFjOLu/giphy.gif)

### Samenvatting dag:
Robert had een mooie live coding session gedaan, dit was wel fijn en gaf ook wat goede inzichten om mijn code aan te pakken. Ik heb die dag wel wat dingen gebruikt en geprobeerd die in de live coding session voorbij kwam. Vooral het gebruik van chainen. Nu door naar de code, eindelijk is er een goede progressie. Ik heb wat onderzoek gedaan naar .map, .filter en .reduce gedaan. 
👉 [simplify-js](https://medium.com/poka-techblog/simplify-your-javascript-use-map-reduce-and-filter-bd02c593cc2d)

Hier heb ik goed gebruik van weten te maken voor mijn code. Zo heb ik de meeste functies weten te schrijven om mijn data gereed te maken. Dit was nog wel een lastige opgaven. Ik had mijn data opgehaald en uiteindelijk ook mijn specifieke vraag eruit gehaald. Hierna had ik de antwoorden weten te filteren van deze vraag voor alle personen. Nu moest ik nog de data opschonen. Hier ben ik uiteindelijk het langst mee bezig geweest.

Ik wilden dit op verschillende manieren doen, via switch cases of steeds aparte functies maken en dan via .match het word vervangen. Nou was dit niet schaalbaar en daarom ben ik opzoek gegaan naar een andere oplossing. Uiteindelijk ben ik op deze oplossing gekomen die wel meer schaalbaar is en prettig werkt.

```javascript
function cleanData(dataSet) {
  let stripData = dataSet.map(function (dataSet) {
    if (typeof dataSet === "string" && dataSet.length > 1) {
      dataSet = dataSet
        .toLowerCase()
        .replaceAll(/[^\w\s]/gi, "")
        .replaceAll("frontend", "front-end")
        .replace(
          /code designer|front-ender|webdeveloper  webdesigner/gi,
          "front-end developer"
        )
        .replace(
          "lead bij een design agency of zelfstandig ondernemer",
          "Ondernemer"
        )
        .replace("full time kunnen reizen", "reizen")
        .replace(
          /geen idee we zien wel hoe het loopt|geen idee/gi,
          "Geen antwoord"
        )
        .replace(/rijk|multimiljonair/gi, "welvarend")
        .replace("fietsen maken", "fietsenmaker");
      return dataSet.charAt(0).toUpperCase() + dataSet.slice(1);
    } else {
      return "Geen antwoord";
    }
  });
  countData(stripData);
}
```

Op deze manier chain ik meerdere .replaceAll's aan de gefilterde vraag. In het kort wat er hier boven precies gebeurt, ik filter eerst weer in de vraag en haal zo de antwoorden eruit. Daarna breng ik alles naar lowercase, haal ik alle special tekens eruit, pas ik spelling aan en later gooi ik er nog een if else om heen om lege antwoorden toch een value mee te geven. 

### Reflectie:
Ik merk dat het allemaal niet super ingewikkeld is, je moet goed zoeken en de juiste dingen gebruiken. Deze code hierboven is niet super ingewikkeld, je moet het net weten. Dat is wel waar ik vaak vast loop. Dan maak ik het moeilijker dan het is, terwijl er gewoon een simpele oplossing voor is. 


# Vrijdag 29-10-2021 🥳

### Mood:
![done](https://media.giphy.com/media/VguyBLjsztRBK/giphy.gif)

### Samenvatting dag:
De laatste dag, time to finish this sh*t. Nu kwam het erop aan om iets met mijn code te doen. Ik had de vraag: **Wat wil je worden als je groot bent**. Dit had ik allemaal schoongemaakt en soort van gesorteerd. Zo had ik aardig wat Front-end developers en wat mensen die welvarend wilden worden. Nou had ik het idee om op te tellen hoeveel Front-end developers er nou waren, zelfde voor de andere antwoorden. Zo ben je echt bezig met de data en om het te tonen in een data visualisatie. Dus de volgende stappen waren het optellen, refactoring, sorteren en het schrijven naar de DOM. In de code hieronder is er te zien hoe ik dit aangepakt heb uiteindelijk.

```javascript
// Count data, based on amount of equal values
function countData(stripData) {
  let ocr = stripData.reduce(function (acc, curr) {
    return acc[curr] ? ++acc[curr] : (acc[curr] = 1), acc;
  }, {});
  refactorData(ocr);
}

// String the Javascript Object from above and parse it to make an Array out of it
function refactorData(ocr) {
  const stringData = JSON.stringify(ocr);
  const parseData = JSON.parse(stringData);
  sortData(parseData);
}

// Sort the data, based on the highest amount of value to the lowest
function sortData(parseData) {
  let sorting = Object.values(parseData);
  sorting.sort(function (a, b) {
    return b - a;
  });
  WriteToDOM(sorting);
}

// Write all the results to the DOM
function WriteToDOM(sorting) {
  function makeUL(array) {
    let list = document.createElement("ul");
    for (let i = 0; i < array.length; i++) {
      let item = document.createElement("li");
      item.appendChild(document.createTextNode(array[i]));
      list.appendChild(item);
    }
    return list;
  }
  document.getElementById("app").appendChild(makeUL(sorting));
}
```
Zoals je kan zien begin ik eerst met het optellen van de data. Dit via .reduce en uiteindelijk kan ik dan zien hoeveel er van iets is. De volgende stap is het sorteren op hoogste value. Hierna zet ik dit om in een string en parse ik het weer zodat het naar de DOM gerenderd kan worden. Dat is de laatste stap, ik render een ul met li's waarin de values worden geplaatst. Dit zodat ik met wat simpele CSS het netjes neer kan zetten in de browser.



### Reflectie:
Ik ben best blij met het eindresultaat, toen ik begon deze week had ik niet verwacht dit allemaal gedaan te krijgen. Nou heb ik wel hier en daar wat hulp gehad, maar ik begrijp wel echt wat er gebeurt en wat mijn code doet. Daar ben ik vooral blij mee. Dat ik het begrijp en dat het werkt. Wel vond ik het nog een aardige opgave om tot dit resultaat te komen, helemaal omdat het vrij nieuw was. Ik denk dat het wel goed is om gewoon eerst met wat dingen te spelen en dan vanaf daar per functie te werken. Zo blijft het overzichtelijk en raak je niet verward, dit heb ik vaak nog wel eens met programmeren.

**_*side note: Ik heb uiteindelijk alle code voor de 1e week pas later netjes gemaakt en geprobeerd in de stijl "Functional Programming" te programmeren. Helaas heb ik niet genoeg gecommit dus kan ik niet de code tonen die ik eerst had, maar dit was stukken chaotischer. Nog een korte reflectie, commit zoveel mogelijk..._**

