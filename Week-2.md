Alles over de tweede week van functional programming

# Maandag 01-11-2021 🙂

### Mood:
![can't wait](https://media.giphy.com/media/3ohs86qwN8WkQ4O5A4/giphy.gif)

### Samenvatting dag:
Nieuwe week, nieuwe kansen. Vandaag kregen wij uitleg over API's en een gastcollege van Deanna over Wiki en Readme. Het was een rustige dag en op zich wel wat nieuwe inzichten gehad, helemaal over de Wiki en Readme. Qua API's was het al redelijk duidelijk hoe dit in elkaar zat. Verder kon je beginnen met het ophalen van je gekozen API. Want dat is de opdracht voor deze week. Ga nu aan de slag zoals vorige week alleen dan met een externe dataset. Dus via een API data binnen halen, dit opschonen, sorteren en eventueel renderen. 

Zelf heb ik gekozen voor de API LastFM, dit sluit aan bij een project wat ik aan het doen ben voor het Honours project. Dit is om te checken hoe accuraat Spotify's yearly Wrapped is qua data. Dit schijnt nog wel eens niet helemaal te kloppen, LastFM is hier blijkbaar wat scherper in. Dus vandaar dat ik gegaan ben voor deze API.

Nou... EAAASSYY, toch 🤔 Morgen een leuk college over het ophalen van API data en het werken met Async, van de one and only Joost Faber.

### Reflectie:
Ik merk toch en dit had ik al eerder aangegeven hoe belangrijk het is om gewoon een momentje te nemen in de dag om je wiki bij te werken. Dit zet je toch vaak opzij en dan denk je, ooh ja dat doe ik wel is. Alleen is dat totaal niet fijn, helemaal omdat je dan de meeste info alweer kwijt bent. Ik moet hier dus echt wat aan doen zodat ik 1 uurtje per dag aan mijn wiki zit. Misschien is het even wennen omdat het toch wel in een rap tempo gaat. 


# Dinsdag 02-11-2021 🙂

### Mood:
![let's go](https://media.giphy.com/media/RrVzUOXldFe8M/giphy.gif)

### Samenvatting dag:
Yesss, async en werken met api's. Zin in. Het college van Joost was super leerzaam, wel pittig om zo op die poefjes te zitten zonder rugleuning voor een uurtje ander half. Maar goed, daar hebben het voor over. Het is fijn om te weten dat het niet heel erg uit maakt wat je gebruikt, dat elke manier wel een addertje onder het gras heeft. Zelf ben ik wel gegaan voor een async manier van het inladen van mijn API. Ik heb eerst mijn project netjes neergezet en axios geïnstalleerd via npm om van deze library gebruik te maken. Daarna heb ik de API key opgevraagd en was ik klaar om mijn data in te laden.

```javascript
// imports
const axios = require("axios").default;
const api = require("./modules/api");

async function getUser() {
    await axios(api.url)
        .then(function (res) {
            let getData = res.data.topartists.artist;
            let showArtists = getData.map((data) => data);
            console.log(showArtists);
        });
}
getUser(); 
```

Zoals je kan zien heb ik eerst wat imports gedaan om alles te laten werken wat ik wil gebruiken. Hierna maak ik gebruik van een async function die de api url ophaalt. Ik heb trouwens de api url in een beveiligde dotenv bestand gezet. Dit is niet erg belangrijk voor dit project of voor nu, maar wel goed om toch te doen. Helemaal als je met een echt project aan de gang gaat. Met de .then laat ik de juiste data in en daarna map ik er over heen om de gewenste data te krijgen. Dit zou als het goed is de top 50 artiesten moeten tonen van Nederland, volgens LastFM.

### Reflectie:
Het was toch een probleem om de api key te regelen en daarna de data te importeren. Deze manier is toch net wat anders dan als je de data local hebt. Na wat errors en fails was het uiteindelijk wel gelukt en werkt het. 


# Woensdag 03-11-2021 🙂

### Mood:
![ready](https://media.giphy.com/media/hrXNyTPDnao8H6Z23d/giphy.gif)

### Samenvatting dag:
Verder met de data, de ping pong tafel bij FD&D is soms een grote afleiding, maar het echte doel vandaag was de juiste data kunnen tonen zodat het klaar is om schoon gemaakt te kunnen worden. Nou is er niet veel wat gecleaned moet worden, toch heb ik wat gevonden wat ik ga aanpassen. Het aantal listeners van een specifieke artiest wordt nu in 1 getal getoond. Op deze manier 2480282, en ik wil het naar deze manier renderen 2,480,282. Dan is het wat duidelijk wat de cijfers precies inhouden. Nu was het niet helemaal te zien of het om honderdduizenden ging of miljoenen.


### Reflectie:
Het was een rustig dagje, goed gebruik gemaakt van de ping pong tafel... qua code is het redelijk opgeschoten. Morgen wil ik echt progressie maken.


# Donderdag 04-11-2021 🙂

### Mood:
![focus](https://media.giphy.com/media/3o72F0vaiY5cXl5bTW/giphy.gif)

### Samenvatting dag:
Concentration mode aan, full focus op de code. Vandaag ben ik hier en daar wat vast gelopen met mijn code, ik ben weer verder gegaan met die decimalen. Dit schiet niet echt op, totdat ik naar Robert ben gegaan en hij met een handige oplossing kwam. Namelijk toLocaleString(). Nu kan ik eindelijk verder en zo de data sorteren en dan klaar hebben voor morgen, voor de beoordelingsgesprekken. Hier onder nog mijn laatste stuk code, toch blij met het resultaat. 

```javascript
// imports
const axios = require("axios").default;
require("dotenv").config();

// async await function om de data op te roepen en te filteren
async function getApi() {
    await axios(process.env.API_KEY)
        .then(function (res) {
            let getData = res.data.topartists.artist;
            let showArtists = getData.map((data) => data);
            showArtists.map(artist => {
                const listeners = artist.listeners;
                cleanData(listeners)
            });
        });
}

// Values omzetten naar numbers en dan LocaleString om decimalen toe te voegen. Direct daarna zet ik hem weer terug naar numbers
function cleanData(listeners) {
    let StrToNum = parseFloat(listeners).toLocaleString('de-DE');
    let cleanNum = parseFloat(StrToNum);
    console.log(cleanNum);
    sortData(cleanNum);
}


// Uiteindelijk hier niet aan toe gekomen.
function sortData(cleanNum) {
    // sorteren met .sort()
}



getApi();
```

Toch zou ik nog willen kijken naar de .then in mijn async await function. Dit is namelijk dubbelop, ik heb wel al wat gevonden qua try and catch. Alleen wilden ik eerst mijn code afkrijgen voor de beoordelingen. Daarna kan ik altijd nog de try en catch proberen. 


### Reflectie:
Ik ben uiteindelijk erg blij met mijn code, het wordt met de dag beter en ik begin steeds meer te leren. Ik vind het ook erg interessant en leuk, voor sommige is het misschien nog niet visueel genoeg, maar ik vind het persoonlijk heel leuk om zo met de data te spelen. Zoals ik al aangaf zijn er alsnog dingen die ik zou willen verbeteren, dit soort foutjes is toch nog dat ik wat beter moet inlezen wat wat nou precies doet. Dus dit is wel iets om goed op te letten voor de volgende week. Ook merk ik dat ik nog wel is vergeet om mijn code te commiten. Dit moet ook vaker.


# Vrijdag 05-11-2021 😬

### Mood:
![focus](https://media.giphy.com/media/lvzdeWk12qjmM/giphy.gif)

Tijd voor de beoordelingsgesprekken

### Feedback:
