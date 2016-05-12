When a [service command method](https://github.com/peasy/peasy-js/wiki/ServiceBase#public-methods) is invoked, its parameters are subjected to business and validation rules. These rules are generally considered to be rules that govern changing the state of data.

Business and validation rules cover a wide array of use cases.  For example, you may want a business rule that states that new customers have to be at least 18 years old, or you may want to ensure that an item can't be deleted from a data store if it has been shipped.  

You may also want authorization rules to allow or prohibit access to particular service [commands](https://github.com/peasy/peasy-js/wiki/Command).  For example, administrators are the only users that can insert or update product information.

And of course, don't forget common validation rules, which often check for the presence of data, the length of fields, correct data types, etc.

The peasy-js rules engine is at the heart of the peasy-js framework, and offers an efficient, thread-safe, and reusable way to create rules that are easily maintainable and testable.  Rules themselves are easy to create, reuse, consume, and are flexible in that they cover many common use cases.

* [Creating a business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules/#creating-a-business-rule)
* [Testing a business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#testing-a-business-rule)
* [Wiring up business rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#wiring-up-business-rules)
* [Passing lookup data to a business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#passing-lookup-data-to-a-business-rule)
* [Chaining business rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#chaining-business-rules)
* [Executing code on failed validation of a business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#executing-code-on-failed-validation-of-a-business-rule)
* [Executing code on successful validation of a business rule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules#executing-code-on-successful-validation-of-a-business-rule)

### Creating a business rule

To create a business rule:
* Import or reference peasy-js.Rule
* Create a constructor function by invoking [```Rule.extend()```](), and supply the following configuration:
  - **association** (optional) - a string that associates and instance of the rule with a field.  This is helpful for validation errors.
  - **params** (optional) - represents an array of strings of the named arguments expected to be passed to the constructor of a rule.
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

#### ES5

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

#### ES6

```javascript
var Rule = require('peasy-js').Rule;

class ValidCityVerificationRule extends peasy.Rule {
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
```

### Testing a business rule

Here is how we can easily test the [ValidCityVerificationRule](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules/#creating-a-business-rule):

```javascript
var rule = new ValidCityVerificationRule('Neeww Yorck');
rule.validate(() => {
  expect(rule.errors.length).toEqual(1);
  var error = rule.errors[0];
  expect(error.association).toEqual("foo");
  expect(error.error).toEqual("The city specified is invalid.");
});

var rule = new ValidCityVerificationRule('New York');
rule.validate(() => {
  expect(rule.errors.length).toEqual(0);
});
```

### Wiring up business rules

Information regarding wiring up business rules can be found [here](https://github.com/peasy/peasy-js/wiki/ServiceBase#wiring-up-business-rules), [here](https://github.com/peasy/peasy-js/wiki/ServiceBase#wiring-up-multiple-business-rules), and [here](https://github.com/peasy/peasy-js/wiki/ServiceBase#wiring-up-business-rules-that-consume-data-proxy-data).

### Passing lookup data to a business rule

Rules can be passed any form of data from any data source imaginable.  Often times, you'll want the rule itself to be responsible for obtaining data that it will use to determine validity.

Here's an example:

```javascript
var Rule = require('peasy-js').Rule;

var CanDeleteOrderItemRule = Rule.extend({
  params: ['itemId', 'orderItemDataProxy'],
  onValidate: function(done) {
    var self = this;
    this.orderItemDataProxy.getById(this.itemId, function(err, result) {
      if (result.status === 'Shipped') {
        self.__invalidate("This item has been shipped and cannot be deleted");
      }
      done();
    });
  }
});

module.exports = CanDeleteOrderItemRule;

```

Testing the rule ...
```javascript
var proxy = {
  getById: function(id, done) {
    done(null, { status: 'Shipped'});
  }
};

var rule = new CanDeleteOrderItemRule(1, proxy);
rule.validate(() => {
  expect(rule.errors.length).toEqual(1);
  var error = rule.errors[0];
  expect(error.error).toEqual("This item has been shipped and cannot be deleted");
});

```

### Chaining business rules

Business rule execution can be expensive, especially if a rule requires data from a data source which could result in a hit to a database or a call to a an external service, such as an HTTP or SOAP service.  To help circumvent potentially expensive data retrievals, ```Peasy.Core.RuleBase``` exposes ```IfValidThenValidate()```, which accepts a ```params``` list of ```Phoeb.Core.IRule```, and will only be validated in the event that the parent rule's validation is successful.  

Let's take a look at an example:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenValidate
                                (
                                    new ExpensiveRule(_someDataProxy)
                                );
}
```

In this example, we create a parent rule ```SomeRule``` and specify that upon successful validation, it should validate ```ExpensiveRule```, who requires a data proxy and will most likely perform a method invocation to retrieve data for validation.  It's important to note that the error message of a parent rule will be set to it's child rule should it's child fail validation.

Let's look at another example and introduce another rule that's really expensive to validate, as it requires getting data from two data proxies.

```c#

protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenValidate
                                (
                                    new ExpensiveRule(_someDataProxy),
                                    new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
                                );
}
```

In this example, both ExpensiveRule and TerriblyExpensiveRule will only be validated upon successful validation of SomeRule.  But what if we only wanted each rule to be validated upon successful validation of its predecessor?

Here's how that would look:
```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenValidate
                                (
                                    new ExpensiveRule(_someDataProxy).IfValidThenValidate
                                    (
                                        new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
                                    )
                                );
}
```

Finally, let's look at validating a set of rules based on the successful validation of another set of rules.

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return base.GetBusinessRulesForInsert(entity, context)
                     .IfAllValidThenValidate
                     (
                         new ExpensiveRule(_someDataProxy),
                         new TerriblyExpensiveRule(_anotherDataProxy, _yetAnotherDataProxy)
                     );
}
```

In this scenario, we have overridden ```GetBusinessRulesForInsert``` and want to ensure that all of the rules defined in the base implementation are executed successfully before validating our newly defined rules.

### Executing code on failed validation of a business rule

Sometimes you might want to execute some logic based on the failed validation of a business rule.

Here's how that might look:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfInvalidThenExecute((rule) => _logger.LogError(rule.ErrorMessage));
}
````

### Executing code on successful validation of a business rule

Sometimes you might want to execute some logic based on the successful validation of a business rule.

Here's how that might look:

```c#
protected override IEnumerable<IRule> GetBusinessRulesForInsert(Customer entity, ExecutionContext<Customer> context)
{
    yield return new SomeRule().IfValidThenExecute((rule) => _logger.LogSuccess("Your success details"));
}
````