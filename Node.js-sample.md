This sample requires [nodejs](https://nodejs.org).

Start by creating a directory to house your code.  

From a command line within your new directory, install **peasy-js** via ```npm install peasy-js```.

Next create a [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) by creating a file (personDataProxy.js) with the following content:

```javascript
// personDataProxy.js

var PersonDataProxy = function() {

  this.data = [];

  this.getById = function(id, done) {
    var person = this.findBy(id);
    done(null, person);
  };

  this.getAll = function(done) {
    done(null, this.data);
  };

  this.insert = function(data, done) {
    data.id = this.data.length + 1;
    this.data.push(data);
    done(null, data);
  };

  this.update = function(data, done) {
    var person = this.findBy(data.id);
    person.name = data.name;
    done(null, person);
  };

  this.destroy = function(id, done) {
    var person = this.findBy(id);
    var index = this.data.indexOf(person);
    this.data.splice(index, 1);
    done();
  };

  this.findBy = function(id) {
    var person = this.data.filter((function(p) {
      return p.id === id;
    }))[0];
    return person;
  };

};

module.exports = PersonDataProxy;
```

Then, create a [business service](https://github.com/peasy/peasy-js/wiki/BusinessService) file (personService.js), which exposes CRUD commands responsible for subjecting data proxy invocations to business rules before execution:

```javascript
// personService.js

var BusinessService = require('peasy-js').BusinessService;

var PersonService = BusinessService.extend().service;

module.exports = PersonService;
```

Now let's consume our PersonService by creating a file (example.js) with the following contents:

```javascript
// example.js

var peasy = require('peasy-js');
var PersonDataProxy = require('./personDataProxy');
var PersonService = require('./personService');

var personService = new PersonService(new PersonDataProxy());
var command = personService.insertCommand({name: "James Morrison"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value); // prints the inserted object with the assigned id
  }
});
```

Testing it out from command line:  ```node example.js```

Let's create a [business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) file (personNameRule.js) whose execution must be successful before the call to inject dataproxy.insert() function is invoked.
```javascript
// personNameRule.js

var Rule = require('peasy-js').Rule;

var PersonNameRule = Rule.extend({
  association: "name",
  params: ['name'],
  functions: {
    _onValidate: function(done) {
      if (this.name === "Jimi Hendrix") {
        this._invalidate("Name cannot be Jimi Hendrix");
      }
      done();
    }
  }
});

module.exports = PersonNameRule;

``` 
And wire it up in our PersonService to ensure that it gets fired before inserts:
```javascript
// personService.js

var BusinessService = require('peasy-js').BusinessService;
var PersonNameRule = require('./personNameRule');

var PersonService = BusinessService.extend({
  functions: {
    _getRulesForInsertCommand: function(context, done) {
      var person = this.data;
      done(null, new PersonNameRule(person.name));
    }
  }
}).service;

module.exports = PersonService;
```

Testing it out ...
```javascript
// example.js

var peasy = require('peasy-js');
var PersonDataProxy = require('./personDataProxy');
var PersonService = require('./personService');

var dataProxy = new PersonDataProxy();
var personService = new PersonService(dataProxy);

var command = personService.insertCommand({name: "Jimi Hendrix"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value);
  } else {
    console.log(result.errors[0]); // prints {association: "name", message: "Name cannot be Jimi Hendrix"}
  }
});

```

Testing it out from command line:  ```node example.js```

Let's create one more [rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) (validCityRule.js), just for fun:
```javascript
// validCityRule.js

var Rule = require('peasy-js').Rule;

var ValidCityRule = Rule.extend({
  association: "city",
  params: ['city'],
  functions: {
    _onValidate: function(done) {
      if (this.city === "Nowhere") {
        this._invalidate("Nowhere is not a city");
      }
      done();
    }
  }
});

module.exports = ValidCityRule;
```

We'll associate this one with inserts too:
```javascript
// personService.js

var BusinessService = require('peasy-js').BusinessService;
var PersonNameRule = require('./personNameRule');
var ValidCityRule = require('./validCityRule');

var PersonService = BusinessService.extend({
  functions: {
    _getRulesForInsertCommand: function(context, done) {
      var person = this.data;
      done(null, [
        new PersonNameRule(person.name),
        new ValidCityRule(person.city)
      ]);
    }
  }
}).service;

module.exports = PersonService;
```
And test it out ...
```javascript
// example.js

var peasy = require('peasy-js');
var PersonDataProxy = require('./personDataProxy');
var PersonService = require('./personService');

var dataProxy = new PersonDataProxy();
var personService = new PersonService(dataProxy);

var command = personService.insertCommand({name: "Jimi Hendrix", city: "Nowhere"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value);
  } else {
    console.log(result.errors[0]); // prints {association: "name", message: "Name cannot be Jimi Hendrix"}
    console.log(result.errors[1]); // prints {association: "city", message: "Nowhere is not a city"}
  }
});

```
Testing it out from command line:  ```node example.js```

Finally, let's pass in valid data and watch it be a success
```javascript
// example.js

var peasy = require('peasy-js');
var PersonDataProxy = require('./personDataProxy');
var PersonService = require('./personService');

var dataProxy = new PersonDataProxy();
var personService = new PersonService(dataProxy);

var command = personService.insertCommand({name: "James Hendrix", city: "Madison"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value); // prints the inserted object with the assigned id
  } else {
    console.log(result.errors);
  }
});
```

Testing it out from command line:  ```node example.js```
