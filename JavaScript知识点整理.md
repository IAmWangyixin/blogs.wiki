# 继承以及优缺点整理
[本章节对应demo练习](https://github.com/wangyimei/learing-code/blob/master/src/object)
在学习继承的相关知识点之前，先整理一下创建对象的几种模式以及它们的优缺点

## 创建对象模式以及优缺点整理
背景：最初是使用**Object构造函数**和**单个字面量**创建单个对象。
缺点：使用同一个接口创建多个对象，会产生大量重复的代码。
为了解决这个问题，使用了工厂模式的一种变体。
### 工厂模式
考虑到ECMAScript中无法创建类，就使用函数来封装以特定接口创建对象的细节。

```
function createPerson(name, age, job) {
    var o = Object.create(null)
    o.name = name
    o.age = age
    o.job = job

    o.sayName = function () {
        console.log(this.name)
    }
    return o
}

var person1 = createPerson('test1', '18', 'student')
var person2 = createPerson('nina', '2*', 'web developer')
```
解决了上述问题，无论调用多少次，只返回包含三个属性的对象；缺点：创建的对象原型指向null，无法识别对象。
### 构造函数
```
function Person() {
    this.name = 'Tylor'
    this.songs = ['You Belong With me']
    this.sayName = function () {
        console.log(this.name)
    }
}

function Child() {
    Person.call(this)
}
var child0 = new Child()
console.log(Object.getPrototypeOf(child0) === Child.prototype) // true
var child1 = new Child()
child1.songs.push('What')
var child2 = new Child()
console.log(child2.songs) // ['You Belong With me']
```
使用构造函数创建实例，必须用`new`操作符，意味着可以将它的实例标识为一种特定的类型。缺点：每个方法都要在每个实例上创建一遍，若将函数提到全局，可解决这个问题，但又会污染全局作用域。因为该函数实际只能被某个对象调用。
### 原型模式
```
function Person() {
}

var friend = new Person()
Person.prototype.sayHi = function () {
    console.log('hello')
}

Person.prototype = {
    // constructor: Person,
    name: 'prototype',
    friends: ['a', 'b'],
    sayName: function () {
        return this.name
    }
}

var person1 = new Person()
var person2 = new Person()
person1.friends.push('c')

console.log(person1.sayName === person2.sayName) // true
console.log(person1.friends === person2.friends) // true
console.log(person1.constructor == Object) // true
console.log(friend.constructor == Person) // true

console.log(friend.sayHi()) // 'hello'
console.log(friend.sayName) // undefined
```
特点：所有对象实例共享它所包含的属性和方法，这即是原型模式的优点也是它的缺点，对于引用类型的属性来说，这个问题比较突出。
需要注意的是：如果设置构造函数的`prototype`为对象字面量形式创建的新对象，那么`constructor`将不再指向该构造函数，并且会切断了现有原型与任何之前已存在的对象实例之间的关系。

## `constructor`、`_proto_`、`prototype`
开始继承前，还要再捋捋这三个到底是啥。
### 原型对象
只要创建了一个新函数，就会（根据一组特定的规则）为该函数创建一个`prototype`属性，这个属性指向函数的原型对象。在默认情况下，所有的原型都会自动获得一个`contructor`属性，这个属性包含一个指向`prototype`属性所在函数的指针。当调用构造函数创建一个新实例，新实例中会包含一个(`_proto_`)指向构造函数的原型对象。

再总结一下：`prototype`是（构造）**函数**的一个属性，指向函数的原型对象；`constructor`是**原型对象**默认属性，指向（构造）函数；`_proto_`是构造函数**实例**的属性，指向构造函数的原型对象。
### 重写原型对象
假设创建了一个`Person`构造函数，如果将`Person.prototype`设置为等于一个以字面量创建的对象，那么`constructor`就不再指向`Person`了，而是指向`Object`（也就是等于以字面量创建对象的`constructor`了，重新赋值了嘛。）；如果`constructor`很重要的话，可以重新设置其值为`Person`。重写原型对象还会切断**现有原型**与之前**已存在实例**之间的联系；已存在实例引用的仍然是最初的原型。
## 继承
许多OO语言支持两种继承方式：接口继承和实现继承。ECMAscript只支持实现继承，其实现继承主要是依靠原型链来实现。
### 原型链继承
基本思想：利用原型让一个引用类型继承另一个引用类型的属性和方法。
```
function SuperType() {
    this.property = '111'
    this.color = ['violet', 'orange']
}

function SubType() {
}

SubType.prototype = new SuperType()

var instance1 = new SubType()
instance1.property // '111'
// 但是问题如下：
instance1.color.push('red')

var instance2 = new SubType()
instance2.color // ['violet', 'orange', 'red']
```
缺点：1.包含引用类型的原型，原型属性会被所有实例共享；2.实例不能向超类传参，也就是说不能在不影响所有对象实例的情况下，给超类型的构造函数传参。
### 借用构造函数(经典继承)
```
function SuperType(name) {
    this.name = name
    this.color = ['violet', 'orange']
}

function SubType(name) {
    SuperType.call(this, name)
}

var instance1 = new SubType()
instance1.color.push('white')

var instance2 = new SubType(passenger)
instance2.color // ['violet', 'orange']
//可传参
instance2.name //'passenger'

// 问题是：
SuperType.prototype.age = '18'
SuperType.prototype.sayName = function() {
    console.log(this.name)
}

var instance3 = new SubType()
instance3.age   //undefined
instance3.sayName //undefined
```
优点：每个实例都会具有自己的属性;实例可向超类型传参。

缺点：实例的方法无法复用；超类型的原型中的属性和方法，子类型无法继承。
### 组合继承（最常用的继承模式）
```
function SuperType(name) {
    this.name = name
    this.color = ['violet', 'orange']
}

SuperType.prototype.age = '18'
SuperType.prototype.sayName = function() {
    console.log(this.name)
}

function SubType(name, job) {
    SuperType.call(this, name) // 第二次调用
    this.job = job
}

SubType.prototype = new SuperType()  // 第一次调用
// 组合继承的问题（创建了不必要的属性，通过构造函数覆盖该属性）
console.log(SubType.prototype.color) // [ 'violet', 'orange' ]
SubType.prototype.constructor = SubType
SubType.prototype.sayJob = function() {
    console.log(this.job)
}

var instance1 = new SubType('test1', 'student')
instance1.color.push('blue')
instance1.sayName()  // 'test1'

var instance2 = new SubType('nina', 'web developer')
instance2.color //['violet', 'orange']
instance2.sayJob() //'web developer'
```
组合继承避免了原型链和借用构造函数的缺点，融合了两者的优点，成为Javascript中最常用的继承模式。

缺点：无论什么情况，都需要调用两次超类构造函数；不得不在调用子类型构造函数中重写对象实例的属性。
## 寄生组合式继承
通过借用构造函数继承属性，通过原型链的混成形式继承方法。解决了组合继承的问题。
```
function SuperType(name) {
    this.name = name
    this.color = ['violet', 'orange']
}
SuperType.prototype.age = '18'
SuperType.prototype.sayName = function() {
    return this.name
}
function SubType(name, job) {
    SuperType.call(this, name)
    this.job = job
}
// 留意
function F() {}
F.prototype = SuperType.prototype;
SubType.prototype = new F()
SubType.prototype.constructor = SubType
SubType.prototype.sayJob = function() {
    return this.job
}
```
该方式只调用了一次`SuperType`构造函数，并且因此避免了在`SubType.prototype`上创建不必要的、多余的属性。所以普片认为寄生组合式继承是最理性的继承范式。