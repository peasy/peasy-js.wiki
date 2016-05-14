![peasy](https://www.dropbox.com/s/2yajr2x9yevvzbm/peasy3.png?dl=0&raw=1)

###An easy to use middle tier framework for javascript.

peasy-js is a middle tier framework that offers an extremely easy to use and flexible rules engine and was designed to address common challenges such as concurrency handling, transactional support, fault tolerance, threading, scalability, async and multiple client support, and easy testability.  It was designed to save you from countless hours of design and development time.

Here are the concerns that peasy was designed to address:

- Easy to use [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules)/[business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) engine
- [Code sharing]()
- [Thread safety](https://github.com/peasy/Peasy.NET/wiki/Thread-Safety)
- [Scalability](https://github.com/peasy/Peasy.NET/wiki/data-proxy#scalability)
- [Concurrency](https://github.com/peasy/Peasy.NET/wiki/BusinessServiceBase#concurrency-handling)
- [Swappable](https://github.com/peasy/Peasy.NET/wiki/data-proxy#swappable-data-proxies) [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy)
- [Async support](https://github.com/peasy/Peasy.NET/wiki/The-Asynchronous-Pipeline)
- [Multiple client support](https://github.com/peasy/Peasy.NET/wiki/Multiple-client-support)
- [Multiple deployment scenario support](https://github.com/peasy/Peasy.NET/wiki/data-proxy#multiple-deployment-scenarios)
- [Transactional support and fault tolerance](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext)
- [Easy testability](https://github.com/peasy/Peasy.NET/wiki/Testing)
- [AMD](https://en.wikipedia.org/wiki/Asynchronous_module_definition), Browser, and [CommonJS](https://en.wikipedia.org/wiki/CommonJS) support

### The simplest possible example

This sample requires [nodejs](https://nodejs.org).

Start by creating a directory to house your code.  

From a command line within your new directory, install **peasy-js** via ```npm install peasy-js```.

Next create a [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) by creating a file (personDataProxy.js) with the following content:

```javascript
// personDataProxy.js

var PersonDataProxy = function() {

  this.data = [];

  this.getById = function(id, done) {
    var person = this.findBy(id);
    done(person);
  };

  this.getAll = function(done) {
    done(this.data);
  };

  this.insert = function(data, done) {
    data.id = this.data.length + 1;
    this.data.push(data);
    done(data);
  };

  this.update = function(data, done) {
    var person = this.findBy(data.id);
    person.name = data.name;
    done(person);
  };

  this.delete = function(id, done) {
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

Then, create a [service class](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) file (personService.js), which exposes CRUD commands responsible for subjecting data proxy invocations to business rules before execution:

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

Let's create a [business rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) file (personNameRule.js) whose execution must be successful before the call to inject dataproxy.insert() function is invoked.
```javascript
// personNameRule.js

var Rule = require('peasy-js').Rule;

var PersonNameRule = Rule.extend({
  association: "name",
  params: ['name'],
  onValidate: function(done) {
    if (this.name === "Fred Jones") {
      this.__invalidate("Name cannot be Fred Jones");
    }
    done();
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
  functions: [{
    '__getRulesForInsert': function(person, context, done) {
      done([ new PersonNameRule(person.name) ]);
    }
  }]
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

var command = personService.insertCommand({name: "Fred Jones"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value);
  } else {
    console.log(result.errors); // prints the errors as a result of the failed PersonNameRule
  }
});

```

Testing it out from command line:  ```node example.js```

Let's create one more [rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) (validCityRule.js), just for fun:
```javascript
// validCityRule.js

var Rule = require('peasy-js').Rule;

var ValidCityRule = Rule.extend({
  association: "city",
  params: ['city'],
  onValidate: function(done) {
    if (this.city === "Nowhere") {
      this.__invalidate("Nowhere is not a city");
    }
    done();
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
  functions: [{
    '__getRulesForInsert': function(person, context, done) {
      done([
        new PersonNameRule(person.name),
        new ValidCityRule(person.city)
      ]);
    }
  }]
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

var command = personService.insertCommand({name: "Fred Jones", city: "Nowhere"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value);
  } else {
    console.log(result.errors); // prints the errors as a result of the failed PersonNameRule and ValidCityRule rules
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

var command = personService.insertCommand({name: "Freida Jones", city: "Madison"});

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value); // prints the inserted object with the assigned id
  } else {
    console.log(result.errors);
  }
});
```

Testing it out from command line:  ```node example.js```