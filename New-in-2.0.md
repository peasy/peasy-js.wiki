Below are the new features and improvements in peasy-js 2.0.

* [Promise support](https://github.com/peasy/peasy-js/wiki/new-in-2.0#promise-support)
* [TypeScript support](https://github.com/peasy/peasy-js/wiki/new-in-2.0#typescript-support)
* [Signature changes](https://github.com/peasy/peasy-js/wiki/new-in-2.0#signature-changes)

### Promise support

peasy-js 2.0 now supports promises in addition to its legacy continuation callback pattern.

For more information and examples of how to use promises with peasy-js, see:
- [Browser](https://github.com/peasy/peasy-js/wiki/Browser-sample) sample
- [TypeScript](https://github.com/peasy/peasy-js/wiki/TypeScript-Node.js-sample) sample
- [node.js](https://github.com/peasy/peasy-js/wiki/Node.js-sample) sample
- [Asynchronous programming](https://github.com/peasy/peasy-js/wiki/asynchronous) with peasy-js
- [Sample applications](https://github.com/peasy/peasy-js-samples) written with peasy-js, angular, react, and nodejs.

##### AutoPromiseWrap

Many times when you write functions in your [rules](), [commands](), and [business services](), you may not have asynchronous operations to perform.  Let's take a look at an example:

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
* Import or reference peasy-js.[Configuration](https://github.com/peasy/peasy-js/blob/master/src/businessService.js) from [peasy.js](https://github.com/peasy/peasy-js/blob/master/lib/peasy.js).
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

### TypeScript support

Typescript definitions are now supplied with peasy-js 2.0 by default.  You can checkout the definition file and samples here:

- [TypeScript Definition Files]()
- [TypeScript Sample](https://github.com/peasy/peasy-js/wiki/TypeScript-Node.js-sample)
- [Sample application using peasy-js 2.0, Angular, and TypeScript]()

### Signature changes

Changes have been made to many of the function definitions of commands and business services to improve readability.  See [2.0 migration]() for more details.

    - service commands
    - command arguements