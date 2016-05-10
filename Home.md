![peasy](https://www.dropbox.com/s/2yajr2x9yevvzbm/peasy3.png?dl=0&raw=1)

###An easy to use middle tier framework for javascript.

peasy-js is a middle tier framework that offers an extremely easy to use and flexible rules engine and was designed to address common challenges such as concurrency handling, transactional support, fault tolerance, threading, scalability, async and multiple client support, and easy testability.  It was designed to save you from countless hours of design and development time.

Here are the concerns that peasy was designed to address:

- Easy to use [validation](https://github.com/peasy/Peasy.NET/wiki/Validation-Rules)/[business rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) engine
- [Thread safety](https://github.com/peasy/Peasy.NET/wiki/Thread-Safety)
- [Scalability](https://github.com/peasy/Peasy.NET/wiki/data-proxy#scalability)
- [Concurrency](https://github.com/peasy/Peasy.NET/wiki/BusinessServiceBase#concurrency-handling)
- [Swappable](https://github.com/peasy/Peasy.NET/wiki/data-proxy#swappable-data-proxies) [data proxies](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy)
- [Async support](https://github.com/peasy/Peasy.NET/wiki/The-Asynchronous-Pipeline)
- [Multiple client support](https://github.com/peasy/Peasy.NET/wiki/Multiple-client-support)
- [Multiple deployment scenario support](https://github.com/peasy/Peasy.NET/wiki/data-proxy#multiple-deployment-scenarios)
- [Transactional support and fault tolerance](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext)
- [Easy testability](https://github.com/peasy/Peasy.NET/wiki/Testing)

### The simplest possible example

This sample requires [nodejs](https://nodejs.org).

Start by creating a directory and installing peasy-js via ```npm install peasy-js``` from within that directory.

Next create a [data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) by creating the file (personDataProxy.js) with the following content:

```javascript
// personDataProxy.js

var PersonDataProxy = function() {

  this.data = [];

  this.getById = function(id, done) {
    var person = this.data.filter((function(p) {
      return p.id === id;
    }))[0];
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
    var person = this.data.filter((function(p) {
      return p.id === data.id;
    }))[0];
    person.name = data.name;
    done(person);
  };

  this.delete = function(id, done) {
    var person = this.data.filter((function(p) {
      return p.id === id;
    }))[0];
    var index = this.data.indexOf(person);
    this.data.splice(index, 1);
    done();
  };

};

module.exports = PersonDataProxy;
```

Finally, create a [service class](https://github.com/peasy/Peasy.NET/wiki/ServiceBase) (personService.js), which exposes CRUD commands responsible for subjecting data proxy invocations to business rules before execution:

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
command.execute(function(result) {
  if (result.success) {
    console.log(result.value); // prints the inserted object with the assigned id
  }
});
```

Testing it out from command line:  ```node example.js```

Let's create a [business rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) (personNameRule.js) whose execution must be successful before the call to dataProxy.insert is invoked.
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

Testing it out (being sure to add a reference to [System.ComponentModel.DataAnnotations](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations(v=vs.110).aspx))...
```c#
var service = new PersonService(new PersonMockDataProxy());
var newPerson = new Person() { Name = "Fred Jones", City = "Madison" };
var insertResult = service.InsertCommand(newPerson).Execute();
if (insertResult.Success)
{
    Debug.WriteLine(insertResult.Value.ID.ToString());
}
else
{
    // This line will execute and print 'Name cannot be fred jones' 
    // Note that insertResult.Value will be NULL as PersonMockDataProxy.Insert did not execute due to failed rule
    Debug.WriteLine(insertResult.Errors.First()); 
}
```
Let's create one more [rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules), just for fun:
```c#
public class ValidCityRule : Peasy.Core.RuleBase
{
    private string _city;

    public ValidCityRule(string city)
    {
        _city = city;
    }

    protected override void OnValidate()
    {
        if (_city == "Nowhere")
        {
            Invalidate("Nowhere is not a city");
        }
    }
}
```
We'll associate this one with inserts too:
```c#
public class PersonService : Peasy.Core.ServiceBase<Person, int>
{
    public PersonService(IDataProxy<Person, int> dataProxy) : base(dataProxy)
    {
    }

    protected override IEnumerable<IRule> GetBusinessRulesForInsert(Person entity, ExecutionContext<Person> context)
    {
        yield return new PersonNameRule(entity.Name);
        yield return new ValidCityRule(entity.City);
    }
}
```
And test it out (being sure to add a reference to [System.ComponentModel.DataAnnotations](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations(v=vs.110).aspx))...
```c#
var service = new PersonService(new PersonMockDataProxy());
var newPerson = new Person() { Name = "Fred Jones", City = "Nowhere" };
var insertResult = service.InsertCommand(newPerson).Execute();
if (insertResult.Success)
{
    Debug.WriteLine(insertResult.Value.ID.ToString());
}
else
{
    // This line will execute and print 'Name cannot be fred jones' and 'Nowhere is not a city'
    // Note that insertResult.Value will be NULL as PersonMockDataProxy.Insert did not execute due to failed rule
    foreach (var error in insertResult.Errors)
        Debug.WriteLine(error);
}
```
Finally, let's pass in valid data and watch it be a success
```c#
var service = new PersonService(new PersonMockDataProxy());
var newPerson = new Person() { Name = "Freida Jones", City = "Madison" };
var insertResult = service.InsertCommand(newPerson).Execute();
if (insertResult.Success)
{
    Debug.WriteLine(insertResult.Value.ID.ToString()); // prints the id value assigned via PersonMockDataProxy.Insert
}
else
{
    foreach (var error in insertResult.Errors)
        Debug.WriteLine(error);
}
```
### Where's the async support??

Async support exists, we just need to wire up a few things to ensure that our code is subjected to the [asynchronous pipeline](https://github.com/peasy/Peasy.NET/wiki/The-Asynchronous-Pipeline).

Drawing from the PersonService example, let's wire up the business rules by overriding  [```GetBusinessRulesForInsertAsync```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L163):

```c#
public class PersonService : Peasy.Core.ServiceBase<Person, int>
{
    public PersonService(IDataProxy<Person, int> dataProxy) : base(dataProxy)
    {
    }

    protected override IEnumerable<IRule> GetBusinessRulesForInsert(Person entity, ExecutionContext<Person> context)
    {
        yield return new PersonNameRule(entity.Name);
        yield return new ValidCityRule(entity.City);
    }

    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForInsertAsync(Person entity, ExecutionContext<Person> context)
    {
        return GetBusinessRulesForInsert(entity, context);
    }
}
```
Notice that we simply marked the [```GetBusinessRulesForInsertAsync```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L163) override with the ```async``` keyword and marshalled the call to GetBusinessRulesForInsert.  Sometimes you might want to asynchronously [acquire data that can be shared among rules](https://github.com/peasy/Peasy.NET/wiki/servicebase#wiring-up-business-rules-that-consume-data-proxy-data) and it is within the GetBusinessRulesForInsertAsync override where this can be done.

One final step - let's add async support to the PersonNameRule (skipping async support for the city rule for the sake of brevity):
```c#
public class PersonNameRule : Peasy.Core.RuleBase
{
    private string _name;

    public PersonNameRule(string name)
    {
        _name = name;
    }

    protected override void OnValidate()
    {
        if (_name == "Fred Jones")
        {
            Invalidate("Name cannot be fred jones");
        }
    }

    protected async override Task OnValidateAsync()
    {
        OnValidate();
    }
}
```
Again, we simply marked [```OnValidateAsync```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/RuleBase.cs#L114) with the ```async``` keyword and marshaled the call to the synchronous ```OnValidate``` method.  At times you will need to [pass a data proxy to a rule](https://github.com/peasy/Peasy.NET/wiki/Business-Rules#passing-lookup-data-to-a-business-rule) and execute it asynchronously for data validation.

As for our data proxy implementation, we can use our existing mock data proxy implementation as defined earlier in this tutorial.  However, it should be noted that we *cheated* in ```PersonMockDataProxy.GetAllAsync``` by simply marking the method ```async``` and marshalling the call to ```GetAll```.  Normally, you would invoke an asynchronous [Entity Framework](https://msdn.microsoft.com/en-us/data/ef.aspx), [RavenDB](http://ravendb.net), etc. method call (example [here](https://github.com/peasy/Peasy.NET/wiki/data-proxy#sample-implementation-using-entity-framework)) or make an out-of-band async call to an HTTP/SOAP service, etc.

Testing it out ...

```c#
public async Task SaveDataAsync()
{
    var service = new PersonService(new PersonMockDataProxy());
    var newPerson = new Person() { Name = "Freed Jones", City = "Madison" };
    var insertResult = await service.InsertCommand(newPerson).ExecuteAsync();
    if (insertResult.Success)
    {
        Debug.WriteLine(insertResult.Value.ID.ToString()); // prints the id value assigned via PersonMockDataProxy.Insert
    }
}
```            