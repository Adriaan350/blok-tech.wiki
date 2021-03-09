# Database connectie
Hij haalt de database op via een hostlink en die wordt opgehaald uit het .env bestand. Dat wordt gedaan omdat in het .env bestand gevoelige gegevens zitten. Door .gitignore wordt .env ook niet mee gestuurd naar de github bij het pushen.
```js
require('dotenv').config();
const uri = process.env.ATLAS_URI;

const connectie = async (mongoose) => {
  try {
    await mongoose.connect(uri, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      useFindAndModify: false,
      useCreateIndex: true
    });
    console.log('Connectie werkt');
  } catch (err) {
    console.log('Connectie werkt niet');
  }
};

module.exports = connectie;
```
# Routes
Hier staan alle routes naar alle pagina's, ook staat de 404 hier weergegeven. Als de gebruiker de specifieke / intypt dan wordt de pagina gerendered.
```js
app.get('/login', (request, response) => {
  response.render('login')
});

app.get('/register', (request, response) => {
  response.render('register')
});

app.get('/instellingen', magIk, (request, response) => {
  response.render('instellingen')
});

app.get('/voetbal', magIk, (request, response) => {
  response.render('voetbal')
});

app.get('/delete', (request, response) => {
  response.render('delete')
});

app.get('/', magIk, (request, response) => {
  response.render('index', {
    name: request.user.name
  });
});

app.get('/logout', (request, response) => {
  request.logout();
  request.flash('uitgelogd');
  response.redirect('login');
});

app.get('*', (request, response) => {
  response.send('NOPE 404', 404);
});
```
# Model
Hier is het schema. Daar zet ik in wat er moet gebeuren in de database. Dus email is een type string en moet uniek zijn.
```js
const mongoose = require('mongoose');
var passportLocalMongoose=require("passport-local-mongoose");
require('../connect.js')

const UserForm = new mongoose.Schema({
    email: {
        type: String,
        require: true,
        unique: true
    },
    username: {
        type: String,
        require: true,
        unique: true
    },
    password: {
        type: String,
        require: true
    },
    name: {
        type: String,
        require: true,
    },
    age: {
        type: Number,
        require: true,
    }
});

UserForm.plugin(passportLocalMongoose);

const Users = mongoose.model('Users', UserForm);

module.exports = Users;
```
# Register
Hier geef ik door wat de gebruiker typt en het wordt vervolgens in de database opgeslagen.
```js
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
# login
Hier geef ik door wat de gebruiker typt en het wordt vervolgens in de database opgeslagen.
```js
app.post('/login', passport.authenticate('local', {
  successRedirect: '/',
  failureRedirect: '/login',
  failureFlash: true
}));
```
# Update
```js
app.post('/change', magIk, async (request, respond) => {
  try {
    request.body.password = bcrypt.hashSync(request.body.password, 10);
    const filter = { username: request.user.username };
    const user = await User.findOne({ username: request.user.username });
    await User.updateOne(filter, { password: request.body.password });
    await user.save()
      .then(() => { respond.redirect('/'); });
  } catch {
    respond.status(500).send();
  }
});
```
# Delete
Als de gebruiker zijn/haar gebruikersnaam intoetst dan wordt diegenes account verwijderd.
```js
app.post("/delete", async (request, response) => {
  try {
    const user = await User.findOneAndDelete({ username: request.body.username }).exec();
    if (!user) {
      return response.status(400).send({ message: "De gebruikersnaam bestaat niet" });
    }
    response.redirect('register')
  } catch (error) {
    response.status(500).send(error);
  }
});
```
# Bronnen
https://mongoosejs.com/docs/documents.html

https://nodejs.org/en/docs/

https://www.npmjs.com/package/bcrypt

https://stackoverflow.com/

https://www.youtube.com/channel/UCFbNIlppjAuEX4znoulh0Cw