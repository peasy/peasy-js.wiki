[Command](https://github.com/Peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs) is the actor responsible for orchestrating the execution of [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively.  

Command implementations can be consumed directly or exposed via [command functions](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-functions) of your [business service](https://github.com/peasy/peasy-js/wiki/BusinessService) implementations.  

A command is executed asynchronously and accepts a callback that supplies an [ExecutionResult](https://github.com/peasy/peasy-js/wiki/ExecutionResult).  The ExecutionResult simply contains a success status, a list of potential validation errors, and optionally, a value that is the result from the command execution.  

* Sample consumption scenario
* Creating a command
       * [Consuming the Command constructor](https://github.com/peasy/peasy-js/wiki/BusinessService#returning-new-command-example)
       * [Creating a command derived from Command](https://github.com/Peasy/Peasy.NET/wiki/command#creating-a-command-derived-from-command)
* Public functions
  * [Instance](https://github.com/peasy/peasy-js/wiki/BusinessService#public-functions-instance)
  * [Static](https://github.com/peasy/peasy-js/wiki/BusinessService#public-functions-static)
* Protected functions
  * _onInitialization
  * _getRules
  * _onValidationSuccess   
* [Command execution pipeline](https://github.com/Peasy/Peasy.NET/wiki/command#command-execution-pipeline)

* [Using Command as a convenience method]()
* [ExecutionContext]()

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

Finally, the command is executed via the [```execute()```](https://github.com/peasy/peasy-js/wiki/Command#executedone-function) function, which requires a callback function that accepts the ```err``` and ```result``` parameters.  ```err``` represents handled exceptions, whereas ```result``` represents the result of the [execution pipeline](), and may contain errors (not exceptions) that were produced as a result of validation rule executions.

### Creating a command

#### Consuming the Command constructor

```javascript
var self = this;
return new Command({
  onInitialization: function(context, done) {
    // Do something here
  },
  getRules: function(context, done) {
    self.dataProxy.getById(id, function(err, item) {
      done(new CanSubmitOrderItemRule(item));
    });
  },
  onValidationSuccess: function(context, done) {
    self.dataProxy.submit(id, function(err) {
      done();
    });
  }
});

```
In this example, we expose the submitCommand function from the OrderItemService prototype.  We then take advantage of the convenient [Command]() constructor, in which we specify a couple of function implementations for (getRules and onValidationSuccess).

Notice that within the submitCommand method, we capture a self reference that can later be consumed by the returned command, as the command methods require access to the business service's data proxy.

One final note is that we have wired up a business rule method for the submit command.  This means that the call to ```datProxy.submit``` will only occur if the validation result for CanSubmitOrderItemRule is successful.

It should be noted that this approach of creating commands, while convenient, does not promote easy code reuse as do some of the other methods discussed in this section.

Below is how you can consume your command:

```javascript
var orderItemService = new OrderItemService(new OrderItemDataProxy());
var command = orderItemService.submitCommand(123);
command.execute(function(err, result) {
  // do something here
});
```

#### Creating a command derived from Command

The following example illustrates creating a reusable command that can be defined elsewhere and easily consumed by multiple business services:

```javascript
var SubmitCommand = Command.extend({
  params: ['id', 'dataProxy'],
  functions: {
    getRules: function(context, done) {
     this.dataProxy.getById(this.id, function(err, item) {
       done(new CanSubmitOrderItemRule(item));
     });
   },
   onValidationSuccess: function(context, done) {
     this.dataProxy.submit(this.id, function(err) {
       done();
     });
   }
  }
});

var OrderItemService = BusinessService.extend().service;
OrderItemService.prototype.submitCommand = function(id) {
  return new SubmitCommand(id, this.dataProxy);
};
```
In this example, we consume Command.[extend()](https://github.com/peasy/peasy-js/wiki/Command#extendoptions-object-literal) to create a reusable command.

It should be noted that the ```this``` reference refers to the command instance, and any parameters passed to the instantiation of the command will be accessible from ```this``` by name as specified in the ```params``` array.

Below is how you can consume your command:

```javascript
var orderItemService = new OrderItemService(new OrderItemDataProxy());
var command = orderItemService.submitCommand(123);
command.execute(function(err, result) {
  // do something here
});
```

If classical inheritance is your thing:

###### ES5

```javascript
var SubmitCommand = function(id, dataProxy) {
  this.id = id;
  this.dataProxy = dataProxy;
}

SubmitCommand.prototype = new Command();
SubmitCommand.prototype.getRules = function(context, done) {
  this.dataProxy.getById(this.id, function(err, item) {
    done(new CanSubmitOrderItemRule(item));
  });
};
SubmitCommand.prototype.onValidationSuccess = function(context, done) {
  this.dataProxy.submit(this.id, function(err) {
    done();
  });
};

var OrderItemService = BusinessService.extend().service;
OrderItemService.prototype.submitCommand = function(id) {
  return new SubmitCommand(id, this.dataProxy);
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

  getRules(context, done) {
    this.dataProxy.getById(this.id, function(err, item) {
      done(new CanSubmitOrderItemRule(item));
    });
  };

  onValidationSuccess(context, done) {
    this.dataProxy.submit(this.id, function(err) {
      done();
    });
  };
}

var OrderItemService = BusinessService.extend().service;
OrderItemService.prototype.submitCommand = function(id) {
  return new SubmitCommand(id, this.dataProxy);
};
```

### Public functions (instance)

#### execute(done [function])

Asynchronously executes [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.).  Accepts a callback function that supplies an [ExecutionResult]().

```javascript
var command = new SubmitCommand(123);
command.execute(function(err, result) {
  if (result.success) {
    console.log(result.value);
  } else {
    console.log(result.errors);
  }
});
```

### Public functions (static)

#### extend(options [object literal])
Accepts an object literal containing the members outlined below and returns a command implementation function:
  1. **params** (optional) represents the names of the parameters which are expected to be received as arguments to a new instance of the command (constructor function).
  2. **functions** (optional) an object literal containing the function implementations for Command that you choose to supply functionality for.
 
```javascript
var SubmitCommand = Command.extend({
  params: ['id', 'dataProxy'],
  functions: {
    getRules: function(context, done) {
     this.dataProxy.getById(this.id, function(err, item) {
       done(new CanSubmitOrderItemRule(item));
     });
   },
   onValidationSuccess: function(context, done) {
     this.dataProxy.submit(this.id, function(err) {
       done();
     });
   }
  }
});
```
In this example, we consume Command.```extend()``` to create a reusable command.

It should be noted that the ```this``` reference refers to the command instance, and any parameters passed to the instantiation of the command will be accessible from ```this``` by name as specified in the ```params``` array.

Below is how you can consume your command:

```javascript
var command = new SubmitCommand(123);
command.execute(function(err, result) {
  // do something here
});
```

If you'd like to expose your command from a business service, here's how that might look:

```javascript
var OrderItemService = BusinessService.extend().service;
OrderItemService.prototype.submitCommand = function(id) {
  return new SubmitCommand(id, this.dataProxy);
};
```

### Command execution pipeline

During command execution, initialization logic, validation and business rules, and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.) is executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding [initialization logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [wiring up business rules](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules), and [overriding default command logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#overriding-default-command-logic).  

This execution can occur synchronously or asynchronously.  Viewing the sequences for the [asynchronous pipeline](https://github.com/peasy/Peasy.NET/wiki/The-asynchronous-pipeline) can help to visualize all of this.

### Creating a command derived from Command

The easiest way to create a custom command is to inherit from [```Peasy.Core.Command```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs#L11) or [```Peasy.Core.Command<T>```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs#L95).

Inheriting from ```Peasy.Core.Command``` returns ```void``` on synchronous execution and ```Task``` on asynchronous execution via [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult).

Inheriting from ```Peasy.Core.Command<T>``` returns the object specified by ```T``` on synchronous execution and the object wrapped in a ```Task``` on asynchronous execution via [ExecutionResult](https://github.com/peasy/Peasy.NET/wiki/ExecutionResult).

Next decide whether you want to support synchronous behavior, asynchronous behavior, or [both](https://github.com/peasy/Peasy.NET/wiki/Sync-or-Async%3F).  For each [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/Command#command-execution-pipeline), there is 1 contractual and 1 optional obligation that must be made when inheriting from Command:

#### Synchronous Support:
1. Override [```OnExecute```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs#L62) - this method is invoked synchronously via [```Command.Execute```](https://github.com/peasy/Peasy.NET/wiki/Command#execute) and conditionally invoked based on the absence of any errors returned from ```GetErrors```.
2. Override [```GetErrors```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs#L81)(optional) - this method can be overridden to execute custom business rules before ```OnExecute``` is invoked.

#### Asynchronous Support:
1. Override [```OnExecuteAsync```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs#L67) - this method is invoked asynchronously via [```Command.ExecuteAsync```](https://github.com/peasy/Peasy.NET/wiki/Command#executeasync) and conditionally invoked based on the absence of any errors returned from ```GetErrorsAsync```.
2. Override [```GetErrorsAsync```](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs#L86)(optional) - this method can be overridden to execute custom business rules before ```OnExecuteAsync``` is invoked.

Here is a custom command that orchestrates the shipping of an order item:

```c#
public class ShipOrderItemCommand : Command<OrderItem>
{
    private IOrderItemDataProxy _orderItemDataProxy;
    private long _orderItemID;
    private ITransactionContext _transactionContext;
    private IInventoryItemDataProxy _inventoryDataProxy;

    public ShipOrderItemCommand(long orderItemID, IOrderItemDataProxy orderItemDataProxy, IInventoryItemDataProxy inventoryDataProxy, ITransactionContext transactionContext)
    {
        _orderItemID = orderItemID;
        _orderItemDataProxy = orderItemDataProxy;
        _inventoryDataProxy = inventoryDataProxy;
        _transactionContext = transactionContext;
    }

    private OrderItem CurrentOrderItem { get; set; }

    protected override OrderItem OnExecute()
    {
        return _transactionContext.Execute(() =>
        {
            var inventoryItem = _inventoryDataProxy.GetByProduct(CurrentOrderItem.ProductID);
            if (inventoryItem.QuantityOnHand - CurrentOrderItem.Quantity >= 0)
            {
                CurrentOrderItem.OrderStatus().SetShippedState();
                CurrentOrderItem.ShippedDate = DateTime.Now;
                inventoryItem.QuantityOnHand -= CurrentOrderItem.Quantity;
                _inventoryDataProxy.Update(inventoryItem);
            }
            else
            {
                CurrentOrderItem.OrderStatus().SetBackorderedState();
                CurrentOrderItem.BackorderedDate = DateTime.Now;
            }
            return _orderItemDataProxy.Update(CurrentOrderItem);
        });
    }

    public IEnumerable<IRule> GetRules()
    {
        yield return new CanShipOrderItemRule(CurrentOrderItem);
    }

    public override IEnumerable<ValidationResult> GetErrors()
    {
        CurrentOrderItem = _orderItemDataProxy.GetByID(_orderItemID);
        foreach (var error in GetRules().GetValidationResults())
            yield return error;
    }
}
```

In this example, the ShipOrderItemCommand is responsible for a few things.  

As part of our contractual agreement, we override the ```OnExecute``` method.  Within this method, we orchestrate decrementing inventory via the inventory data proxy and updating the status of the order item.  In the event that there is insufficient inventory, we set the state of the order item to _BackOrder_, otherwise we set it to _Shipped_.  Lastly, to provide some [fault tolerance](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext) around this orchestration, we subject the code to the [ITransactionContext.Execute](https://github.com/peasy/Peasy.NET/wiki/ITransactionContext#execute) method. 

Note that our InventoryItem DTO (retrieved via ```_inventoryDataProxy.GetByProduct```) implements [IVersionContainer](https://github.com/peasy/Peasy.NET/blob/master/Peasy/IVersionContainer.cs) to support [concurrency](https://github.com/peasy/Peasy.NET/wiki/BusinessServiceBase#concurrency-handling) handling.  In the event that the retrieved inventory item changes between the time it was retrieved and the time in which it was updated, the data proxy will not be able to locate that item on update and an exception will be raised.  It should also be noted that in this case, it is the responsibility of the inventory data proxy to attempt to update the supplied DTO based on the DTO.``ID`` and DTO.```Version``` values, as is done in [this](https://github.com/peasy/Peasy.DataProxy.InMemory/blob/master/Peasy.DataProxy.InMemory/InMemoryDataProxyBase.cs#L79) example.

We also override the ```GetErrors``` method, and return a combined list of errors specific to the order item as well as the inventory service.

Note: For brevity, the ShipOrderItemCommand supports the [synchronous pipeline](https://github.com/peasy/Peasy.NET/wiki/The-Synchronous-Pipeline) only.  You can see a full synchronous and asynchronous implementation of ShipOrderItemCommand [here](https://github.com/peasy/Samples/blob/master/Orders.com.BLL/Commands/ShipOrderItemCommand.cs).

While this example is a bit _busy_, hopefully it provides a better picture of when you'd want to create your own custom command over using the more convenient [ServiceCommand](https://github.com/peasy/Peasy.NET/wiki/ServiceCommand).

As stated previously, Command has a very specific orchestration workflow with hooks that give you opportunities to inject logic and or business rules before actual command logic execution.  However, sometimes you may want to define your own execution workflow that provides more granular orchestration steps.  In this case, you can create a custom command that implements [Peasy.Core.ICommand](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ICommand.cs) directly.

### ExecutionContext

Often times you will need to obtain data that [rules](https://github.com/peasy/Peasy.NET/wiki/Business-Rules) rely on for validation.  This same data is often needed for service command methods that require it for various reasons.  [ExecutionContext](https://github.com/peasy/Peasy.NET/blob/master/Peasy.Core/ExecutionContext.cs) is an actor who is passed through the [command execution pipeline](https://github.com/peasy/Peasy.NET/wiki/Command#command-execution-pipeline) via [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), and can carry with it data to be shared between functions throughout the command execution workflow.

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