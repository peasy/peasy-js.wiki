[Command](https://github.com/Peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs) is the actor responsible for orchestrating the execution of [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively.  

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
* [ExecutionContext](https://github.com/peasy/peasy-js/wiki/Command#executioncontext)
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

Finally, the command is executed via the [```execute()```](https://github.com/peasy/peasy-js/wiki/Command#executedone-function) function, which requires a callback function that accepts the ```err``` and ```result``` parameters. 

 ```err``` represents handled exceptions, whereas ```result``` represents the result of the [execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), and may contain errors (not exceptions) that were produced as a result of validation rule executions.

### Creating a command
  
Below are common ways to create commands:

##### SubmitCommand

#### Via the Command constructor

Creating a command via the Command constructor is a simple way to [expose command logic](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-functions) from your business services.  Creating a command in this fashion typically favors convenience over reusability.

To create a command:
* Import or reference peasy-js.[Command](https://github.com/peasy/peasy-js/blob/master/src/command.js)
* Create an instance of a command by invoking the Command constructor and supply an object  containing the following functions:
    - **onInitialization** (optional) - The first function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked before rule evaluations.  This function allows you to initialize your data with required fields, timestamps, etc.  You can also inject cross cutting concerns such as logging and instrumentation here as well.
    - **getRules** (optional) - The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that returns rule(s) for rule evaluations.  This function allows you to supply a single or multiple [rules]() either via an array of rules or [rule chaining](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#chaining-business-rules).
    - **onValidationSuccess** (optional) - The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked upon successful execution of rules.  This function allows you to perform workflow logic, [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) communications, or any other business logic that you have to perform as a functional unit of work.

```javascript
var submitCommand = new Command({
  onInitialization: function(context, done) {
    // do something
    done();
  },
  getRules: function(context, done) {
    dataProxy.getById(id, function(err, item) {
      done(new CanSubmitOrderItemRule(item));
    });
  },
  onValidationSuccess: function(context, done) {
    dataProxy.submit(id, function(err) {
      done();
    });
  }
});
```
In this example, we take advantage of the Command ```constructor```, in which we provide function implementations for ```onInitialization```, ```getRules```, and ```onValidationSuccess```, respectively.  It should be noted that providing function implementations for each of these functions is optional.

Note that we have wired up a business rule method for the command.  As a result, the call to dataProxy.```submit``` will only occur if the validation result for ```CanSubmitOrderItemRule``` is successful.

You can view how to consume the SubmitCommand [here](https://github.com/peasy/peasy-js/wiki/Command#consuming-a-command).

#### Creating a command derived from Command

To create a command:
* Import or reference peasy-js.[Command](https://github.com/peasy/peasy-js/blob/master/src/command.js)
* Create a constructor function by invoking [```Command.extend()```](https://github.com/peasy/peasy-js/wiki/Command#extendoptions-object), and supply an object containing the following configuration:
  - **params** (optional) - represents an array of strings representing the named arguments expected to be passed to the constructor of a command.
  - **functions** (optional) - an object  containing the functions below
    - **_onInitialization** (optional) - The first function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked before rule evaluations.
    - **_getRules** (optional) - The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that returns rule(s) for rule evaluations.
    - **_onValidationSuccess** (optional) - The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked upon successful execution of rules.
   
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

Note that ```err``` ...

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

#### execute(done [function])

Asynchronously executes [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.).  Accepts a callback function that supplies an [ExecutionResult]().

### Public functions (static)

#### extend(options [object])
Accepts an object  containing the members outlined below and returns a command implementation function:
- **params** (optional) - represents an array of strings representing the named arguments expected to be passed to the constructor of a command.
  - **functions** (optional) - an object  containing the functions below
    - **_onInitialization** (optional) - The first function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked before rule evaluations.
    - **_getRules** (optional) - The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that returns rule(s) for rule evaluations.
    - **_onValidationSuccess** (optional) - The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked upon successful execution of rules.

You can view how to use Command.extend() [here](https://github.com/peasy/peasy-js/wiki/Command#creating-a-command-derived-from-command)

### Command execution pipeline

During command execution, initialization logic, [validation and business rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules), and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.) is executed in a specific order (or sometimes not at all).  

The following functions all participate in the command execution pipeline, and offer hooks into them when [creating commands](https://github.com/peasy/peasy-js/wiki/Command#creating-a-command).

##### _onInitialization
 
The first function to execute in the command execution pipeline, represents the function that will be invoked before rule evaluations.  This function allows you to initialize your data with required fields, timestamps, etc.  You can also inject cross cutting concerns such as logging and instrumentation here as well.

##### _getRules
The second function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that returns rule(s) for rule evaluations.  This function allows you to supply a single or multiple [rules]() either via an array of rules or [rule chaining](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#chaining-business-rules).

##### _onValidationSuccess
The third function to execute in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), represents the function that will be invoked upon successful execution of rules.  This function allows you to perform workflow logic, [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) communications, or any other business logic that you have to perform as a functional unit of work.

Viewing the sequence for the [asynchronous pipeline](https://github.com/peasy/Peasy.NET/wiki/The-asynchronous-pipeline) can help to visualize this.

Through protected members of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding [initialization logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [wiring up business rules](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules), and [overriding default command logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#overriding-default-command-logic). 

### ExecutionContext

Often times you will need to obtain data that [rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) rely on for validation.  This same data is often needed for service command methods that require it for various reasons.  [ExecutionContext](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ExecutionContext.cs) is an actor who is passed through the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline) via [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), and can carry with it data to be shared between functions throughout the command execution workflow.

Here's what this might look like in an OrderItemService:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForUpdate(OrderItem entity, ExecutionContext<OrderItem> context)
{
    var item = base.DataProxy.GetByID(entity.ID);
    context.CurrentEntity = item;
    yield return new ValidOrderItemStatusForUpdateRule(item);
}

protected override OrderItem Update(OrderItem entity, ExecutionContext<OrderItem> context)
{
    var current = context.CurrentEntity;
    entity.RevertNonEditableValues(current);
    return base.DataProxy.Update(entity);
}
```

In this example, we have overridden [```ServiceBase.GetBusinessRulesForUpdate```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L171) to subject a rule to our [synchronous command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/The-synchronous-pipeline).  We can see that the rule requires the current state of the requested order item.  We also have overridden  [```ServiceBase.Update```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ServiceBase.cs#L455) (invoked by [```ServiceBase.UpdateCommand```](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#updatecommand) to supply additional functionality that occurs on update).  

There are two things to notice here.  First we retrieve an order item from our data proxy and assign to [```ExecutionContext.CurrentEntity```] (https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ExecutionContext.cs#L7) in our overridden ```GetBusinessRulesForUpdate``` method.  In addition, we retrieve the order item from the execution context in our overridden ```ServiceBase.Update``` method.  In this example, the execution context allowed us to minimize our hits to the data store by sharing state between methods in the [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/Command#command-execution-pipeline).

In addition to ```ExecutionContext.CurrentEntity```, the execution context exposes a [```Data```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ExecutionContext.cs#L8) property of type ```IDictionary<string, object>``` which allows the sharing of any kind of data between methods in the [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/Command#command-execution-pipeline).