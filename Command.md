[Command](https://github.com/peasy/peasy-js/blob/master/src/command.js) is the actor responsible for orchestrating the execution of [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively.  

Command implementations can be consumed directly or exposed via [command functions](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-functions) of your [business service](https://github.com/peasy/peasy-js/wiki/BusinessService) implementations.  

A command is executed asynchronously and accepts a callback that supplies an [ExecutionResult](https://github.com/peasy/peasy-js/wiki/ExecutionResult).  The ExecutionResult contains a success status, a list of potential validation errors, and optionally, a value that is the result from the command execution.  

* [Sample consumption scenario](https://github.com/peasy/peasy-js/wiki/Command#sample-consumption-scenario)
* [Creating a command](https://github.com/peasy/peasy-js/wiki/Command#creating-a-command)
  * [Via the Command constructor](https://github.com/peasy/peasy-js/wiki/Command#via-the-command-constructor)
  * [Derived from Command](https://github.com/peasy/peasy-js/wiki/Command#creating-a-command-derived-from-command)
* [Consuming a command](https://github.com/peasy/peasy-js/wiki/Command#consuming-a-command)
* [Testing a command](https://github.com/peasy/peasy-js/wiki/Command#testing-a-command)
* Public functions
  * [Instance](https://github.com/peasy/peasy-js/wiki/Command#public-functions-instance)
  * [Static](https://github.com/peasy/peasy-js/wiki/Command#public-functions-static)
* [Command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline)
* [Execution Context](https://github.com/peasy/peasy-js/wiki/Command#execution-context)
* [Exposing commands from a business service](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-functions)

### Sample consumption scenario
```javascript
var customer = { name:  "Frank Zappa" };
var dataProxy = new CustomerDataProxy();
var command = new InsertCustomerCommand(customer, dataProxy);

command.execute(function(err, result) {
  if (result.success) {
    customer = result.value;
  } else {
    console.log(result.errors);
  }
});
```
In the above example, an instance of an insert customer command is created that is responsible for performing an insert against the supplied data proxy in the event of successful [validation rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution.  

Finally, the command is executed via the [```execute()```](https://github.com/peasy/peasy-js/wiki/Command#executefunction) function, which requires a callback function that accepts the ```err``` and ```result``` parameters. 

 ```err``` represents handled exceptions, whereas ```result``` represents the result of the [execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), and may contain errors (not exceptions) that were produced as a result of [rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) executions.

### Creating a command
  
Below are common ways to create commands:

##### SubmitCommand

#### Via the Command constructor

Creating a command via the Command constructor is a simple way to [expose command logic](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-functions) from your business services.  Creating a command in this fashion typically favors convenience over reusability.

To create a command:
* Import or reference peasy-js.[Command](https://github.com/peasy/peasy-js/blob/master/src/command.js) from [peasy.js](https://github.com/peasy/peasy-js/blob/master/src/peasy.js).
* Create an instance of a command by invoking the Command constructor and supply an object  containing the following functions:
    - **[_onInitialization()](https://github.com/peasy/peasy-js/wiki/Command#_oninitializationcallback)** (optional) - The first function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
    - **[_getRules()](https://github.com/peasy/peasy-js/wiki/Command#_getrulescallback)** (optional) - The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
    - **[_onValidationSuccess()](https://github.com/peasy/peasy-js/wiki/Command#_onvalidationsuccesscallback)** (optional) - The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).

```javascript
var submitCommand = new Command({
  _onInitialization: function(context, done) {
    // do something
    done();
  },
  _getRules: function(context, done) {
    dataProxy.getById(id, function(err, item) {
      done(new CanSubmitOrderItemRule(item));
    });
  },
  _onValidationSuccess: function(context, done) {
    dataProxy.submit(id, function(err) {
      done();
    });
  }
});
```
In this example, we take advantage of the Command ```constructor```, in which we provide function implementations for ```_onInitialization```, ```_getRules```, and ```_onValidationSuccess```, respectively.  It should be noted that providing function implementations for each of these functions is optional.

Note that we have wired up a business rule method for the command.  As a result, the call to dataProxy.```submit``` will only occur if the validation result for ```CanSubmitOrderItemRule``` is successful.

You can view how to consume the SubmitCommand [here](https://github.com/peasy/peasy-js/wiki/Command#consuming-a-command).

#### Creating a command derived from Command

To create a command:
* Import or reference peasy-js.[Command](https://github.com/peasy/peasy-js/blob/master/src/command.js) from [peasy.js](https://github.com/peasy/peasy-js/blob/master/src/peasy.js).
* Create a constructor function by invoking [```Command.extend()```](https://github.com/peasy/peasy-js/wiki/Command#extendoptions-object) and supply an object containing the following configuration:
  - **params** (optional) - represents an array of strings representing the arguments expected to be passed to the constructor of a command.
  - **functions** (optional) - an object  containing the functions below
    - **[_onInitialization()](https://github.com/peasy/peasy-js/wiki/Command#_oninitializationcallback)** (optional) - The first function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
    - **[_getRules()](https://github.com/peasy/peasy-js/wiki/Command#_getrulescallback)** (optional) - The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
    - **[_onValidationSuccess()](https://github.com/peasy/peasy-js/wiki/Command#_onvalidationsuccesscallback)** (optional) - The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
   
```javascript
var SubmitCommand = Command.extend({
  params: ['id', 'dataProxy'],
  functions: {
    _getRules: function(context, done) {
      this.dataProxy.getById(this.id, function(err, item) {
        done(new CanSubmitOrderItemRule(item));
      });
    },
    _onValidationSuccess: function(context, done) {
      this.dataProxy.submit(this.id, function(err) {
        done();
      });
    }
  }
});
```

In this example, we consume Command.[extend()](https://github.com/peasy/peasy-js/wiki/Command#extendoptions-object) to create a reusable command.  Using this approach saves you from having to apply classical inheritance techniques if you aren't comfortable using them.

It should be noted that the ```this``` reference within the function implementations refers to the command instance, and any parameters passed to the instantiation of the command will be accessible from ```this``` by name as specified in the ```params``` array (ex. ```id```, ```dataProxy```).

Also note that we have wired up a business rule method for the command.  As a result, the call to dataProxy.```submit``` will only occur if the validation result for ```CanSubmitOrderItemRule``` is successful.

If classical inheritance is your thing:

###### ES5

```javascript
var SubmitCommand = function(id, dataProxy) {
  this.id = id;
  this.dataProxy = dataProxy;
}

SubmitCommand.prototype = new Command();
SubmitCommand.prototype._getRules = function(context, done) {
  this.dataProxy.getById(this.id, function(err, item) {
    done(new CanSubmitOrderItemRule(item));
  });
};
SubmitCommand.prototype._onValidationSuccess = function(context, done) {
  this.dataProxy.submit(this.id, function(err) {
    done();
  });
};
```

###### ES6

```javascript
class SubmitCommand extends Command {
  constructor(id, dataProxy) {
    super();
    this.id = id;
    this.dataProxy = dataProxy;
  }

  _getRules(context, done) {
    this.dataProxy.getById(this.id, function(err, item) {
      done(new CanSubmitOrderItemRule(item));
    });
  };

  _onValidationSuccess(context, done) {
    this.dataProxy.submit(this.id, function(err) {
      done();
    });
  };
}
```

You can view how to consume the SubmitCommand [here](https://github.com/peasy/peasy-js/wiki/Command#consuming-a-command).

##### Consuming a command

```javascript
var itemId = 5;
var dataProxy = new OrderItemDatabaseProxy();
var command = new SubmitCommand(itemId, dataProxy);

command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value);
  } else {
    console.log(result.errors);
  }
}
```

In this example, we instantiate the SubmitCommand, supplying it with an id and [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy).  We then execute it and consume the returned result.

Note that ```err``` represents handled exceptions, whereas ```result``` represents the result of the [execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), and may contain errors (not exceptions) that were produced as a result of [rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) executions.

### Testing a command

Here is how you might test the [SubmitCommand](https://github.com/peasy/peasy-js/wiki/Command#submitcommand) using [Jasmine](https://jasmine.github.io/):

```javascript
  describe("SubmitCommand", function() {
    var orderItem = { id: 1, itemId: 1234, quantity: 4 };
    var dataProxy = {
      getById: function(id, done) {
        done(null, orderItem);
      },
      submit: function(id, done) {
        done();
      }
    }

    it("submits the order item when the configured rule evaluates to true", function() {
      CanSubmitOrderItemRule.prototype._onValidate = function(done) {
        done();
      };
      var command = new SubmitCommand(1, dataProxy);
      command.execute((err, result) => {
        expect(result.success).toEqual(true);
      });
    });

    it("does not submit the order item when the configured rule evaluates to false", function() {
      CanSubmitOrderItemRule.prototype._onValidate = function(done) {
        this._invalidate('cannot submit order item');
        done();
      };
      var command = new SubmitCommand(1, dataProxy);
      command.execute((err, result) => {
        expect(result.success).toEqual(false);
      });
    });
  });
```

The above code tests how to make the command execution pass and fail by manipulating the configured [rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules).  

Notice that we simply stubbed the ```_onValidate()``` function of the ```CanSubmitOrderItemRule``` in each test to manipulate the execution flow.

### Public functions (instance)

#### execute(callback)

Asynchronously executes [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.).  Accepts a callback function that supplies an [ExecutionResult]().

### Public functions (static)

#### extend(callback)
Accepts an object  containing the members outlined below and returns a command constructor function:
- **params** (optional) - represents an array of strings representing the arguments expected to be passed to the constructor of a command.
- **functions** (optional) - an object  containing the functions below
  - **[_onInitialization()](https://github.com/peasy/peasy-js/wiki/Command#_oninitializationcallback)** (optional) - The first function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
  - **[_getRules()](https://github.com/peasy/peasy-js/wiki/Command#_getrulescallback)** (optional) - The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).
  - **[_onValidationSuccess()](https://github.com/peasy/peasy-js/wiki/Command#_onvalidationsuccesscallback)** (optional) - The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).

You can view how to use Command.extend() [here](https://github.com/peasy/peasy-js/wiki/Command#creating-a-command-derived-from-command).

### Command execution pipeline

During command execution, initialization logic, [validation and business rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules), and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.) is executed in a specific order (or sometimes not at all).  

The following functions all participate in the command execution pipeline, and offer hooks into them when [creating commands](https://github.com/peasy/peasy-js/wiki/Command#creating-a-command).

##### _onInitialization(callback)
 
The first function to execute in the command execution pipeline, represents the function that will be invoked before rule evaluations.  This function allows you to initialize your data with required fields, timestamps, etc.  You can also inject cross cutting concerns such as logging and instrumentation here as well.

##### _getRules(callback)
The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that returns rule(s) for rule evaluations.  This function allows you to supply a single or multiple [rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) either via an array of rules or [rule chaining](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#chaining-business-rules).

##### _onValidationSuccess(callback)
The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked upon successful execution of rules.  This function allows you to perform workflow logic, [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) communications, or any other business logic that you have to perform as a functional unit of work.

![command execution pipeline](https://www.dropbox.com/s/wleo7d1hbsykdwa/peasy-js-execution-pipeline.png?dl=0&raw=1)

### Execution Context

Often times you will need to obtain data that [rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) rely on for validation.  This same data is often needed for functions that participate in the [command  execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline) for various reasons.  

The execution context is an object that is passed through the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline) and can carry with it data to be shared between functions throughout the command execution workflow.

Here's what this might look like in an UpdateCustomerCommand:

```javascript
var UpdateCustomerCommand = Command.extend({
  params: ['customerId', 'dataProxy'],
  functions: 
  {
    _getRules: function(context, done) {
      this.dataProxy.getById(this.customerId, function(err, customer) {
        context.currentCustomer = customer;
        done(new ValidAgeRule(person));
      });
    },
    _onValidationSuccess: function(context, done) {
      var customer = context.currentCustomer;
      this.dataProxy.update(customer, function(err, updatedCustomer) {
        done(null, updatedCustomer);
      });
    }
  }
});
```

In this example, we have configured the ```UpdateCustomerCommand``` to subject the current customer in our data store to the ```ValidAgeRule``` before we perform an update against our data store.  

There are two points of interest here:  

First we retrieved a customer from our data proxy in our ```_getRules``` function implementation.  We then assigned it to the execution context and passed it as an argument to the ```ValidAgeRule```.

In addition, we retrieved the customer object from the execution context in our ```_onValidationSuccess``` function implementation.  

In this example, the execution context allowed us to minimize our hits to the data store by sharing state between functions in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).