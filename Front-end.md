# Job story

# Front-end Week 1:
## Progressive diclosure

## Data Structures: Objects and Arrays

Een Array wordt gebruikt om een reeks van data op te slaan om vervolgens te kunnen gebruiken. Een Array open en sluit je met de [] haakjes. Elke waarde wordt gescheiden door een komma. Een Array begint met tellen vanaf de 0.
```js
let listOfNumbers = [2, 3, 5, 7, 11];
console.log(listOfNumbers[2]);
// → 5
console.log(listOfNumbers[0]);
// → 2
console.log(listOfNumbers[2 - 1]);
// → 3
```
Bijna alle Javascript waardes hebben een property. Alleen null en undefined hebben geen property. Als je een objecten vergelijkt met == dan zal het vergelijken met identiteit. Dus het zal alleen true zijn als het exact dezelfde waarde heeft. === vergelijkt maar kijkt ook naar de datatypes. De waardes van een string, nummer en Boolean zijn niet objecten. Het maakt Javascript niet uit als je er nieuwe waardes op zet maar die waardes worden dan niet opgeslagen. Die waardes zijn “immutable” en die kunnen niet veranderd worden.
 
## JavaScript and the Browser
Computernetwerken zijn er al sinds de jaren 50. Hypertext Transfer Protocol (HTTP) is een protocol om resources op te halen. Dat zijn stukken informatie zoals webpagina’s of plaatjes. Transmission Control Protocol (TCP) is een protocol die ervoor zorgt dat alles op de goede volgorde terecht komt. De Word Wide Web (WWW) is een set met protocollen. Om deel van het web te worden moet je een computer verbinden met internet en het laten luisteren naar poort 80 zodat andere computers documenten ervan kunnen ontvangen. 
HTML staat voor Hypertext Markup Language, deze taal wordt gebruikt voor webpagina’s. Een HTML bestand bestaat uit tags die structuur geven in de tekst, zoals linkjes paragrafen en titels. HTML documenten hebben een head en een body. De head bestaat uit informatie over het document. In de body staat de website zelf. Om HTML aan javascript te linken wordt de <script> tag gebruikt.
Programma’s die van het internet zijn gedownload kunnen gevaarlijk zijn. Je kan niet weten of de mensen erachter kwade bedoelingen hebben. Maar dat kan het web ook aantrekkelijk maken omdat het je niet heel snel in de weg zit.  Een programma isoleren heet Sandboxing. Zo kan het programma veilig gecheckt worden of het veilig is.
In de vroege staat van het web was Mosaic de grootste browser. Na een paar jaar ging al snel iedereen over naar Netscape vervolgens was die al weer overtroffen door Internet Explorer. Een paar jaar later waren er allemaal verschillende browsers op de markt, namelijk: Firefox (non profit afstammeling van Netscape), Google Chrome en Safari. Een paar jaar geleden heeft Microsoft internet explorer vervangen voor Microsoft Edge. De nieuwste versie van Edge is gebouwd op chromium (daar zijn tegenwoordig bijna alle browsers op gebasseerd).
 
## The Document Object Model
Als je een webpagina opent dan haalt de browser de HTML op en dan wordt dat geparsed. HTML bestaat uit een aantal nested boxes. Voor elke box is een object. Zo kunnen we zien welke HTML tag erbij hoort en welke tekst erbij hoort. Dit heet Document Object Model oftewel DOM. Met javascript is het mogelijk de structuur van DOM aan te passen. Elk DOM element heeft een NodeType property, en dat bestaat uit een nummer om zo het type van Node te zien. Elementen krijgen code 1, wat ook wordt als Node.ELEMENT_NODE. Tekst Nodes krijgen code 3 (Node.TEXT_NODE). Opmerkingen krijgen een code 8 (Node.COMMENT_NODE). DOM was niet alleen gemaakt voor Javascript. Het is een neutrale taal. Het kan ook gebruikt worden voor andere systemen zoals XML, en dan is data met een HTML-like syntex. Bijna alles van de DOM structuur kan aangepast worden. Delen van het document kunnen verwijderd worden en toegevoegd worden.
Voor de meest gebruikte attributen kan het worden benaderd door een property met dezelfde naam als een element van een DOM object. 

# Front-end Week 2:
## Chapter 15: Handling Events

## Chapter 18: HTTP and Forms

# Front-end Week 3:
## Chapter 5 Higher-Order Functions


## Scope
Als het gaat om Scope zijn er meerdere varianten. De 2 grootste zijn Local scope en Global scope. 
Local scope
Bij een variabele bijvoorbeeld, als een variabele in een function staat dan kan de variabele alleen worden opgehaald in die functie dat heet Local scope. Zoals hier te zien: user staat in de functie en wordt dus ook opgehaald binnen de functie, maar het is niet mogelijk de variabele op te halen buiten deze functie.
```js
// Database Model
const User = require('./models/Users.js');

app.post("/registered", async (request, response) => {
  try {
    request.body.password = bcrypt.hashSync(request.body.password, 10);
    const user = new User(request.body);
    const result = await user.save();
    response.redirect('login');
  } catch (error) {
    response.status(500).send(error);
  }
});
```
Global scope
Als een variabele buiten een functie staat dan kan hij overal opgehaald worden. Zoals hier bij ‘User’. User staat buiten de functie en wordt binnen de functie opgehaald
```js
// Database Model
const User = require('./models/Users.js');

app.post("/registered", async (request, response) => {
  try {
    request.body.password = bcrypt.hashSync(request.body.password, 10);
    const user = new User(request.body);
    const result = await user.save();
    response.redirect('login');
  } catch (error) {
    response.status(500).send(error);
  }
});
```

Lexical scope
Als er meerdere functies in elkaar zitten dan hebben de binnenste functies de mogelijkheid om de variabelen van de buitenste functies op te halen. Dat heet Lexical scope.

# Front-end Week 4:
## Hoisting
Functies en variabelen zijn beide hoisted. Hoisting is dat declaraties naar het begin van één van de scopes verplaatst worden. Dus in een globale of een Local scope. Dat betekend dus dat een functie of variabele gebruikt kan worden voordat ze gedeclareerd zijn. 
Let en Const worden beide naar het begin geplaatst maar ze worden niet gestart. Dus dat betekend dat als je een Let gebruikt en het wordt daarvoor al gebruikt dat je een referenceError gaat krijgen. Hetzelfde geldt voor Const. 
```js
var initializePassport = require('./passport-config')
initializePassport(
  passport,
  username => users.find(user => user.username === username),
  id => users.find(user => user.id === id)
);
var passport = require('passport');
// Code is aangepast voor voorbeeld
```
Dit hierboven zal dus werken, omdat het niet uit maakt wanneer de variabele wordt aangeroepen.
```js
const initializePassport = require('./passport-config')
initializePassport(
  passport,
  username => users.find(user => user.username === username),
  id => users.find(user => user.id === id)
);
const passport = require('passport');
// Code is aangepast voor voorbeeld
```
Dit hierboven zal dus niet werken, omdat een const eerst gedeclareerd moet worden.

# Front-end Week 5:
## Context
### This
‘this’ in Javascript werkt anders dan in andere talen. Meestal is de waarde van ‘this’ bepaald door hoe een functie wordt aangeroepen, en het kan ook anders zijn elke keer dat een functie wordt aangeroepen. Sinds ES5 kan je bind() gebruiken om de waarde van ‘this’ vast te zetten.
### Strict mode
In strict mode moet ‘this’ gedefinieerd worden anders blijft het niet gedefinieerd.
### Functie
In een functie is de waarde van ‘this’ bepalend om hoe de functie wordt aangeroepen. Dus ‘this’ hierbeneden zal standaard nu naar de eerste global context gaan en dat is window.
```js
function f1() {
  return this;
}
// In een browser:
f1() === window; // true
```
## Closures
Een closure is de combinatie van een functie in functie met referenties naar de buitenste functies.
Hier wordt een console.log in een functie gedaan en die functie roept een variabele in de buitenste functie aangeroepen. Dit is een voorbeeld van closure.
```js
function outerFunc() {
  let outerVar = 'Dit is erbuiten';

  function innerFunc() {
    console.log(outerVar); // logs: "Dit is erbuiten"
  }

  innerFunc();
}
outerFunc();
```
