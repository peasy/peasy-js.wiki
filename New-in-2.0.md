Below are the new features and improvements in peasy-js 2.0.

* [Command.getErrors()](https://github.com/peasy/peasy-js/wiki/new-in-2.0#command.geterrors)
* [TypeScript support](https://github.com/peasy/peasy-js/wiki/new-in-2.0#typescript-support)
* [Promise support](https://github.com/peasy/peasy-js/wiki/new-in-2.0#promise-support)
  - [AutoPromiseWrap](https://github.com/peasy/peasy-js/wiki/new-in-2.0#autopromisewrap)
* [Signature changes](https://github.com/peasy/peasy-js/wiki/new-in-2.0#signature-changes)

### Command.getErrors()

The `getErrors` function has been introduced to support cases that require immediate feedback, especially useful for input validation notifications.

Below is an example of sample usage:

```javascript
var command = service.insertCommand({ name: 'Al Di Meola'});
command.getErrors().then(errors => {
  console.log("ERRORS", errors);
});
```

### TypeScript support

Typescript definitions are now supplied with peasy-js 2.0 by default.  You can checkout the definition file and samples here:

- [TypeScript Definition Files](https://github.com/peasy/peasy-js/blob/master/dist/peasy.d.ts)
- [TypeScript Sample](https://github.com/peasy/peasy-js/wiki/TypeScript-Node.js-sample)
- [Sample application using peasy-js 2.0, Angular, and TypeScript](https://github.com/peasy/peasy-js-samples)

### Promise support

peasy-js 2.0 now supports promises in addition to its legacy continuation callback pattern.

For more information and examples of how to use promises with peasy-js, see:
- [Browser](https://github.com/peasy/peasy-js/wiki/Browser-sample) sample
- [TypeScript](https://github.com/peasy/peasy-js/wiki/TypeScript-Node.js-sample) sample
- [node.js](https://github.com/peasy/peasy-js/wiki/Node.js-sample) sample
- [Asynchronous programming](https://github.com/peasy/peasy-js/wiki/asynchronous-api) with peasy-js
- [Sample applications](https://github.com/peasy/peasy-js-samples) written with peasy-js, angular, react, and nodejs

##### AutoPromiseWrap

Many times when you write functions in your [rules](https://github.com/peasy/peasy-js/wiki/business-and-validation-rules), [commands](https://github.com/peasy/peasy-js/wiki/command), and [business services](https://github.com/peasy/peasy-js/wiki/businessservice), you may not have asynchronous operations to perform.  Let's take a look at an example:

```javascript
class PersonNameRule extends Rule {

  constructor(name) {
    super();
    this.name = name;
  }

  _onValidate() {
    if (this.name === "Jimi Hendrix") {
      this._invalidate("Name cannot be Jimi Hendrix");
    }
    return Promise.resolve();
  }
}

class CustomerService extends BusinessService {
  constructor(dataProxy) {
    super(dataProxy);
  }

  _getRulesForInsertCommand(customer, context) {
    return Promise.resolve([
      new PersonNameRule(customer.name);
    ]);
  }

  _getRulesForUpdateCommand(customer, context) {
    return Promise.resolve([
      new PersonNameRule(customer.name);
    ]);
  }
}
```

Notice how our function implementations require us to return promises even though we aren't performing any asynchronous operations.  In these instances, we can have promises automatically returned on our behalf by using the `autoPromiseWrap` functionality.

To enable auto promise wrapping:
* Import or reference peasy-js.[Configuration](https://github.com/peasy/peasy-js/blob/master/src/configuration.js) from [peasy.js](https://github.com/peasy/peasy-js/blob/master/dist/peasy.js).
* Set Configuration.autoPromiseWrap = true. (this only needs to be done once per application lifetime)
* Write your function definition without explicitly returning a promise

In your application startup:

```javascript
/// import or reference peasy-js Configuration

Configuration.autoPromiseWrap = true;
```

Function implementations with autoPromiseWrap enabled can now become:

```javascript
class PersonNameRule extends Rule {

  constructor(name) {
    super();
    this.name = name;
  }

  _onValidate() {
    if (this.name === "Jimi Hendrix") {
      this._invalidate("Name cannot be Jimi Hendrix");
    }
  }
}

class CustomerService extends BusinessService {
  constructor(dataProxy) {
    super(dataProxy);
  }

  _getRulesForInsertCommand(customer, context) {
    return [
      new PersonNameRule(customer.name)
    ];
  }

  _getRulesForUpdateCommand(customer, context) {
    return [
      new PersonNameRule(customer.name)
    ];
  }
}
```


### Signature changes
Changes have been made to many of the function definitions of [Rule](https://github.com/peasy/peasy-js/wiki/business-and-validation-rules), [Command](https://github.com/peasy/peasy-js/wiki/command), and [BusinessService](https://github.com/peasy/peasy-js/wiki/businessservice)
to provide more clarity and better parity between peasy-js and other peasy frameworks.  See [2.0 migration](https://github.com/peasy/peasy-js/wiki/2.0-migration) for more details.