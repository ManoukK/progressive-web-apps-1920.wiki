1. Maak een javascript bestand aan (server.js) en zet daarin dit stukje code: 
```js
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => res.send('Hello World!'))

app.listen(port, () => console.log(`Example app listening on port ${port}!`))
```


2. Maak een package.json aan door in je terminal, in de juiste map 
```
npm init 
```
te typen. Dan krijg je in de terminal een "formulier" gewoon op enter blijven drukken want dit word automatisch ingevuld. 


3. Installeer express.js door dit in de terminal te typen in de juiste map.
```
npm install express --save
```

4. Installeer nodemon. Dit zorgt ervoor dat je niet steeds je server hoeft op te starten bij elke verandering die je doet. Dit kan je met deze command doen in je terminal, in de juiste map. 
```
npm install nodemon --save -dev
```

5. In de package.json file staat nu in scrips "node" dit moet je handmatig naar nodemon veranderen. 

6. Je kan de server nu opstarten door in je terminal te typen 
```
nodemon server.js
```
Je krijgt dan een nummer en dan kan je naar localhost:..(het nummer)..
Je kan er weer uit als je in de terminal ctrl+c doet.

> note: je kan in je package.json checken of het downloaden gelukt is. Als het goed is moet het onder dependencies komen te staan