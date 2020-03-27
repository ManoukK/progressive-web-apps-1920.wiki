## Wat doen deze installaties eigenlijk?
### express
Express is een framework voor nodejs. Express helpt jou met het organiseren en netjes houden van de environment waarin je werkt. 

### ejs
ejs is een templating language die goed samenwerkt met express. Het fijne aan ejs vind ik zelf is dat je javascript in html kan zetten op deze manier: 

Zoals je in dit voorbeeld ziet kan je html teksten schrijven met stukjes javascript ertussen. Zo als je bijvoorbeeld resultaten uit een api tonen. Je kan er ook teksten zelf nog voor of achter zetten zodat het leesbare zinnen worden. 
```
<p class="summary">The weather is <%= result.summary %></p>
```

### node fetch
Normaal gesproken kan je geen fetch gebruiken server side. Met node fetch kan dat wel. In het bestand waar jij jouw fetch gebruikt hoef je nu alleen dit bovenaan te zetten en kan je de fetch gebruiken zoals je gewend bent in client side. 
```
const fetch = require('node-fetch');
```

### npm-run-all
De officiële npm run-script command kan maar 1 script tegelijkertijd runnen. Als je dat wilde doen moest je lange commands schrijven. Met npm-run-all hoef je dat niet meer te doen. Je kan simpelweg dit in je package.json zetten en alle builds worden uitgevoerd zodra de website opstart. 

```
"build": "npm-run-all build:*",
``` 

### nodemon
Nodemon zorgt ervoor dat als jij iets aanpast in jouw website dat je dan alleen het bestand hoeft op te slaan, de pagina te reloaden en je ziet wat je hebt aangepast. Normaal gesproken zou je de hele server opnieuw moeten opstarten wat heel vervelend kan werken als je bijvoorbeeld veel kleine dingen in je code aanpast. Nodemon zorgt er dus eigenlijk voor dat als jij opslaat de server weer opnieuw (heel snel) wordt opgestart. 

### dotenv
Dotenv zorgt ervoor dat jij “geheime” keys of values van bijvoorbeeld api’s in een file kan opslaan zonder dat gebruikers erbij kunnen als jouw website online staat. Jij kan wel nog bij de keys maar voor anderen is deze file afgeschermd. Zelf heb ik hier niet uitgebreid gebruik van gemaakt maar had deze installatie wel nodig omdat ik mijn site anders niet op heroku kon deployen. 

### rimraf
Uiteindelijk heb ik rimraf toch niet gebruikt. Als ik het goed begrijp verwijderd rimraf de rm -rf in de node_modules map. Rimraf is een snellere optie dat rm -rf te verwijderen 

### chokidar
Chokidar kan kijken of files veranderen. Het is volgens npm een van de beste watchers voor nodejs en werkt goed samen met gulp. Ik heb chokidar gebruikt in mijn package.json. Elke keer wordt er gekeken of (onder andere) de css file wordt veranderd. Als dat zo is dan wordt het volgende command uitgevoerd “npm run build:css”

```
"watch:css": "chokidar 'public/css/*.css' --command 'npm run build:css'",
```

### gulp
Met gulp kan je ervoor zorgen dat je een stain van “opdrachten” kan meegeven. Het lijkt heel erg op .then maar dan gebruikt gulp .pipe. Dit is een voorbeeldje van gulp en hoe het een pipe chain gebruikt. De code wordt van boven naar beneden uitgevoerd in de volgorde die jij hebt geschreven. 
```
return gulp.src([
    './public/css/colorRules.css',
    './public/css/generalStyles.css',
    './public/css/specificStyles.css'
  ])
    .pipe(concat('index.css'))
    .pipe(cleanCSS())
    .pipe(autoprefixer({
      cascade: false
    }))
    .pipe(gulp.dest('./static/'))
```

### gulp-autoprefixer
De prefixer van gulp zorgt ervoor dat de css automatisch goed komt te staan. Dit is handig om daarna de css te minifyen. 

### gulp-clean-css
Ook dit is een handig hulpmiddel als je code wilt minifyen. De clean css zorgt ervoor dat je informatie uit je css kan halen als het compact is gemaakt. In mijn code ben ik daar niet diep op ingegaan maar dat zou wel kunnen. 

### gulp-concat
Concat is het het hulpmiddel waarmee je css of andere bestanden kan minifyen. Je kan een nieuwe naam geven aan het bestand zoals ik boven in het voorbeeld had gedaan. Alle css bestanden die je meestuurt worden nu in 1 klein bestand gezet.

### gulp-filter
Met gulp filter kan je bestanden van elkaar onderscheiden door ze eruit te pikken met bepaalde regels. Je kan bijvoorbeeld aangeven dat je alleen js of css bestanden wilt hebben. Ik heb dit zelf niet gebruikt maar het is wel handig als je meer css en js bestanden krijgt. Zo kan je in 1 zin alles eruit halen wat je nodig hebt om ermee verder te werken. 

### gulp-rev
Gulp rev wordt gebruikt voor als je de manifest aanmaakt of aanpast. Het maakt random namen aan voor bijvoorbeeld css. Als je het bestand wilt cachen kan je een stukje code schrijven die checkt of het bestand met het random nummer al in de cache staat. Zo niet dan moet het bestand in de cache geupdate worden. Zo ziet mijn css file eruit met het random nummer erachter: index-7ede693bda.css

### gulp-rev-css-url
rev-css-url zorgt ervoor dat de url van het bestand wordt aangepast naar een nieuw random. Dit gebeurd pas als jij je bestand hebt aangepast en de code hebt opgeslagen/geupdate. 

### gulp-rev-replace
Om ervoor te zorgen dat het random nummer in je revision-replace wordt geupdate gebruik je deze helper die dat automatisch voor jou doet. Op deze manier hoef je niet elke keer overal het nieuwe css bestand in je html te linken maar word dit allemaal automatisch voor je gedaan. 
