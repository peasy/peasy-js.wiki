[BusinessService](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs) is the main actor within the  peasy-js framework.  A concrete implementation becomes what is called a _service class_, and exposes [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) and other [command](https://github.com/peasy/peasy-js/wiki/Command) methods (defined by you).

BusinessSerice is responsible for exposing [commands] (https://github.com/peasy/peasy-js/wiki/ServiceCommand) that subject [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) operations (and other logic) to business and validation [rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules) rules via the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/command#command-execution-pipeline) before execution.  

The commands returned by the methods can be asynchronously consumed in a [thread-safe](https://github.com/peasy/peasy-js/wiki/Thread-Safety) manner by [multiple clients](https://github.com/peasy/peasy-js/wiki/Multiple-client-support).  You can think of a an implementation of BusinessService as a [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) command factory.  

* [Sample consumption scenario](https://github.com/peasy/peasy-js/wiki/BusinessService#sample-consumption-scenario)
* [Public methods](https://github.com/peasy/peasy-js/wiki/BusinessService#public-methods)
* [Creating a business service](https://github.com/peasy/peasy-js/wiki/BusinessService#creating-a-business-service)
* [Wiring up business rules](https://github.com/peasy/peasy-js/wiki/BusinessService#wiring-up-business-rules)
* [Wiring up multiple business rules](https://github.com/peasy/peasy-js/wiki/BusinessService#wiring-up-multiple-business-rules)
* [Wiring up business rules that consume data proxy data](https://github.com/peasy/peasy-js/wiki/BusinessService#wiring-up-business-rules-that-consume-data-proxy-data)
* [Providing initialization logic](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic)
* [Overriding default command logic](https://github.com/peasy/peasy-js/wiki/BusinessService#overriding-default-command-logic)
* [Exposing new service command methods](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-new-service-command-methods)
* [Exposing a service command method that returns a ServiceCommand instance](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-a-service-command-method-that-returns-a-servicecommand-instance)
* [Exposing a service command method that returns a custom ICommand implementation](https://github.com/peasy/peasy-js/wiki/BusinessService#exposing-a-service-command-method-that-returns-a-custom-icommand-implementation)
* [ExecutionContext](https://github.com/peasy/peasy-js/wiki/BusinessService#executioncontext)
* [Manipulating validation and business rule execution](https://github.com/peasy/peasy-js/wiki/BusinessService#manipulating-validation-and-business-rule-execution)

### Sample consumption scenario

```javascript
var service = new CustomerService(new CustomerHttpDataProxy());
var customer = { name:  "Frank Zappa" };
var command = service.insertCommand(customer);

command.execute(function(err, result) {
  if (result.success) {
    customer = result.value;
  } else {
    console.log(result.errors);
  }
});
```
### Public methods

#### [getByIdCommand](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L345)
Accepts the id of the entity that you want to query and returns a constructed command.  The returned command from ```getByIdCommand``` invokes the following methods of BusinessService upon execution in the order specified below:
  1. **_onGetByIdCommandInitialization** for custom initialization logic
  2. **_getRulesForGetById** for business and validation rule retrieval
  3. **_getById** on successful validation of rules.

The command subjects the supplied id to validation and business rules (if any) before marshaling the call to the injected data proxy's [getById](https://github.com/peasy/peasy-js/wiki/Data-Proxy#getbyidid-callback) function.

#### [getAllCommand](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L362)
Returns a command that delivers all values from a data source and is especially useful for lookup data. The returned command from ```getAllCommand``` invokes the following methods of BusinessService upon execution in the order specified below:
  1. **_onGetAllCommandInitialization** for custom initialization logic
  2. **_getRulesForGetAll** for business and validation rule retrieval
  3. **_getAll** on successful validation of rules.

The command invokes validation and business rules (if any) before marshaling the call to the injected data proxy's [getAll](https://github.com/peasy/peasy-js/wiki/Data-Proxy#getallcallback) function.

#### [insertCommand](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L379)
Accepts an object that you want inserted into a data store and returns a constructed command.  The returned command from ```insertCommand``` invokes the following methods of BusinessService upon execution in the order specified below:
  1. **_onInsertCommandInitialization** for custom initialization logic
  2. **_getRulesForInsert** for business and validation rule retrieval
  3. **_insert** on successful validation of rules.

The command subjects the supplied object to validation and business rules (if any) before marshaling the call to the injected data proxy's [insert](https://github.com/peasy/peasy-js/wiki/Data-Proxy#insertobject-callback) function.

#### [updateCommand](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L379)
Accepts an object that you want updated within a data store and returns a constructed command.  The returned command from ```updateCommand``` invokes the following methods of BusinessService upon execution in the order specified below:
  1. **_onUpdateCommandInitialization** for custom initialization logic
  2. **_getRulesForUpdate** for business and validation rule retrieval
  3. **_update** on successful validation of rules.

The command subjects the supplied object to validation and business rules (if any) before marshaling the call to the injected data proxy's [update](https://github.com/peasy/peasy-js/wiki/Data-Proxy#updateobject-callback) function.

#### [destroyCommand](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L414)
Accepts the id of the entity that you want to delete from the data store and returns a constructed command.  The returned command from ```destroyCommand``` invokes the following methods of BusinessService upon execution in the order specified below:
  1. **_onDestroyCommandInitialization** for custom initialization logic
  2. **_getRulesForDestroy** for business and validation rule retrieval
  3. **_destroy** on successful validation of rules.

The command subjects the supplied id to validation and business rules (if any) before marshaling the call to the injected data proxy's [destroy](https://github.com/peasy/peasy-js/wiki/Data-Proxy#destroyid-callback) function.

### Creating a business service

To create a business service:
* Import or reference peasy-js.BusinessService
* Create a constructor function by invoking [```BusinessService.extend()```](), and supply the following configuration:
  - **params** (optional) - represents an array of strings of the named arguments expected to be passed to the constructor of a rule.
  - **functions** (optional) - represents an array of object literals containing the BusinessService functions to override, and a function implementation associated with each override.  Here is the general format:
```javascript 
  [{ 'getRulesForInsert', function(person, context, done) { // logic to return rules to be invoked before data proxy insert } }]
```
                          
  - **onValidate** (required) - represents the function that will be invoked by the rules engine. 
    - Invoke [```__invalidate()```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/RuleBase.cs#L123) if the rule does not pass.
    - Invoke the supplied ```done()``` method (required).

Here is a sample rule implementation.  The ValidCityVerificationRule simply checks that the supplied city argument is 'New York', 'Rome', 'Paris', 'London', or 'Tokyo'.

```javascript
var Rule = require('peasy-js').Rule; // commonjs
var Rule = peasy-js.Rule; // browser

var ValidCityVerificationRule = Rule.extend({
  association: "city",
  params: ['city'],
  onValidate: function(done) {
    var validCities = ['New York', 'Rome', 'Paris', 'London', 'Tokyo'];
    if (validCities.indexOf(this.city) === -1) {
      this.__invalidate("The city specified is invalid.");
    }
    done();
  }
});

module.exports = ValidCityVerificationRule; // commonjs
```

If classical inheritance is your thing:

###### ES5

```javascript
var Rule = require('peasy-js').Rule;

var ValidCityVerificationRule = function(city) {
  Rule.call(this, { association: "city "});
  this.city = city;
};

ValidCityVerificationRule.prototype = new Rule();
ValidCityVerificationRule.prototype.__onValidate = function(done) {
  var validCities = ['New York', 'Rome', 'Paris', 'London', 'Tokyo'];
  if (validCities.indexOf(this.city) === -1) {
    this.__invalidate("The city specified is invalid.");
  }
  done();
};

module.exports = ValidCityVerificationRule;
```

###### ES6

```javascript
var Rule = require('peasy-js').Rule;

class ValidCityVerificationRule extends Rule {
  constructor(city) {
    super();
    this.association = "city";
    this.city = city;
  }
  
  __onValidate(done) {
    var validCities = ['New York', 'Rome', 'Paris', 'London', 'Tokyo'];
    if (validCities.indexOf(this.city) === -1) {
      this.__invalidate("The city specified is invalid.");
    }
    done(); 
  }
}

module.exports = ValidCityVerificationRule;

To create a business service, you must inherit from the abstract classes [Peasy.Core.BusinessService](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs) or [Peasy.BusinessService](https://github.com/peasy/peasy-js/wiki/BusinessService).  There are 3 contractual obligations to fulfill when inheriting from one of these classes:

1. Create a [DTO](https://github.com/peasy/peasy-js/wiki/Data-Transfer-Object-(DTO)) - your DTO will define an ID property which will need to be specified as the ```TKey``` generic parameter.
2. Create a [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy) that implements [```IDataProxy<T, TKey>```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/IDataProxy.cs) or by creating a data proxy that inherits from one of [these](https://github.com/peasy/peasy-js/wiki/Data-Proxy#available-concrete-implementations) classes.
3. Create a class that inherits BusinessService, specify the DTO (```T```) and ID (```TKey```) as the generic type arguments, respectively, and require the data proxy as a constructor argument, passing it to the base class constructor.

Here's an example:
```c#
public class CustomerService : Peasy.Core.BusinessService<Customer, int>
{
    public CustomerService(Peasy.Core.IDataProxy<Customer, int> dataProxy) : base(dataProxy)
    {
    }
}
```
The CustomerService class inherits from [Peasy.Core.BusinessService](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs), specifying the ```Customer``` DTO as the ```T ``` argument and an ```int``` for the ```TKey``` argument.  Specifying these values creates strongly typed command method signatures.  In addition, a required constructor argument of ```IDataProxy<Customer, int>``` must be passed to the constructor of BusinessService.

### Wiring up business rules

[Peasy.Core.BusinessService](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs) and [Peasy.BusinessService](https://github.com/peasy/peasy-js/wiki/BusinessService) expose commands for invoking create, retrieve, update, and delete (CRUD) operations against the injected [data proxies] (https://github.com/peasy/peasy-js/wiki/Data-Proxy).  These operations ensure that all validation and business rules are valid before marshaling the call to their respective data proxy CRUD operations.

For example, we may want to ensure that new customers and existing customers are subjected to an age verification check before successfully persisting it into our data store entity.  

Let's consume the [CustomerAgeVerificationRule](https://github.com/peasy/peasy-js/wiki/Business-Rules#creating-a-business-rule), here's how that looks:
```c#
public class CustomerService : BusinessService<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    // Synchronous support
    protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
    {
        yield return new CustomerAgeVerificationRule(entity.BirthDate);
    }

    // Synchronous support
    protected override IEnumerable<IRule> GetBusinessRulesForUpdate(Customer entity, ExecutionContext<Customer> context)
    {
        yield return new CustomerAgeVerificationRule(entity.BirthDate);
    }

    // Asynchronous support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForInsertAsync(Customer entity, ExecutionContext<Customer> context)
    {
        return new CustomerAgeVerificationRule(entity.BirthDate).ToArray();
    }

    // Asynchronous support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForUpdateAsync(Customer entity, ExecutionContext<Customer> context)
    {
        return new CustomerAgeVerificationRule(entity.BirthDate).ToArray();
    }
}
```

In the following example, we simply override the [```GetBusinessRulesForInsert```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L155) and [```GetBusinessRulesForUpdate```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L171) methods and provide the rule(s) that we want to pass validation before marshaling the call to the [data proxy](https://github.com/peasy/peasy-js/wiki/Data-Proxy).  

What we've essentially done is inject business rules into the [thread-safe](https://github.com/peasy/peasy-js/wiki/Thread-Safety) [service command] (https://github.com/peasy/peasy-js/wiki/ServiceCommand) [synchronous execution pipeline](https://github.com/peasy/peasy-js/wiki/The-synchronous-pipeline), providing clarity as to what business rules are executed for each type of CRUD operation.

Also note that we have overridden [```GetBusinessRulesForInsertAsync```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L163) and [```GetBusinessRulesForUpdateAsync```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L179).  In this example, these async methods don't acquire any data asynchronously to pass to the rules as they do [here](https://github.com/peasy/peasy-js/wiki/servicebase#wiring-up-business-rules-that-consume-data-proxy-data), however, it is important that these be wired up when you want your rules to be subjected to the [asynchronous pipeline](https://github.com/peasy/peasy-js/wiki/The-asynchronous-pipeline).

### Wiring up multiple business rules

There's really not much difference between returning one or multiple business rules.  Because the GetBusinessRulesForCRUD methods return ```IEnumerable<IRule>```, simply return rules sequentially via ```yield return```, or construct an enumerable source of [```IRule```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/IRule.cs) (note that [```RuleBase```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/RuleBase.cs) implements ```IRule```) and return them all at once.

Here's how that looks:

```c#
public class CustomerService : BusinessService<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    // Synchronous support
    protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
    {
        yield return new CustomerAgeVerificationRule(entity.BirthDate);
        yield return new CustomerNameRule(entity.Name);
    }

    // Asynchronous support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForInsertAsync(Customer entity, ExecutionContext<Customer> context)
    {
        return new []
        {
            new CustomerAgeVerificationRule(entity.BirthDate),
            new CustomerNameRule(entity.Name)
        };
    }
}
```
### Wiring up business rules that consume data proxy data

Sometimes business rules require data from data proxies for validation.

Here's how that might look:

```c#
public class CustomerService : BusinessService<Customer, int>
{
    public CustomerService(IDataProxy<Customer, int> customerDataProxy) : base(customerDataProxy)
    {
    }

    // Synchronous Support
    protected override IEnumerable<IRule> GetBusinessRulesForUpdate(Customer entity, ExecutionContext<Customer> context)
    {
        var existingCustomer = base.DataProxy.GetByID(entity.ID);
        yield return new SomeCustomerRule(existingCustomer);
        yield return new AnotherCustomerRule(existingCustomer);
    }

    // Asynchronous Support
    protected override async Task<IEnumerable<IRule>> GetBusinessRulesForUpdateAsync(Customer entity, ExecutionContext<Customer> context)
    {
        var existingCustomer = await base.DataProxy.GetByIDAsync(entity.ID);
        return new []
        {
            new SomeCustomerRule(existingCustomer),
            new AnotherCustomerRule(existingCustomer)
        };
    }
}
```

### Providing initialization logic

Initialization logic can be helpful when you need to initialize a [DTO](https://github.com/peasy/peasy-js/wiki/Data-Transfer-Object-(DTO)) with required values before it is subjected to validations, or when you want to provide logging at every step of a [command's](https://github.com/peasy/peasy-js/wiki/Command) execution.

Within the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline), you have the opportunity to inject initialization logic that occurs before [validation](https://github.com/peasy/peasy-js/wiki/Validation-Rules) and [business](https://github.com/peasy/peasy-js/wiki/Business-Rules) rules are executed.  

Here's an example that injects initialization behavior into the [synchronous command execution pipeline](https://github.com/peasy/peasy-js/wiki/The-Synchronous-Pipeline) of the command returned by [BusinessService.InsertCommand](https://github.com/peasy/peasy-js/wiki/BusinessService#insertcommand) in an OrderItemService.  This initialization logic executes before any validation and business rules that have been wired up.

```c#
protected override void OnInsertCommandInitialization(OrderItem entity, ExecutionContext<OrderItem> context)
{
    entity.StatusID = STATUS.Pending;
}
```

In this example we simply override [```BusinessService.OnInsertCommandInitialization```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L68) and set the default status to _pending_ to satisfy a required field validation that may not have been set by the consumer of the application.  Note that to subject this logic to the [asynchronous command execution pipeline](https://github.com/peasy/peasy-js/wiki/The-Asynchronous-Pipeline), we would also have to override [```BusinessService.OnInsertCommandInitializationAsync```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L78) and provide the same logic.

### Overriding default command logic

By default, all service command [methods](https://github.com/peasy/peasy-js/wiki/BusinessService#public-methods) of a default implementation of BusinessService are wired up to invoke data proxy [methods](https://github.com/peasy/peasy-js/wiki/data-proxy#public-methods).  There will be times when you need to invoke extra command logic before and/or after execution occurs.  For example, you might want to perform logging before and after communication with a data proxy during the command's execution to obtain performance metrics for your application.

Here is an example that allows you to achieve this behavior:

```c#
protected override OrderItem Insert(OrderItem entity, ExecutionContext<OrderItem> context)
{
    _logger.LogStartTime();
    var orderItem = base.Insert(entity, context);
    _logger.LogEndTime();
    return orderItem;
}

protected async override Task<OrderItem> InsertAsync(OrderItem entity, ExecutionContext<OrderItem> context)
{
    await _logger.LogStartTimeAsync();
    var orderItem = await base.InsertAsync(entity, context);
    await _logger.LogEndTimeAsync();
    return orderItem;
}
```

In this example we override [```BusinessService.Insert```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L447) and [```BusinessService.InsertAsync```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L487) to subject logging functionality to the [synchronous](https://github.com/peasy/peasy-js/wiki/The-synchronous-Pipeline) and [asynchronous](https://github.com/peasy/peasy-js/wiki/The-Asynchronous-Pipeline) execution pipelines for [BusinessService.InsertCommand](https://github.com/peasy/peasy-js/wiki/BusinessService#insertcommand).

### Exposing new service command methods

There will be cases when you want to create new command methods in addition to the [default command methods](https://github.com/peasy/peasy-js/wiki/BusinessService#public-methods).  For example, you might want your Orders Service to return all orders placed on a specific date.  In this case, you could provide a GetOrdersPlacedOnCommand(DateTime date) method.  

There will also be times when you want to disallow updates to certain fields on a [DTO](https://github.com/peasy/peasy-js/wiki/Data-Transfer-Object-(DTO)) in [UpdateCommand](https://github.com/peasy/peasy-js/wiki/BusinessService#updatecommand), however, you still need to provide a way to update the field within a different context.  

For example, let's suppose your ```OrderItem``` DTO exposes a ```Status``` field that you don't want updated via ```UpdateCommand``` for security or special auditing purposes, but you still need to allow Order Items to progress through states (Pending, Submitted, Shipped, etc.)

Below is how you might expose a new service command method to expose this functionality:

### Exposing a service command method that returns a ServiceCommand instance

```c#
public ICommand<OrderItem> SubmitCommand(long orderItemID)
{
    var proxy = DataProxy as IOrderItemDataProxy;
    return new ServiceCommand<OrderItem>
    (
        executeMethod: () => proxy.Submit(orderItemID, DateTime.Now),
        executeAsyncMethod: () => proxy.SubmitAsync(orderItemID, DateTime.Now),
        getBusinessRulesMethod: () => GetBusinessRulesForSubmit(orderItemID),
        getBusinessRulesAsyncMethod: () => GetBusinessRulesForSubmitAsync(orderItemID)
    );
}

private IEnumerable<IRule> GetBusinessRulesForSubmit(long orderItemID)
{
    var orderItem = DataProxy.GetByID(orderItemID);
    yield return new CanSubmitOrderItemRule(orderItem);
}

private async Task<IEnumerable<IRule>> GetBusinessRulesForSubmitAsync(long orderItemID)
{
    var orderItem = await DataProxy.GetByIDAsync(orderItemID);
    return new CanSubmitOrderItemRule(orderItem).ToArray();
}

```

Here we publicly expose a SubmitCommand method from our OrderItemService.  Within the method implementation, we create an instance of [ServiceCommand](https://github.com/peasy/peasy-js/wiki/ServiceCommand), which is a reusable command that accepts functions as parameters.  

In this scenario, we use a particular ```ServiceCommand``` constructor overload that requires pointers to methods that will execute upon synchronous and asynchronous execution of the returned command.  These methods are ```proxy.Submit``` and ```proxy.SubmitAsync```, respectively.

For brevity, the proxy.Submit methods have been left out, however you can imagine that the proxy will update the status for the supplied orderItemID in the backing data store. 

One final note is that we have wired up business rule methods for the submit command.  This means that the call to ```proxy.Submit``` and ```proxy.SubmitAsync``` will only occur if the validation result for CanSubmitOrderItemRule is successful.

### Exposing a service command method that returns a custom ICommand implementation

While you can always return a [```ServiceCommand```](https://github.com/peasy/peasy-js/wiki/ServiceCommand) instance your service methods, sometimes you might want a command class that encapsulates the orchestration of objects that are subjected to [cross-cutting concerns](https://en.wikipedia.org/wiki/Cross-cutting_concern), such as logging, caching, and transactional support.  In this case, you can [create a custom command](https://github.com/peasy/peasy-js/wiki/command#creating-a-command-derived-from-command) and return it from your new service command method.

Here’s an example:

```c#
public ICommand<OrderItem> ShipCommand(long orderItemID)
{
    var proxy = DataProxy as IOrderItemDataProxy;
    return new ShipOrderItemCommand(orderItemID, proxy, _inventoryService, _transactionContext);
}
```

In this example, we are simply returning ```ShipOrderItemCommand``` from the method.  A full implementation for this command can be found [here](https://github.com/peasy/Samples/blob/master/Orders.com.BLL/Commands/ShipOrderItemCommand.cs), but it should be understood that ```ShipOrderItemCommand``` implements ```ICommand<OrderItem>```.

### ExecutionContext

Often times you will need to obtain data that [rules](https://github.com/peasy/peasy-js/wiki/Business-Rules) rely on for validation.  This same data is often needed for service command methods that require it for various reasons.  [ExecutionContext](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/ExecutionContext.cs) is an actor who is passed through the [command execution pipeline](https://github.com/peasy/peasy-js/wiki/Command#command-execution-pipeline) via [BusinessService](https://github.com/peasy/peasy-js/wiki/BusinessService), and can carry with it data to be shared between functions throughout the command execution workflow.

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

### Manipulating validation and business rule execution

[Business rule](https://github.com/peasy/peasy-js/wiki/Business-Rules) execution can be expensive, especially when rules rely on querying [data proxies](https://github.com/peasy/peasy-js/wiki/Data-Proxy) for validation.  BusinessService command methods are configured to execute validation and business rules before the request is marshaled to their respective data proxy methods.  However, you might want skip validation of business rules altogether in the event that one or more validation rules fails.

Here's how you might do that in a CustomersService:

```c#
protected override IEnumerable<System.ComponentModel.DataAnnotations.ValidationResult> GetAllErrorsForInsert(Customer entity, ExecutionContext<Customer> context)
{
    var validationErrors = GetValidationResultsForInsert(entity, context);
    if (!validationErrors.Any())
    {
        var businessRuleErrors = GetBusinessRulesForInsert(entity, context).GetValidationResults();
        validationErrors.Concat(businessRuleErrors);
    }
    return validationErrors;
}
```

In this example, we have overridden [```BusinessService.GetAllErrorsForInsert```](https://github.com/peasy/peasy-js/blob/master/Peasy.Core/BusinessService.cs#L288), which is the method that executes both validation and business rules when [```BusinessService.InsertCommand```](https://github.com/peasy/peasy-js/wiki/BusinessService#insertcommand) is executed.  But instead of always invoking all rules, we first invoke the validation rules, and if any of them fail validation, we simply return them without invoking the potentially expensive business rules.