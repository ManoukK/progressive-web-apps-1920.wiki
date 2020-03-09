- node.js installeren + npm
- express.js installeren 
- npm init maakt een script
- dependencie is dat het voor "jezelf" download

je maakt een server.js waarin je wat hebt gekopie paste. (hoe doe je dat) 

scripts zijn gelijk aan nom run en start
scripts {
start "hier zet je server.js in en nodemon"
test ""}

om te zorgen dat de server update 
npm install --save-dev 
nu installeer je nodemon en word bij de refresh de server geupdate. 

> console log zit nu in de terminal ipv in de browser

### basic routing
ejs is een template taal. Moet je wel nog apart installeren. 

view engine maken met ejs. 

Volgens mij kan je nu in een ejs bestand html aanmaken die je dynamisch in kan laden. (lees even de doc) 

node fetch installeren.

importeren doe je "const naam = require(express)"

je kan h1 server side redneren zo
<h1><%=title%></h1>
= staat voor dat je het hard wilt schrijven naar de dom toe
zonder = word het een javascript statement en kan je er in een loopje schrijven. 

<%=json.stringify(result)$> zo kan je de hele dataset terug vinden
dat kan je het beste in pre en dan in code zetten in je ejs bestand. 


dynamisch routen 
app.get('/:id'), (req, res) => {
res.send(req.params.id)
}

Je kan niet meerdere responses sturen in 1 keer naar de client

met de include kan je headers en footers bijvoorbeeld op meerdere pagina's laden zonder dat je die steeds moet kopie pasten 
dat kan je ook doen met css links 

mapje waar je die blokjes bewaard kan je partials noemen

express weet niet wat de rout is dat moet je met static oplossen. 

GET komt in je url te staan. Daarom moet je geen wachtwoorden met get doen. maar met post want post word wel naar de server gestuurd maar niet in de url


