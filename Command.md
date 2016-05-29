[Command](https://github.com/Peasy/Peasy.NET/blob/master/Peasy.Core/Command.cs) is the actor responsible for orchestrating the execution of [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.), respectively.  

Command implementations can be consumed directly or exposed via [command functions](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-functions) of your [business service](https://github.com/peasy/peasy-js/wiki/BusinessService) implementations.  

A command is executed asynchronously and accepts a callback that supplies an [ExecutionResult](https://github.com/peasy/peasy-js/wiki/ExecutionResult).  The ExecutionResult simply contains a success status, a list of potential validation errors, and optionally, a value that is the result from the command execution.  

* Public functions
  * [Instance](https://github.com/peasy/peasy-js/wiki/BusinessService#public-functions-instance)
  * [Static](https://github.com/peasy/peasy-js/wiki/BusinessService#public-functions-static)
* [Command execution pipeline](https://github.com/Peasy/Peasy.NET/wiki/command#command-execution-pipeline)
* [Creating a command derived from Command](https://github.com/Peasy/Peasy.NET/wiki/command#creating-a-command-derived-from-command)

### Public functions (instance)

#### execute(done)

Asynchronously executes [initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), [validation and business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) execution, and command logic ([data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) invocations, workflow logic, etc.).

### Public functions (static)

#### extend(options)
Accepts an object literal containing the members outlined below and returns a command implementation function:
  1. **params** (optional) represents the names of the parameters which are expected to be received as arguments to a new instance of the command (constructor function).
  2. **functions** (optional) an object literal containing the function implementations for Command that you choose to supply functionality for.
 
```javascript
var result = BusinessService.extend({
  params: ['dataProxy'],
  functions: {
    _getRulesForInsert: function(data, context, done) {
      console.log("DATA PROXY", this.dataProxy);
      done(new SomeRuleForInsertValidation(data));
    },
    _getRulesForInsert: function(data, context, done) {
      done(new SomeRuleForUpdateValidation(data, this.dataProxy));
    }
  }
});

console.log(result); // prints -> { createCommand: [Function], service: [Function] }
```

In the above example, an invocation of BusinessService.```extend``` accepts an object literal containing ```params``` and ```functions```. 

Notice that the result from the invocation results in an object literal containing the following functions:
  1. [createCommand()]() - allows you to easily extend your business services by dynamically exposing [custom command](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-command-methods) functions on your behalf in a [chainable]() fashion.
  2. service() - the actual business service implementation (constructor function). 

Below illustrates consuming the created service by instantiating it and supplying it with the personDataProxy.  Because a param of ```dataProxy``` was specified, the personDataProxy will be accessible from within your function implementations via the dataProxy member of the business service instance (```this.dataProxy```):

```javascript
var personDataProxy = new PersonDataProxy();
var PersonService = result.service;
var personService = new PersonService(personDataProxy);

var command = personService.insertCommand({name: "Django Reinhardt"});
command.execute(function...
```


### Command execution pipeline

During command execution, initialization logic, validation and business rules, and command logic ([data proxy](https://github.com/peasy/Peasy.NET/wiki/Data-Proxy) invocations, workflow logic, etc.) is executed in a specific order (or sometimes not at all).  Through protected members of [ServiceBase](https://github.com/peasy/Peasy.NET/wiki/ServiceBase), you have the opportunity to manipulate the execution pipeline by adding [initialization logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#providing-initialization-logic), [wiring up business rules](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#wiring-up-business-rules), and [overriding default command logic](https://github.com/peasy/Peasy.NET/wiki/ServiceBase#overriding-default-command-logic).  

This execution can occur synchronously or asynchronously.  Viewing the sequences for the [synchronous pipeline](https://github.com/peasy/Peasy.NET/wiki/The-synchronous-pipeline) and [asynchronous pipeline](https://github.com/peasy/Peasy.NET/wiki/The-asynchronous-pipeline) can help to visualize all of this.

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


* [Execution Context](https://github.com/peasy/peasy-js/wiki/BusinessService#executioncontext)

### Execution Context

Often times you will need to obtain data that [rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) rely on for validation.  This same data is often needed for service command methods that require it for various reasons.  The execution context is passed through the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline) and can carry data with it to be shared between functions throughout the command execution workflow.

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

In this example, we have overridden [```BusinessService.GetBusinessRulesForUpdate```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L171) to subject a rule to our [synchronous command execution pipeline](https://github.com/peasy/peasy-js/wiki/The-synchronous-pipeline).  We can see that the rule requires the current state of the requested order item.  We also have overridden  [```BusinessService.Update```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L455) (invoked by [```BusinessService.UpdateCommand```](https://github.com/peasy/peasy-js/wiki/BusinessService#updatecommand) to supply additional functionality that occurs on update).  

There are two things to notice here.  First we retrieve an order item from our data proxy and assign to [```ExecutionContext.CurrentEntity```] (https://github.com/peasy/peasy-js/blob/master/Peasy.Core/ExecutionContext.cs#L7) in our overridden ```GetBusinessRulesForUpdate``` method.  In addition, we retrieve the order item from the execution context in our overridden ```BusinessService.Update``` method.  In this example, the execution context allowed us to minimize our hits to the data store by sharing state between methods in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).

In addition to ```ExecutionContext.CurrentEntity```, the execution context exposes a [```Data```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/ExecutionContext.cs#L8) property of type ```IDictionary<string, object>``` which allows the sharing of any kind of data between methods in the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline).