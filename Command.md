BusinessService.createCommand

Command.extend

Inheritance the ol' fashioned way

Return new Command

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