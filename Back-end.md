# Bronnen

# Database connectie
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
