peasy-js was designed from the ground up following the [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)) design principles.  As a result, testing your classes that derive from peasy-js classes is easy.

This document provides guidance and examples of how to test your concrete implementations of peasy actors that should be tested.  Note that these examples use [jasmine](https://jasmine.github.io/) and serve only as an example.

### A word on unit testing styles

There is much debate around which stylistic unit tests are best, and essentially boils down to state-based vs. behavior-based unit tests.  There are pros and cons to each approach and these will not be covered in this documentation. 

With regards to state-based testing, you can easily create an in-memory [data proxy](https://github.com/peasy/peasy-js/wiki/data-proxy#creating-a-data-proxy) for use in your unit tests.

* [Testing Rules](https://github.com/peasy/peasy-js/wiki/Command#sample-consumption-scenario)
* [Testing Commands](https://github.com/peasy/peasy-js/wiki/Command#sample-consumption-scenario)
* [Testing Business Services](https://github.com/peasy/peasy-js/wiki/Command#sample-consumption-scenario)

### Testing Rules

Given the following business rule ...

```javascript
var CanSubmitOrderItemRule = Rule.extend({
  params: ['orderItem'],
  functions: {
    _onValidate: function(done) {
      if (this.orderItem.id < 1) {
        this._invalidate("invalid id!");
      }
      done();
    }
  }
});

```

And testing it out...

```javascript
describe("CanSubmitOrderItemRule", function() {
  it("succeeds when id > 0", function() {
    var rule = new CanSubmitOrderItemRule({ id: 1 });
    rule.validate(function() {
      expect(rule.valid).toBe(true);
    });
  });
  it("fails when id < 1", function() {
    var rule = new CanSubmitOrderItemRule({ id: 0 });
    rule.validate(function() {
      expect(rule.valid).toBe(false);
      expect(rule.errors[0].error).toEqual("invalid id!");
    });
  });
});

```

### Testing commands

Given the following command...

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

And testing it out...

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

### Testing business services