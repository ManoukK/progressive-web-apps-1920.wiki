1. Maak een javascript bestand aan (server.js) en zet daarin dit stukje code: 
```js
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => res.send('Hello World!'))

app.listen(port, () => console.log(`Example app listening on port ${port}!`))
```

2. Maak een package.json aan door in je terminal, in de juiste map 
```terminal 
npm init 
```
te typen. Dan krijg je in de terminal een "formulier" gewoon op enter blijven drukken want dit word automatisch ingevuld. 

3. Installeer express.js door 