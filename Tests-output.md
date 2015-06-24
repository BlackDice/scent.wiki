# TOC
   - [Component](#component)
     - [type](#component-type)
       - [pooled()](#component-type-pooled)
     - [instance](#component-instance)
       - [@@changed](#component-instance-changed)
       - [@@dispose](#component-instance-dispose)
       - [@@release](#component-instance-release)
   - [Entity](#entity)
     - [instance](#entity-instance)
       - [add()](#entity-instance-add)
       - [replace()](#entity-instance-replace)
       - [has()](#entity-instance-has)
       - [get()](#entity-instance-get)
       - [remove()](#entity-instance-remove)
       - [changed](#entity-instance-changed)
       - [dispose()](#entity-instance-dispose)
       - [release()](#entity-instance-release)
     - [getAll()](#entity-getall)
     - [pooled()](#entity-pooled)
   - [Node](#node)
     - [type](#node-type)
       - [addEntity()](#node-type-addentity)
         - [added item](#node-type-addentity-added-item)
       - [removeEntity()](#node-type-removeentity)
       - [updateEntity()](#node-type-updateentity)
       - [each()](#node-type-each)
       - [find()](#node-type-find)
       - [onAdded()](#node-type-onadded)
       - [onRemoved()](#node-type-onremoved)
   - [Action](#action)
     - [type](#action-type)
   - [System](#system)
     - [define](#system-define)
   - [Engine](#engine)
     - [instance.getNodeType()](#engine-instancegetnodetype)
     - [instance.addEntity()](#engine-instanceaddentity)
     - [instance.entityList](#engine-instanceentitylist)
     - [instance.addSystem()](#engine-instanceaddsystem)
     - [instance.addSystems()](#engine-instanceaddsystems)
     - [instance.start()](#engine-instancestart)
     - [instance.update()](#engine-instanceupdate)
     - [instance.onUpdate](#engine-instanceonupdate)
     - [instance.triggerAction()](#engine-instancetriggeraction)
     - [instance.onAction](#engine-instanceonaction)
     - [instance.size](#engine-instancesize)
     - [provide()](#engine-provide)
<a name=""></a>
 
<a name="component"></a>
# Component
should be a function.

```js
return expect(Component).to.be.a("function");
```

expects name of component in the first argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /missing name/, msg);
};
toThrow('void', Component);
toThrow('null', function() {
  return Component(null);
});
toThrow('number', function() {
  return Component(1);
});
toThrow('bool', function() {
  return Component(true);
});
toThrow('array', function() {
  return Component([]);
});
toThrow('object', function() {
  return Component({});
});
return toThrow('function', function() {
  return Component(new Function);
});
```

optionally expects string passed in second argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected string/, msg);
};
toThrow('number', function() {
  return Component('number', 1);
});
toThrow('bool', function() {
  return Component('bool', false);
});
toThrow('array', function() {
  return Component('array', []);
});
toThrow('object', function() {
  return Component('object', {});
});
toThrow('function', function() {
  return Component('function', new Function);
});
return expect(function() {
  return Component('null', null);
}).to.not["throw"];
```

returns a component type constructor function.

```js
return expect(Component('name')).to.be.a("function");
```

returns a new constructor for every call.

```js
var actual, expected;
expected = Component('name');
actual = Component('name');
return expect(actual).to.not.equal(expected);
```

returns second argument when component constructor passed in.

```js
var expected;
expected = Component('name');
return expect(Component('name', expected)).to.equal(expected);
```

<a name="component-type"></a>
## type
passes the `instanceof` check toward the Component function.

```js
return expect(Component(this.validName)).to.be.an["instanceof"](Component);
```

passes `Component.prototype.isPrototypeOf` check.

```js
return expect(Component.prototype.isPrototypeOf(Component(this.validName))).to.be["true"];
```

returns component instance upon invocation.

```js
var cComponent, expected;
cComponent = Component('instance');
expected = cComponent();
expect(expected).to.be.an('object');
return expect(cComponent()).to.not.equal(expected);
```

works correctly when `new` keyword used.

```js
var cComponent, expected;
cComponent = Component('new');
expected = new cComponent;
expect(expected).to.be.an('object');
return expect(new cComponent).to.not.equal(expected);
```

forbids to add custom properties to itself.

```js
var cComponent;
cComponent = Component(this.validName, this.validFields);
cComponent.customProperty = true;
return expect(cComponent).to.not.have.property("customProperty");
```

provides name of component type in read-only `typeName` property.

```js
var cComponent;
cComponent = Component(this.validName);
cComponent.typeName = "fakeName";
return expect(cComponent).to.have.property("typeName", this.validName);
```

provides defined fields as array in read-only `typeFields` property.

```js
var check;
check = function(input, output) {
  var comp;
  comp = Component('name', input);
  comp.typeFields = false;
  return expect(comp.typeFields).to.eql(output);
};
check(this.validFields, this.fieldsArray);
check('MoreSpace  2Tab		gAmA   #nope $not aaa-bbb', ['MoreSpace', 'gAmA']);
return check('duplicate duplicate duplicate', ['duplicate']);
```

provides identity number as prime number in read-only `typeIdentity` property.

```js
var cComponent, cComponent2, expected, primes;
cComponent = Component(this.validName);
expect(expected = cComponent.typeIdentity).to.be.a("Number");
primes = require('../src/primes');
expect(~primes.indexOf(expected)).not.to.equal(0);
cComponent2 = Component(this.validName);
return expect(cComponent2.typeIdentity).to.not.equal(expected);
```

uses identity number #23 from fields definition.

```js
var check;
check = (function(_this) {
  return function(input) {
    var cComponent;
    cComponent = Component(_this.validName, input);
    expect(cComponent.typeIdentity).to.equal(23);
    return _this.resetIdentities();
  };
})(this);
check(this.validFields + ' #23');
check('#23 ' + this.validFields);
return check('test #23 #2 test2');
```

forbids to use identity that is a not prime number.

```js
var fn;
fn = function() {
  return Component('failIdentity', '#8');
};
return expect(fn).to["throw"](Error, /invalid identity/);
```

forbids to use identity that is already taken.

```js
var fn;
Component('given2');
fn = function() {
  return Component('specified2', '#2');
};
return expect(fn).to["throw"](Error, /invalid identity/);
```

assigns next free identity to the following component.

```js
var cExpected;
Component('specified5', '#5');
cExpected = Component('expected2');
return expect(cExpected.typeIdentity).to.equal(2);
```

provides definition string in read-only `typeDefinition` property.

```js
var cComponent, def;
def = 'alpha beta gama';
cComponent = Component('test', def);
cComponent.typeDefinition = "read-only";
return expect(cComponent.typeDefinition).to.equal("#2 " + def);
```

exposes list of defined properties when calling toString().

```js
var cComponent, field, j, len, ref1, results, stringified;
cComponent = Component(this.validName, this.validFields);
stringified = cComponent.toString();
ref1 = this.fieldsArray;
results = [];
for (j = 0, len = ref1.length; j < len; j++) {
  field = ref1[j];
  results.push(expect(stringified).to.contain(field));
}
return results;
```

responds to `pooled` method.

```js
return expect(Component(this.validName)).itself.to.respondTo('pooled');
```

<a name="component-type-pooled"></a>
### pooled()
returns new instance of component type upon invocation.

```js
var actual;
actual = this.cComponent.pooled();
return expect(actual).to.be.an["instanceof"](this.cComponent);
```

returns previously released component instance.

```js
var expected;
expected = this.cComponent.pooled();
expected[symbols.bDispose]();
expect(this.cComponent.pooled()).to.not.equal(expected);
expected[symbols.bRelease]();
return expect(this.cComponent.pooled()).to.equal(expected);
```

<a name="component-instance"></a>
## instance
passes the `instanceof` check toward the defined type function.

```js
return expect(this.component).to.be.an["instanceof"](this.cComponent);
```

passes `cComponent.prototype.isPrototypeOf` check.

```js
return expect(this.cComponent.prototype.isPrototypeOf(this.component)).to.be["true"];
```

provides component type in read-only @@type property.

```js
return expect(this.component[symbols.bType]).to.equal(this.cComponent);
```

provides properties defined by fields definition.

```js
var field, j, len, ref1, results;
ref1 = this.fieldsArray;
results = [];
for (j = 0, len = ref1.length; j < len; j++) {
  field = ref1[j];
  results.push(expect(this.component).to.have.property(field));
}
return results;
```

allows to set and get defined property value.

```js
var field, i, j, len, ref1, results;
ref1 = this.fieldsArray;
results = [];
for (i = j = 0, len = ref1.length; j < len; i = ++j) {
  field = ref1[i];
  this.component[field] = i;
  results.push(expect(this.component[field]).to.equal(i));
}
return results;
```

of same type should have separate data.

```js
var component2;
this.component.test1 = 10;
component2 = this.cComponent();
component2.test1 = 20;
expect(this.component.test1).to.equal(10);
return expect(component2.test1).to.equal(20);
```

should keep values intact when not defined property is set.

```js
var field, i, j, k, len, len1, ref1, ref2, results;
ref1 = this.fieldsArray;
for (i = j = 0, len = ref1.length; j < len; i = ++j) {
  field = ref1[i];
  this.component[field] = i;
}
this.component.nothing = true;
ref2 = this.fieldsArray;
results = [];
for (i = k = 0, len1 = ref2.length; k < len1; i = ++k) {
  field = ref2[i];
  results.push(expect(this.component[field]).to.equal(i));
}
return results;
```

should set values based on array passed into constructor function.

```js
var component;
component = this.cComponent([5, 10, 20, 30]);
expect(component.test1).to.equal(10);
expect(component.test2).to.equal(20);
return expect(component.test3).to.equal(30);
```

should keep remaining values undefined when passed array is shorter.

```js
var component;
component = this.cComponent([5, 10, 20]);
expect(component.test1).to.equal(10);
expect(component.test2).to.equal(20);
return expect(component.test3).to.not.be.ok;
```

<a name="component-instance-changed"></a>
### @@changed
should be own property.

```js
return expect(this.component[symbols.bChanged]).to.exist;
```

should equal to 0 for a fresh component.

```js
return expect(this.component[symbols.bChanged]).to.equal(0);
```

should equal to current timestamp when value is set.

```js
this.component.test1 = 10;
return expect(this.component[symbols.bChanged]).to.equal(this.now);
```

should update timestamp for following data change.

```js
this.component.test1 = 10;
this.clock.tick(500);
this.component.test2 = 20;
return expect(this.component[symbols.bChanged]).to.equal(this.now + 500);
```

should not update timestamp when setting unknown property.

```js
this.component.test1 = 10;
this.clock.tick(500);
this.component.test10 = 10;
return expect(this.component[symbols.bChanged]).to.equal(this.now);
```

<a name="component-instance-dispose"></a>
### @@dispose
should be a function.

```js
return expect(this.component[symbols.bDispose]).to.be.an("function");
```

should set @@disposing property to current timestamp.

```js
var clock, now;
clock = sinon.useFakeTimers(now = Date.now());
this.component[symbols.bDispose]();
expect(this.component).to.have.property(symbols.bDisposing, now);
return clock.restore();
```

<a name="component-instance-release"></a>
### @@release
should be a function.

```js
return expect(this.component[symbols.bRelease]).to.be.an("function");
```

should remove data when component is disposed.

```js
this.component.test1 = 'a';
this.component.test3 = 'b';
this.component[symbols.bRelease]();
expect(this.component.test1).to.equal('a');
expect(this.component.test3).to.equal('b');
this.component[symbols.bDispose]();
this.component[symbols.bRelease]();
expect(this.component.test1).to.not.be.ok;
return expect(this.component.test3).to.not.be.ok;
```

should reset @@changed property for disposed component.

```js
this.component.test1 = 10;
this.component[symbols.bDispose]();
this.component[symbols.bRelease]();
return expect(this.component[symbols.bChanged]).to.equal(0);
```

should return false if component is not disposed.

```js
return expect(this.component[symbols.bRelease]()).to.be["false"];
```

should return true if component has been released.

```js
this.component[symbols.bDispose]();
return expect(this.component[symbols.bRelease]()).to.be["true"];
```

should reset @@disposing property.

```js
this.component[symbols.bDispose]();
this.component[symbols.bRelease]();
return expect(this.component).to.not.have.property(symbols.bDisposing);
```

<a name="entity"></a>
# Entity
should be a function.

```js
return expect(Entity).to.be.a("function");
```

being called returns in instance of entity.

```js
return expect(Entity()).to.be.an("object");
```

returns new entity instance on every call.

```js
var expected;
expected = Entity();
return expect(Entity()).to.not.equal(expected);
```

expects optional array of components at first argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected array of components/, msg);
};
toThrow('string', function() {
  return Entity('str');
});
toThrow('number', function() {
  return Entity(1);
});
toThrow('bool', function() {
  return Entity(true);
});
toThrow('object', function() {
  return Entity({});
});
return toThrow('function', function() {
  return Entity(new Function);
});
```

exports `disposed` notifier.

```js
return expect(NoMe.is(Entity.disposed)).to.be["true"];
```

exports `componentAdded` notifier.

```js
return expect(NoMe.is(Entity.componentAdded)).to.be["true"];
```

exports `componentRemoved` notifier.

```js
return expect(NoMe.is(Entity.componentRemoved)).to.be["true"];
```

responds to getAll method.

```js
return expect(Entity).itself.to.respondTo('getAll');
```

responds to `pooled` method.

```js
return expect(Entity).itself.to.respondTo('pooled');
```

<a name="entity-instance"></a>
## instance
passes the `instanceof`.

```js
return expect(Entity()).to.be.an["instanceof"](Entity);
```

passes `Entity.prototype.isPrototypeOf` check.

```js
return expect(Entity.prototype.isPrototypeOf(Entity())).to.be["true"];
```

responds to add method.

```js
return expect(this.entity).to.respondTo('add');
```

responds to replace method.

```js
return expect(this.entity).to.respondTo('replace');
```

responds to has method.

```js
return expect(this.entity).to.respondTo('has');
```

responds to get method.

```js
return expect(this.entity).to.respondTo('get');
```

responds to remove method.

```js
return expect(this.entity).to.respondTo('remove');
```

responds to `dispose` method.

```js
return expect(this.entity).to.respondTo('dispose');
```

responds to `release` method.

```js
return expect(this.entity).to.respondTo('release');
```

adds components passed in constructor array.

```js
var entity;
entity = Entity([this.alpha, this.beta]);
expect(entity.has(this.cAlphaComponent)).to.be["true"];
return expect(entity.has(this.cBetaComponent)).to.be["true"];
```

has size property containing number of components in entity.

```js
expect(this.entity).to.have.property("size", 0);
this.entity.add(this.alpha);
expect(this.entity).to.have.property("size", 1);
this.entity.add(this.beta);
expect(this.entity).to.have.property("size", 2);
this.entity.remove(this.cAlphaComponent);
this.entity.release();
return expect(this.entity).to.have.property("size", 1);
```

<a name="entity-instance-add"></a>
### add()
should throw error if invalid component passed in.

```js
return checkForComponent((function(_this) {
  return function(val) {
    return _this.entity.add(val);
  };
})(this));
```

should return entity itself.

```js
return expect(this.entity.add(this.alpha)).to.equal(this.entity);
```

calls notifier componentAdded.

```js
var rem, spy;
rem = Entity.componentAdded.notify(spy = sinon.spy());
this.entity.add(this.alpha);
expect(spy).to.have.been.calledOn(this.entity).calledWith(this.alpha).calledOnce;
return Entity.componentAdded.denotify(rem);
```

allows component to be added to single entity only.

```js
var otherEntity;
this.entity.add(this.alpha);
otherEntity = new Entity;
otherEntity.add(this.alpha);
return expect(otherEntity.has(this.cAlphaComponent)).to.be["false"];
```

forbids to override component of the same type.

```js
this.entity.add(this.alpha);
this.entity.add(new this.cAlphaComponent);
return expect(this.entity.get(this.cAlphaComponent)).to.equal(this.alpha);
```

forbids to add component if entity is being disposed.

```js
this.entity.dispose();
this.entity.add(this.alpha);
return expect(this.entity.size).to.equal(0);
```

<a name="entity-instance-replace"></a>
### replace()
should throw error if invalid component passed in.

```js
return checkForComponent((function(_this) {
  return function(val) {
    return _this.entity.replace(val);
  };
})(this));
```

should return entity itself.

```js
return expect(this.entity.add(this.alpha)).to.equal(this.entity);
```

should replace existing component.

```js
var newAlpha;
this.entity.add(this.alpha);
newAlpha = new this.cAlphaComponent;
this.entity.replace(newAlpha);
expect(this.entity.get(this.cAlphaComponent)).to.equal(newAlpha);
return expect(this.entity.has(this.cAlphaComponent)).to.be["true"];
```

should keep replaced component type in entity when release is called.

```js
this.entity.add(this.alpha);
this.entity.replace(new this.cAlphaComponent);
this.entity.release();
return expect(this.entity.has(this.cAlphaComponent)).to.be["true"];
```

calls notifier componentAdded.

```js
var rem, spy;
rem = Entity.componentAdded.notify(spy = sinon.spy());
this.entity.replace(this.alpha);
expect(spy).to.have.been.calledOn(this.entity).calledWith(this.alpha).calledOnce;
return Entity.componentAdded.denotify(rem);
```

allow replaced component to be added in another entity.

```js
var otherEntity;
this.entity.add(this.alpha);
this.entity.replace(new this.cAlphaComponent);
this.entity.release();
otherEntity = new Entity([this.alpha]);
return expect(otherEntity.has(this.cAlphaComponent)).to.be["true"];
```

forbids to replace component if entity is being disposed.

```js
this.entity.add(this.alpha);
this.entity.dispose();
this.entity.replace(new this.cAlphaComponent);
return expect(this.entity.get(this.cAlphaComponent, true)).to.equal(this.alpha);
```

ddd.

```js
var newAlpha;
this.entity.add(this.alpha);
this.entity.remove(this.cAlphaComponent);
this.entity.release();
this.entity.replace(newAlpha = new this.cAlphaComponent);
return expect(this.entity.get(this.cAlphaComponent)).to.equal(newAlpha);
```

<a name="entity-instance-has"></a>
### has()
should throw error if invalid component type passed in.

```js
return checkForComponentType((function(_this) {
  return function(val) {
    return _this.entity.has(val);
  };
})(this));
```

should return false for non-existing component.

```js
return expect(this.entity.has(this.cAlphaComponent)).to.be["false"];
```

should return true for previously added component.

```js
this.entity.add(this.alpha);
return expect(this.entity.has(this.cAlphaComponent)).to.be["true"];
```

should return false if component is being disposed.

```js
this.entity.add(this.alpha);
this.alpha[symbols.bDispose]();
return expect(this.entity.has(this.cAlphaComponent)).to.be["false"];
```

should return true for disposed component if true is passed in second argument.

```js
this.entity.add(this.alpha);
this.alpha[symbols.bDispose]();
return expect(this.entity.has(this.cAlphaComponent, true)).to.be["true"];
```

<a name="entity-instance-get"></a>
### get()
should throw error if invalid component type passed in.

```js
return checkForComponentType((function(_this) {
  return function(val) {
    return _this.entity.get(val);
  };
})(this));
```

should return null for non-existing component.

```js
return expect(this.entity.get(this.cAlphaComponent)).to.be["null"];
```

should return previously added component.

```js
this.entity.add(this.alpha);
return expect(this.entity.get(this.cAlphaComponent)).to.equal(this.alpha);
```

should return null if component is being disposed.

```js
this.entity.add(this.alpha);
this.alpha[symbols.bDispose]();
return expect(this.entity.get(this.cAlphaComponent)).to.be["null"];
```

should return disposed component if true is passed in second argument.

```js
this.entity.add(this.alpha);
this.alpha[symbols.bDispose]();
return expect(this.entity.get(this.cAlphaComponent, true)).to.equal(this.alpha);
```

<a name="entity-instance-remove"></a>
### remove()
should throw error if invalid component type passed in.

```js
return checkForComponentType((function(_this) {
  return function(val) {
    return _this.entity.remove(val);
  };
})(this));
```

should dispose component instance of passed component type.

```js
this.entity.add(this.alpha);
this.entity.remove(this.cAlphaComponent);
return expect(this.entity.has(this.cAlphaComponent)).to.be["false"];
```

should remove only specified component type.

```js
this.entity.add(this.alpha);
this.entity.remove(this.cBetaComponent);
return expect(this.entity.size).to.equal(1);
```

should call @@dispose method of removed component by default.

```js
var rem, spy;
rem = Component.disposed.notify(spy = sinon.spy());
this.entity.add(this.alpha);
this.entity.remove(this.cAlphaComponent);
expect(spy).to.have.been.calledOn(this.alpha);
return Component.disposed.denotify(rem);
```

calls notifier componentRemoved.

```js
var rem, spy;
this.entity.add(this.alpha);
rem = Entity.componentRemoved.notify(spy = sinon.spy());
this.entity.remove(this.cAlphaComponent);
expect(spy).to.have.been.calledOn(this.entity).calledWith(this.cAlphaComponent).calledOnce;
return Entity.componentRemoved.denotify(rem);
```

allows removed component to be added in another entity.

```js
var otherEntity;
this.entity.add(this.alpha);
this.entity.remove(this.cAlphaComponent);
this.entity.release();
otherEntity = new Entity([this.alpha]);
return expect(otherEntity.has(this.cAlphaComponent)).to.be["true"];
```

allows to add component of the same type after release is called.

```js
var newAlpha;
this.entity.add(this.alpha);
this.entity.remove(this.cAlphaComponent);
this.entity.add(newAlpha = new this.cAlphaComponent);
this.entity.release();
expect(this.entity.has(this.cAlphaComponent)).to.be["true"];
return expect(this.entity.get(this.cAlphaComponent)).to.equal(newAlpha);
```

<a name="entity-instance-changed"></a>
### changed
should be own property.

```js
return expect(this.entity.changed).to.exist;
```

should equal to 0 for a fresh entity.

```js
return expect(this.entity.changed).to.equal(0);
```

should equal to current timestamp when component is added.

```js
this.entity.add(this.alpha);
return expect(this.entity.changed).to.equal(this.now);
```

should equal to current timestamp when component is removed.

```js
this.entity.remove(this.cBetaComponent);
expect(this.entity.changed).to.equal(0);
this.entity.add(this.alpha);
this.clock.tick(500);
this.entity.remove(this.cAlphaComponent);
return expect(this.entity.changed).to.equal(this.now + 500);
```

should equal to current timestamp when component is replaced.

```js
this.entity.add(this.alpha);
this.clock.tick(500);
this.entity.replace(new this.cAlphaComponent);
return expect(this.entity.changed).to.equal(this.now + 500);
```

should be updated when component data has changed.

```js
this.entity.add(this.alpha);
this.entity.add(this.beta);
this.clock.tick(500);
this.alpha.alphaTest = 10;
expect(this.entity.changed).to.equal(this.now + 500);
this.clock.tick(500);
this.beta.betaTest = 20;
return expect(this.entity.changed).to.equal(this.now + 1000);
```

<a name="entity-instance-dispose"></a>
### dispose()
should call dispose method of all components.

```js
var rem, spy;
rem = Component.disposed.notify(spy = sinon.spy());
this.entity.add(this.alpha);
this.entity.add(this.beta);
this.entity.dispose();
expect(spy).to.have.been.calledOn(this.alpha);
expect(spy).to.have.been.calledOn(this.beta);
expect(spy).to.have.been.calledTwice;
return Component.disposed.denotify(rem);
```

calls notifier for disposal of entity.

```js
var rem, spy;
rem = Entity.disposed.notify(spy = sinon.spy());
this.entity.dispose();
expect(spy).to.have.been.calledOn(this.entity).calledOnce;
return Entity.disposed.denotify(rem);
```

<a name="entity-instance-release"></a>
### release()
removes and releases all contained components when entity is disposed.

```js
this.entity.add(this.alpha);
this.alpha.alphaTest = 10;
this.entity.add(this.beta);
this.beta.betaTest = 20;
this.entity.dispose();
this.entity.release();
expect(this.entity.has(this.cAlphaComponent)).to.be["false"];
expect(this.entity.has(this.cBetaComponent)).to.be["false"];
expect(this.alpha.alphaTest).to.not.be.ok;
return expect(this.beta.betaTest).to.not.be.ok;
```

resets disposing flag for entity.

```js
this.entity.dispose();
this.entity.release();
return expect(this.entity).to.not.have.property(symbols.bDispsing);
```

should reset `changed` property to 0.

```js
this.entity.add(this.alpha);
this.entity.dispose();
this.entity.release();
return expect(this.entity.changed).to.equal(0);
```

removes components from entity that were removed.

```js
this.entity.add(this.alpha);
this.entity.remove(this.cAlphaComponent);
this.entity.release();
return expect(this.entity.has(this.cAlphaComponent)).to.be["false"];
```

removes releases components that were replaced.

```js
this.entity.add(this.alpha);
this.alpha.alphaTest = 10;
this.entity.replace(new this.cAlphaComponent);
this.entity.release();
return expect(this.alpha.alphaTest).to.not.be.ok;
```

removes entity components that were disposed.

```js
var cComponent, component, entity;
cComponent = Component('disposing', 'alpha beta');
component = new cComponent;
entity = new Entity([component]);
component[symbols.bDispose]();
entity.release();
return expect(entity.has(cComponent, true)).to.be["false"];
```

<a name="entity-getall"></a>
## getAll()
expects to be called in context of Entity instance.

```js
return expect(Entity.getAll).to["throw"](TypeError, /expected entity/);
```

returns empty array when no components are present on entity.

```js
var actual;
actual = this.getAll();
expect(actual).to.be.an('array');
return expect(actual.length).to.equal(0);
```

returns array of all present components.

```js
var actual;
this.entity.add(this.alpha);
this.entity.add(this.beta);
actual = this.getAll();
expect(actual).to.be.an('array');
expect(actual.length).to.equal(2);
expect(actual).to.include(this.alpha);
return expect(actual).to.include(this.beta);
```

uses array passed in first argument for results.

```js
var actual, expected;
this.entity.add(this.alpha);
this.entity.add(this.beta);
expected = [];
actual = this.getAll(expected);
expect(actual).to.equal(expected);
return expect(actual.length).to.equal(2);
```

<a name="entity-pooled"></a>
## pooled()
returns new entity instance.

```js
return expect(Entity.pooled()).to.be.an["instanceof"](Entity);
```

returns entity instance that was released up before.

```js
var expected;
expected = new Entity;
expected.dispose();
expect(Entity.pooled()).to.not.equal(expected);
expected.release();
return expect(Entity.pooled()).to.equal(expected);
```

<a name="node"></a>
# Node
should be a function.

```js
return expect(Node).to.be.a("function");
```

expects array or single component at first argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /at least one component type/, msg);
};
toThrow('number', function() {
  return Node(1);
});
toThrow('bool', function() {
  return Node(true);
});
toThrow('string', function() {
  return Node('nothing');
});
toThrow('object', function() {
  return Node({});
});
toThrow('empty array', function() {
  return Node([]);
});
toThrow('num array', function() {
  return Node([1]);
});
toThrow('bool array', function() {
  return Node([true]);
});
return toThrow('object array', function() {
  return Node([{}]);
});
```

returns new node type object for each call.

```js
var actual, expected;
actual = Node(this.cComponent);
expect(actual).to.be.an("object");
expected = Node([this.cComponent]);
return expect(expected).to.not.equal(actual);
```

<a name="node-type"></a>
## type
responds to `addEntity` method.

```js
return expect(this.nNode).to.respondTo('addEntity');
```

responds to `removeEntity` method.

```js
return expect(this.nNode).to.respondTo('removeEntity');
```

responds to `updateEntity` method.

```js
return expect(this.nNode).to.respondTo('updateEntity');
```

has property `head` set to null.

```js
return expect(this.nNode).to.have.property('head', null);
```

has property `tail` set to null.

```js
return expect(this.nNode).to.have.property('tail', null);
```

responds to `each` method.

```js
return expect(this.nNode).to.respondTo('each');
```

responds to `find` method.

```js
return expect(this.nNode).to.respondTo('find');
```

responds to `finish` method.

```js
return expect(this.nNode).to.respondTo('finish');
```

responds to `onAdded` method.

```js
return expect(this.nNode).to.respondTo('onAdded');
```

responds to `onRemoved` method.

```js
return expect(this.nNode).to.respondTo('onRemoved');
```

<a name="node-type-addentity"></a>
### addEntity()
expects one argument with entity.

```js
return expectEntity(this.nNode, 'addEntity');
```

adds compatible entities to the list.

```js
var otherEntity;
this.nNode.addEntity(this.entity);
expect(this.nNode.size).to.equal(1);
otherEntity = this.createEntity();
this.nNode.addEntity(otherEntity);
return expect(this.nNode.size).to.equal(2);
```

keeps incompatible entities out of the list.

```js
var badEntity;
badEntity = new Entity([new (Component('bad'))]);
this.nNode.addEntity(badEntity);
return expect(this.nNode.size).to.equal(0);
```

silently ignores entities that are already on the list.

```js
this.nNode.addEntity(this.entity);
this.nNode.addEntity(this.entity);
return expect(this.nNode.size).to.equal(1);
```

returns node type itself.

```js
expect(this.nNode.addEntity(this.entity)).to.equal(this.nNode);
expect(this.nNode.addEntity(this.entity)).to.equal(this.nNode);
return expect(this.nNode.addEntity(new Entity)).to.equal(this.nNode);
```

<a name="node-type-addentity-added-item"></a>
#### added item
has @@entity property equal to added entity.

```js
return expect(this.item[symbols.bEntity]).to.equal(this.entity);
```

has @@type property equal to parent node type.

```js
return expect(this.item[symbols.bType]).to.equal(this.nNode);
```

has properties based on components names in the set .

```js
expect(this.item).to.have.property(this.cAlphaComponent.typeName, this.alpha);
return expect(this.item).to.have.property(this.cBetaComponent.typeName, this.beta);
```

<a name="node-type-removeentity"></a>
### removeEntity()
expects one argument with entity.

```js
return expectEntity(this.nNode, 'removeEntity');
```

removes item that no longer fits components constrains.

```js
this.nNode.removeEntity(this.entity);
expect(this.nNode.size).to.equal(1);
expect(this.nNode.head.entityRef).to.equal(this.entity);
this.entity.remove(this.cBetaComponent);
this.nNode.removeEntity(this.entity);
return expect(this.nNode.size).to.equal(0);
```

returns node type itself.

```js
var missingEntity;
missingEntity = this.createEntity();
expect(this.nNode.removeEntity(this.entity)).to.equal(this.nNode);
return expect(this.nNode.removeEntity(missingEntity)).to.equal(this.nNode);
```

<a name="node-type-updateentity"></a>
### updateEntity()
expects one argument with entity.

```js
return expectEntity(this.nNode, 'updateEntity');
```

adds entity if not on the list and it's compatible.

```js
this.nNode.updateEntity(this.entity);
return expect(this.nNode.head[symbols.bEntity]).to.equal(this.entity);
```

updates component references to current ones.

```js
var newAlpha;
this.nNode.addEntity(this.entity);
this.entity.replace(newAlpha = new this.cAlphaComponent);
this.nNode.updateEntity(this.entity);
expect(this.nNode.size).to.equal(1);
return expect(this.nNode.head).to.have.property(this.cAlphaComponent.typeName, newAlpha);
```

removes entity if it's no longer compatible.

```js
this.nNode.addEntity(this.entity);
this.entity.remove(this.cAlphaComponent);
this.nNode.updateEntity(this.entity);
return expect(this.nNode.size).to.equal(0);
```

returns node list itself.

```js
expect(this.nNode.updateEntity(this.entity)).to.equal(this.nNode);
expect(this.nNode.updateEntity(this.entity)).to.equal(this.nNode);
this.entity.remove(this.cAlphaComponent);
return expect(this.nNode.updateEntity(this.entity)).to.equal(this.nNode);
```

<a name="node-type-each"></a>
### each()
expects callback function in first argument.

```js
var nNode, toThrow;
nNode = this.nNode;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /callback function/, msg);
};
toThrow('void', function() {
  return nNode.each();
});
toThrow('null', function() {
  return nNode.each(null);
});
toThrow('number', function() {
  return nNode.each(1);
});
toThrow('bool', function() {
  return nNode.each(true);
});
toThrow('string', function() {
  return nNode.each('nothing');
});
toThrow('string', function() {
  return nNode.each({});
});
return toThrow('string', function() {
  return nNode.each([]);
});
```

calls callback for every item in the list in order.

```js
var otherEntity, spy;
this.nNode.addEntity(this.entity);
this.nNode.addEntity(otherEntity = this.createEntity());
spy = sinon.spy();
this.nNode.each(spy);
expect(spy).to.have.been.calledTwice;
expect(spy.firstCall.args[0][symbols.bEntity]).to.equal(this.entity);
expect(spy.firstCall.args[1]).to.equal(0);
expect(spy.secondCall.args[0][symbols.bEntity]).to.equal(otherEntity);
return expect(spy.secondCall.args[1]).to.equal(1);
```

passes any additional arguments to callback with node item being first.

```js
var spy, x, y;
this.nNode.addEntity(this.entity);
spy = sinon.spy();
this.nNode.each(spy, x = 1, y = 2);
return expect(spy).to.be.calledWith(sinon.match.object, x, y);
```

<a name="node-type-find"></a>
### find()
expects predicate function in first argument.

```js
var nNode, toThrow;
nNode = this.nNode;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /predicate function/, msg);
};
toThrow('void', function() {
  return nNode.find();
});
toThrow('null', function() {
  return nNode.find(null);
});
toThrow('number', function() {
  return nNode.find(1);
});
toThrow('bool', function() {
  return nNode.find(true);
});
toThrow('string', function() {
  return nNode.find('nothing');
});
toThrow('string', function() {
  return nNode.find({});
});
return toThrow('string', function() {
  return nNode.find([]);
});
```

calls predicate for every item in the list till match is found.

```js
var extraEntity, otherEntity, stub;
this.nNode.addEntity(this.entity);
this.nNode.addEntity(otherEntity = this.createEntity());
this.nNode.addEntity(extraEntity = this.createEntity());
stub = sinon.stub();
stub.onSecondCall().returns(true);
this.nNode.find(stub);
expect(stub).to.have.been.calledTwice;
expect(stub.firstCall.args[0][symbols.bEntity]).to.equal(this.entity);
expect(stub.firstCall.args[1]).to.equal(0);
expect(stub.secondCall.args[0][symbols.bEntity]).to.equal(otherEntity);
return expect(stub.secondCall.args[1]).to.equal(1);
```

passes any additional arguments to predicate with node item being first.

```js
var spy, x, y;
this.nNode.addEntity(this.entity);
spy = sinon.spy();
this.nNode.find(spy, x = 1, y = 2);
return expect(spy).to.be.calledWith(sinon.match.object, x, y);
```

<a name="node-type-onadded"></a>
### onAdded()
expects callback function.

```js
var onAdded, toThrow;
onAdded = this.nNode.onAdded;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /callback function/, msg);
};
toThrow('void', function() {
  return onAdded();
});
toThrow('null', function() {
  return onAdded(null);
});
toThrow('number', function() {
  return onAdded(1);
});
toThrow('bool', function() {
  return onAdded(true);
});
toThrow('string', function() {
  return onAdded('nothing');
});
toThrow('string', function() {
  return onAdded({});
});
return toThrow('string', function() {
  return onAdded([]);
});
```

invokes callback for every created node item when finish() is called.

```js
var spy;
this.nNode.onAdded(spy = sinon.spy());
this.nNode.addEntity(this.entity);
expect(spy).to.not.have.been.called;
this.nNode.finish();
expect(spy).to.have.been.calledOnce;
expect(spy.firstCall.args[0][symbols.bEntity]).to.equal(this.entity);
spy.reset();
this.nNode.finish();
return expect(spy).to.not.have.been.called;
```

invokes all callbacks for every created node item when finish() is called.

```js
var spy, spy2;
this.nNode.onAdded(spy = sinon.spy());
this.nNode.onAdded(spy2 = sinon.spy());
this.nNode.addEntity(this.entity);
this.nNode.finish();
expect(spy).to.have.been.calledOnce;
return expect(spy2).to.have.been.calledOnce;
```

<a name="node-type-onremoved"></a>
### onRemoved()
expects callback function.

```js
var onRemoved, toThrow;
onRemoved = this.nNode.onRemoved;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /callback function/, msg);
};
toThrow('void', function() {
  return onRemoved();
});
toThrow('null', function() {
  return onRemoved(null);
});
toThrow('number', function() {
  return onRemoved(1);
});
toThrow('bool', function() {
  return onRemoved(true);
});
toThrow('string', function() {
  return onRemoved('nothing');
});
toThrow('string', function() {
  return onRemoved({});
});
return toThrow('string', function() {
  return onRemoved([]);
});
```

invokes callback for every removed node item when finish() is called.

```js
var spy;
this.nNode.onRemoved(spy = sinon.spy());
this.nNode.addEntity(this.entity);
expect(spy).to.not.have.been.called;
this.entity.remove(this.cAlphaComponent);
this.nNode.removeEntity(this.entity);
expect(spy).to.not.have.been.called;
this.nNode.finish();
expect(spy).to.have.been.calledOnce;
spy.reset();
this.nNode.finish();
return expect(spy).to.not.have.been.called;
```

invokes all callbacks for every removed node item when finish() is called.

```js
var spy, spy2;
this.nNode.onRemoved(spy = sinon.spy());
this.nNode.onRemoved(spy2 = sinon.spy());
this.nNode.addEntity(this.entity);
this.entity.remove(this.cAlphaComponent);
this.nNode.removeEntity(this.entity);
this.nNode.finish();
expect(spy).to.have.been.calledOnce;
return expect(spy2).to.have.been.calledOnce;
```

keeps access to data of removed components.

```js
this.nNode.addEntity(this.entity);
this.nNode.onRemoved((function(_this) {
  return function(nodeItem) {
    expect(nodeItem).to.have.property(_this.cAlphaComponent.typeName, _this.alpha);
    return done();
  };
})(this));
this.entity.remove(this.cAlphaComponent);
this.nNode.removeEntity(this.entity);
return this.nNode.finish();
```

<a name="action"></a>
# Action
should be a function.

```js
return expect(Action).to.be.a("function");
```

expects name of action in the first argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected name/, msg);
};
toThrow('void', Action);
return toThrow('null', function() {
  return Action(null);
});
```

returns an action type object.

```js
return expect(Action(this.validName)).to.be.a("object");
```

returns a new object for every call.

```js
var actual, expected;
expected = Action(this.validName);
actual = Action(this.validName);
return expect(actual).to.not.equal(expected);
```

<a name="action-type"></a>
## type
passes the `instanceof` check toward the Action function.

```js
return expect(Action(this.validName)).to.be.an["instanceof"](Action);
```

passes `Action.prototype.isPrototypeOf` check.

```js
return expect(Action.prototype.isPrototypeOf(Action(this.validName))).to.be["true"];
```

should provide name of action type in @@name property.

```js
var aAction;
aAction = Action(this.validName);
return expect(aAction[symbols.bName]).to.equal(this.validName);
```

responds to `trigger` method.

```js
return expect(Action(this.validName)).to.respondTo('trigger');
```

triggered action object is returned from `trigger` call.

```js
return expect(Action(this.validName).trigger()).to.be.an("object");
```

responds to `each` method.

```js
return expect(Action(this.validName)).itself.to.respondTo('each');
```

each() expects function in the first argument.

```js
var each, toThrow;
each = Action(this.validName).each;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected iterator/, msg);
};
toThrow('void', each);
toThrow('null', function() {
  return each(null);
});
toThrow('string', function() {
  return each('test');
});
toThrow('number', function() {
  return each(1);
});
toThrow('bool', function() {
  return each(true);
});
toThrow('array', function() {
  return each([]);
});
return toThrow('object', function() {
  return each({});
});
```

responds to `finish` method.

```js
return expect(Action(this.validName)).itself.to.respondTo('finish');
```

allows to loop triggered actions with each method.

```js
var aType, spy;
aType = Action(this.validName);
aType.trigger();
aType.trigger();
aType.each(spy = sinon.spy());
return expect(spy).to.have.been.calledTwice;
```

provides `time` property equal to timestamp of action triggering.

```js
var aType, clock, expected;
aType = Action(this.validName);
clock = sinon.useFakeTimers(expected = Date.now());
aType.trigger();
clock.tick(500);
aType.each(function(action) {
  return expect(action.time).to.equal(expected);
});
return clock.restore();
```

provides `type` property equal to owning action type.

```js
var aType;
aType = Action(this.validName);
aType.trigger();
return aType.each(function(action) {
  return expect(action).to.have.property('type', aType);
});
```

provides `data` property equal to first argument from trigger call.

```js
var aType, expected;
aType = Action(this.validName);
aType.trigger(expected = {
  a: 10,
  b: false,
  c: "test"
});
return aType.each(function(action) {
  return expect(action).to.have.property('data', expected);
});
```

provides `meta` property equal to second argument from trigger call.

```js
var aType, expected;
aType = Action(this.validName);
aType.trigger(null, expected = {
  a: 10,
  b: false,
  c: "test"
});
return aType.each(function(action) {
  return expect(action).to.have.property('meta', expected);
});
```

provides `get` method that allows to retrieve property value from data argument.

```js
var aType, action, expected;
aType = Action(this.validName);
action = aType.trigger(expected = {
  a: 10,
  b: false,
  c: "test"
});
expect(action.get('a')).to.equal(expected.a);
expect(action.get('b')).to.equal(expected.b);
return expect(action.get('c')).to.equal(expected.c);
```

provides `set` method for setting properties on data object.

```js
var aType, action, expected;
aType = Action(this.validName);
action = aType.trigger();
action.set('test', expected = 200);
return expect(action.get('test')).to.equal(expected);
```

provides `size` property with number of currently triggered actions.

```js
var aType;
aType = Action(this.validName);
aType.trigger();
aType.trigger();
expect(aType.size).to.equal(2);
aType.finish();
return expect(aType.size).to.equal(0);
```

clears the list when `finish` is invoked.

```js
var aType, spy;
aType = Action(this.validName);
aType.trigger(Entity());
aType.trigger(Entity());
aType.each(function() {});
aType.finish();
aType.each(spy = sinon.spy());
return expect(spy).to.not.have.been.called;
```

keeps list of actions frozen until `finish` is called.

```js
var aType, spy;
aType = Action(this.validName);
aType.trigger(Entity());
aType.each(spy = sinon.spy());
aType.trigger(Entity());
expect(spy).to.have.been.calledOnce;
aType.finish();
aType.trigger(Entity());
aType.each(spy = sinon.spy());
return expect(spy).to.have.been.calledTwice;
```

<a name="system"></a>
# System
should be an object.

```js
return expect(System).to.be.an("object");
```

should respond to `define` method.

```js
return expect(System).itself.to.respondTo('define');
```

<a name="system-define"></a>
## define
expects name of system as string first argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected name/, msg);
};
toThrow('void', function() {
  return System.define();
});
toThrow('null', function() {
  return System.define(null);
});
toThrow('number', function() {
  return System.define(1);
});
toThrow('bool', function() {
  return System.define(true);
});
toThrow('array', function() {
  return System.define([]);
});
toThrow('object', function() {
  return System.define({});
});
return toThrow('object', function() {
  return System.define(new Function);
});
```

expects function as system initializer at second argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected function/, msg);
};
toThrow('void', function() {
  return System.define('test');
});
toThrow('null', function() {
  return System.define('test', null);
});
toThrow('string', function() {
  return System.define('test', 'str');
});
toThrow('number', function() {
  return System.define('test', 1);
});
toThrow('bool', function() {
  return System.define('test', true);
});
toThrow('array', function() {
  return System.define('test', []);
});
return toThrow('object', function() {
  return System.define('test', {});
});
```

returns system initializer function.

```js
var expected;
expected = function() {};
return expect(System.define('test', expected)).to.equal(expected);
```

sets @@name property on returned function.

```js
var actual, name;
actual = System.define(name = 'test', function() {});
return expect(actual[symbols.bName]).to.equal(name);
```

<a name="engine"></a>
# Engine
should be a function.

```js
return expect(Engine).to.be.a("function");
```

expects optional function initializer at first argument.

```js
var toThrow;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected function/, msg);
};
toThrow('string', function() {
  return Engine('str');
});
toThrow('number', function() {
  return Engine(1);
});
toThrow('bool', function() {
  return Engine(true);
});
toThrow('false', function() {
  return Engine(false);
});
toThrow('array', function() {
  return Engine([]);
});
return toThrow('object', function() {
  return Engine({});
});
```

returns engine instance.

```js
var actual;
actual = Engine();
expect(actual).to.be.an("object");
return expect(actual).to.be.an["instanceof"](Engine);
```

invokes function passed in first argument with extensible engine instance.

```js
var engine, spy;
engine = Engine((spy = sinon.spy()));
expect(spy).to.have.been.calledOnce.calledWith(engine);
return Engine(function(engine2) {
  expect(Object.isExtensible(engine2)).to.be["true"];
  engine[symbols.bDispose]();
  return engine2[symbols.bDispose]();
});
```

instance passes the `instanceof`.

```js
return expect(Engine()).to.be.an["instanceof"](Engine);
```

passes `Engine.prototype.isPrototypeOf` check.

```js
return expect(Engine.prototype.isPrototypeOf(Engine())).to.be["true"];
```

<a name="engine-instancegetnodetype"></a>
## instance.getNodeType()
should be a function.

```js
return expect(this.engine).to.respondTo('getNodeType');
```

should return node type for each component set.

```js
var nTest1, nTest2, nTest3;
nTest1 = this.engine.getNodeType([this.cAlphaComponent, this.cBetaComponent]);
nTest2 = this.engine.getNodeType([this.cBetaComponent, this.cAlphaComponent]);
nTest3 = this.engine.getNodeType([this.cAlphaComponent]);
expect(nTest1).to.be.an('object');
expect(nTest1).to.respondTo('each');
expect(nTest1).to.respondTo('updateEntity');
expect(nTest1).to.respondTo('onRemoved');
expect(nTest1).to.equal(nTest2);
return expect(nTest1).to.not.equal(nTest3);
```

should fill node type with existing entities.

```js
var firstEntity, nTest, secondEntity;
firstEntity = this.engine.addEntity([new this.cAlphaComponent, new this.cGamaComponent]);
secondEntity = this.engine.addEntity([new this.cAlphaComponent, new this.cBetaComponent]);
nTest = this.engine.getNodeType([this.cAlphaComponent]);
expect(nTest.size).to.equal(2);
return expect(nTest.head[symbols.bEntity]).to.equal(firstEntity);
```

<a name="engine-instanceaddentity"></a>
## instance.addEntity()
should be a function.

```js
return expect(this.engine).to.respondTo('addEntity');
```

should return new entity instance.

```js
var entity, entity2;
expect(entity = this.engine.addEntity()).to.be.an("object");
expect(entity).to.respondTo('add');
expect(entity).to.respondTo('has');
expect(entity).to.respondTo('get');
expect(entity2 = this.engine.addEntity()).to.not.equal(entity);
entity.dispose();
return entity2.dispose();
```

should return entity with components added.

```js
var alpha, beta, entity;
alpha = new this.cAlphaComponent;
beta = new this.cBetaComponent;
entity = this.engine.addEntity([alpha, beta]);
expect(entity.size).to.equal(2);
expect(entity.has(this.cAlphaComponent)).to.be["true"];
expect(entity.get(this.cBetaComponent)).to.equal(beta);
return entity.dispose();
```

<a name="engine-instanceentitylist"></a>
## instance.entityList
should be an object attached by Lill.

```js
expect(this.engine.entityList).to.be.an("object");
return expect(Lill.isAttached(this.engine.entityList)).to.be["true"];
```

contains engine owned entities.

```js
var entity1, entity2;
entity1 = this.engine.addEntity();
entity2 = this.engine.addEntity();
expect(Lill.has(this.engine.entityList, entity1)).to.be["true"];
return expect(Lill.has(this.engine.entityList, entity2)).to.be["true"];
```

removes disposed entities.

```js
var entity;
entity = this.engine.addEntity();
entity.dispose();
return expect(Lill.has(this.engine.entityList, entity)).to.be["false"];
```

<a name="engine-instanceaddsystem"></a>
## instance.addSystem()
should be a function.

```js
return expect(this.engine).to.respondTo('addSystem');
```

expects function at first argument.

```js
var engine, toThrow;
engine = this.engine;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected function/, msg);
};
toThrow('string', function() {
  return engine.addSystem('str');
});
toThrow('number', function() {
  return engine.addSystem(1);
});
toThrow('bool', function() {
  return engine.addSystem(true);
});
toThrow('false', function() {
  return engine.addSystem(false);
});
toThrow('array', function() {
  return engine.addSystem([]);
});
return toThrow('object', function() {
  return engine.addSystem({});
});
```

forbids to add same system initializer multiple times.

```js
var system;
system = mockSystem('again');
this.engine.addSystem(system);
return expect((function(_this) {
  return function() {
    return _this.engine.addSystem(system);
  };
})(this)).to["throw"](Error, /already added/);
```

sets @@name property to system1 if anonymous function is passed.

```js
var anon;
anon = new Function;
this.engine.addSystem(anon);
return expect(anon[symbols.bName]).to.equal('system1');
```

sets @@name property based on name property of the function.

```js
function namedFunction() {};
this.engine.addSystem(namedFunction);
return expect(namedFunction[symbols.bName]).to.equal('namedFunction');
```

sets @@name property to system2 for next anonymous function.

```js
var anon1, anon2;
anon1 = new Function;
anon2 = new Function;
function namedFunction() {};
this.engine.addSystems([anon1, namedFunction, anon2]);
return expect(anon2[symbols.bName]).to.equal('system2');
```

returns engine instance itself.

```js
return expect(this.engine.addSystem(mockSystem())).to.equal(this.engine);
```

invokes function when engine is already started.

```js
var systemAfter;
this.engine.start();
systemAfter = mockSystem('after');
this.engine.addSystem(systemAfter);
return expect(systemAfter).to.have.been.calledOnce;
```

<a name="engine-instanceaddsystems"></a>
## instance.addSystems()
should be a function.

```js
return expect(this.engine).to.respondTo('addSystems');
```

expects array of system initializers at first argument.

```js
var engine, toThrow;
engine = this.engine;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected array/, msg);
};
toThrow('void', function() {
  return engine.addSystems();
});
toThrow('null', function() {
  return engine.addSystems(null);
});
toThrow('string', function() {
  return engine.addSystems('str');
});
toThrow('number', function() {
  return engine.addSystems(1);
});
toThrow('bool', function() {
  return engine.addSystems(true);
});
toThrow('object', function() {
  return engine.addSystems({});
});
return toThrow('function', function() {
  return engine.addSystems(new Function);
});
```

returns engine instance itself.

```js
return expect(this.engine.addSystems([mockSystem()])).to.equal(this.engine);
```

<a name="engine-instancestart"></a>
## instance.start()
should be a function.

```js
return expect(this.engine).to.respondTo('start');
```

should invoke added system initializers.

```js
var system1, system2;
system1 = mockSystem('first');
system2 = mockSystem('second');
this.engine.addSystems([system1, system2]);
this.engine.start();
expect(system1).to.have.been.calledOnce;
return expect(system2).to.have.been.calledOnce;
```

expects optional callback at first argument.

```js
var start, toThrow;
start = this.engine.start;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected callback/, msg);
};
toThrow('string', function() {
  return start('str');
});
toThrow('number', function() {
  return start(1);
});
toThrow('bool', function() {
  return start(true);
});
toThrow('false', function() {
  return start(false);
});
toThrow('array', function() {
  return start([]);
});
return toThrow('object', function() {
  return start({});
});
```

fails when called more than once.

```js
this.engine.start();
return expect((function(_this) {
  return function() {
    return _this.engine.start();
  };
})(this)).to["throw"](Error, /has been started/);
```

propagates error during system initialization.

```js
this.engine.addSystem(mockSystem('failing', function() {
  throw 'it is failure';
}));
return expect((function(_this) {
  return function() {
    return _this.engine.start();
  };
})(this)).to["throw"](Error, /it is failure/);
```

provides engine instance to system initializer.

```js
var system;
system = mockSystem('withEngine', (function(_this) {
  return function($engine) {
    return expect($engine).to.equal(_this.engine);
  };
})(this));
this.engine.addSystem(system);
return this.engine.start();
```

invokes callback when async systems are initialized.

```js
var called;
called = false;
this.engine.addSystem(mockSystem('async', function($done) {
  return setTimeout((function() {
    called = true;
    return $done();
  }), 0);
}));
return this.engine.start(function() {
  expect(called).to.be["true"];
  return done();
});
```

invokes callback when no async systems are present.

```js
this.engine.addSystem(mockSystem());
return this.engine.start(function() {
  return done();
});
```

invokes callback with error during system initialization.

```js
var spy;
this.engine.addSystem(mockSystem('failing', function() {
  throw 'it is failure';
}));
spy = sinon.spy();
this.engine.start(spy);
expect(spy).to.have.been.calledOnce;
expect(spy.firstCall.args[0]).to.be.an["instanceof"](Error);
return expect(spy.firstCall.args[0].message).to.match(/it is failure/);
```

invokes callback with error during async system initialization.

```js
var spy;
this.engine.addSystem(mockSystem('failing', function($done) {
  return $done(new Error('it is failure'));
}));
spy = sinon.spy();
this.engine.start(spy);
expect(spy).to.have.been.calledOnce;
expect(spy.firstCall.args[0]).to.be.an["instanceof"](Error);
return expect(spy.firstCall.args[0].message).to.match(/it is failure/);
```

<a name="engine-instanceupdate"></a>
## instance.update()
should be a function.

```js
return expect(this.engine).to.respondTo('update');
```

adds created entity to compatible nodes.

```js
expect(this.nAlphaNode.size).to.equal(0);
expect(this.nBetaNode.size).to.equal(0);
this.engine.update();
expect(this.nAlphaNode.size).to.equal(1);
return expect(this.nBetaNode.size).to.equal(1);
```

removes disposed entity from nodes.

```js
this.engine.update();
this.eTestEntity.dispose();
expect(this.nAlphaNode.size).to.equal(1, 'alpha before update');
expect(this.nBetaNode.size).to.equal(1, 'beta before update');
this.engine.update();
expect(this.nAlphaNode.size).to.equal(0, 'alpha after update');
return expect(this.nBetaNode.size).to.equal(0, 'alpha after update');
```

removes incompatible entity from nodes.

```js
this.engine.update();
this.eTestEntity.remove(this.cAlphaComponent);
expect(this.nAlphaNode.size).to.equal(1, 'before update');
this.engine.update();
return expect(this.nAlphaNode.size).to.equal(0, 'after update');
```

invokes action type finish() method to clear action list.

```js
var spy1, spy2;
this.engine.onAction('test1', spy1 = sinon.spy());
this.engine.onAction('test2', spy2 = sinon.spy());
this.engine.triggerAction('test1');
this.engine.triggerAction('test2');
this.engine.update();
expect(spy1).to.have.been.calledOnce;
return expect(spy2).to.have.been.calledOnce;
```

allows to modify entity in Node.onAdded handler.

```js
this.nAlphaNode.onAdded((function(_this) {
  return function() {
    return _this.eTestEntity.remove(_this.cBetaComponent);
  };
})(this));
this.nBetaNode.onRemoved(function() {
  return done();
});
return this.engine.update();
```

processes actions that was triggered during another action.

```js
var spyFirst, spySecond, spyThird;
spyFirst = sinon.spy();
spySecond = sinon.spy();
spyThird = sinon.spy();
this.engine.onAction('third', (function(_this) {
  return function() {
    _this.engine.triggerAction('first');
    return spyThird();
  };
})(this));
this.engine.onAction('first', (function(_this) {
  return function() {
    _this.engine.triggerAction('second');
    return spyFirst();
  };
})(this));
this.engine.onAction('second', (function(_this) {
  return function() {
    _this.engine.triggerAction('third');
    return spySecond();
  };
})(this));
this.engine.triggerAction('first');
this.engine.update();
expect(spyFirst).to.have.been.calledOnce;
expect(spySecond).to.have.been.calledOnce;
expect(spyThird).to.have.been.calledOnce;
this.engine.update();
return expect(spyFirst).to.have.been.calledTwice;
```

<a name="engine-instanceonupdate"></a>
## instance.onUpdate
should be a function.

```js
return expect(this.engine).to.respondTo('onUpdate');
```

expects callback function.

```js
var onUpdate, toThrow;
onUpdate = this.engine.onUpdate;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected function/, msg);
};
toThrow('string', function() {
  return onUpdate('str');
});
toThrow('number', function() {
  return onUpdate(1);
});
toThrow('bool', function() {
  return onUpdate(true);
});
toThrow('false', function() {
  return onUpdate(false);
});
toThrow('array', function() {
  return onUpdate([]);
});
return toThrow('object', function() {
  return onUpdate({});
});
```

invokes passed callback when engine.update is invoked.

```js
var spy;
this.engine.onUpdate(spy = sinon.spy());
this.engine.update(10, 20);
return expect(spy).to.have.been.calledOnce.calledWith(10, 20).calledOn(this.engine);
```

<a name="engine-instancetriggeraction"></a>
## instance.triggerAction()
should be a function.

```js
return expect(this.engine).to.respondTo('triggerAction');
```

returns engine instance itself.

```js
var actual;
actual = this.engine.triggerAction('test');
return expect(actual).to.equal(this.engine);
```

triggers action for specified action name.

```js
var actionType;
this.engine.onAction('test', function() {});
this.engine.triggerAction('test', 20);
actionType = this.engine.getActionType('test');
return actionType.each(function(action) {
  expect(action.data).to.equal(20);
  return done();
});
```

<a name="engine-instanceonaction"></a>
## instance.onAction
should be a function.

```js
return expect(this.engine).to.respondTo('onAction');
```

expects action name in first argument.

```js
var onAction, toThrow;
onAction = this.engine.onAction;
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected name/, msg);
};
toThrow('number', function() {
  return onAction(1);
});
toThrow('bool', function() {
  return onAction(true);
});
toThrow('false', function() {
  return onAction(false);
});
toThrow('array', function() {
  return onAction([]);
});
toThrow('object', function() {
  return onAction({});
});
return toThrow('function', function() {
  return onAction(new Function);
});
```

expects callback function in second argument.

```js
var onAction, toThrow;
onAction = this.engine.onAction.bind(this.engine, 'test');
toThrow = function(msg, fn) {
  return expect(fn).to["throw"](TypeError, /expected callback/, msg);
};
toThrow('string', function() {
  return onAction('str');
});
toThrow('number', function() {
  return onAction(1);
});
toThrow('bool', function() {
  return onAction(true);
});
toThrow('false', function() {
  return onAction(false);
});
toThrow('array', function() {
  return onAction([]);
});
return toThrow('object', function() {
  return onAction({});
});
```

returns engine instance.

```js
return expect(this.engine.onAction('name', function() {})).to.equal(this.engine);
```

invokes callback for each triggered action when update is called.

```js
var data, expected, meta, spy;
data = {
  alpha: true,
  beta: false
};
meta = {
  alpha: false,
  beta: true
};
spy = sinon.spy();
expected = function() {
  var i;
  i = 0;
  return function(action) {
    spy.apply(null, arguments);
    if (i === 0) {
      expect(action.data).to.equal(data);
    } else if (i === 1) {
      expect(action.meta).to.equal(meta);
    }
    return i++;
  };
};
this.engine.onAction('test', expected());
this.engine.onAction('test', expected());
this.engine.triggerAction('test', data);
this.engine.triggerAction('test', null, meta);
this.engine.getActionType('not processed');
this.engine.update();
return expect(spy.callCount).to.equal(4);
```

<a name="engine-instancesize"></a>
## instance.size
is read-only property equal to 0 for empty engine.

```js
expect(this.engine).to.have.property("size");
this.engine.size = 500;
return expect(this.engine.size).to.equal(0);
```

returns number of entities in engine.

```js
var i, j;
for (i = j = 1; j <= 10; i = ++j) {
  this.engine.addEntity();
}
return expect(this.engine.size).to.equal(10);
```

<a name="engine-provide"></a>
## provide()
is function passed as second argument in engine initializer.

```js
return Engine(function(engine, provide) {
  return expect(provide).to.be.a("function");
});
```

cannot be called once engine initialization is over.

```js
Engine((function(_this) {
  return function(engine, provide1) {
    _this.provide = provide1;
  };
})(this));
return expect((function(_this) {
  return function() {
    return _this.provide();
  };
})(this)).to["throw"](Error, /initialized engine/);
```

expects name of injection in first argument.

```js
var toThrow;
toThrow = function(msg, value) {
  return Engine(function(engine, provide) {
    return expect(function() {
      return provide(value);
    }).to["throw"](TypeError, /expected injection name/, msg);
  });
};
toThrow('empty string', '');
toThrow('number', 1);
toThrow('bool', true);
toThrow('false', false);
toThrow('array', []);
toThrow('object', {});
return toThrow('function', function() {});
```

expects non-null value in second argument.

```js
var toThrow;
toThrow = function(msg, value) {
  return Engine(function(engine, provide) {
    return expect(function() {
      return provide('test', value);
    }).to["throw"](TypeError, /non-null value/, msg);
  });
};
toThrow('void');
return toThrow('null', null);
```

forbids to override injection with same name.

```js
return Engine(function(engine, provide) {
  provide('test', 0);
  return expect(function() {
    return provide('test', false);
  }).to["throw"](TypeError, /already defined/);
});
```

returns undefined.

```js
return Engine(function(engine, provide) {
  return expect(provide('test', '')).to.equal(void 0);
});
```

injects value to system initializer for named argument.

```js
var engine, system;
engine = Engine(function(engine, provide) {
  provide('bool', false);
  provide('num', 10);
  provide('str', 'string');
  return provide('obj', {
    someObject: true
  });
});
system = mockSystem('injected', function(bool, str, obj, num, nothing) {
  expect(bool).to.be["false"];
  expect(str).to.equal('string');
  expect(obj).to.eql({
    someObject: true
  });
  expect(num).to.equal(10);
  return expect(nothing).to.equal(null);
});
engine.addSystem(system);
return engine.start();
```

invokes function injection before passing to system initializer.

```js
var engine, spy, system;
spy = sinon.spy();
engine = Engine(function(engine, provide) {
  return provide('fn', spy);
});
engine.addSystem(system = mockSystem('injection', function(fn) {}));
engine.start();
return expect(spy).to.have.been.calledOnce.calledWithExactly(engine, system);
```

injects values returned from injection function.

```js
var engine;
engine = Engine(function(engine, provide) {
  return provide('dyn', function(engine, systemInitializer) {
    return systemInitializer[symbols.bName];
  });
});
engine.addSystem(mockSystem('expected', function(dyn) {
  return expect(dyn).to.equal('expected');
}));
return engine.start();
```