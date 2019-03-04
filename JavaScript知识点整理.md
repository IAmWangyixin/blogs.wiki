# 创建对象模式以及优缺点整理
[本章节对应demo练习](https://github.com/wangyimei/learing-code/blob/master/src/object)
背景：最初是使用**Object构造函数**和**单个字面量**创建单个对象。
缺点：使用同一个接口创建多个对象，会产生大量重复的代码。
为了解决这个问题，使用了工厂模式的一种变体。
## 工厂模式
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

var person1 = createPerson('test1', '18', 'sudents')
var person2 = createPerson('nina', '2*', 'web developer')
```
解决了上述问题，无论调用多少次，只返回包含三个属性的对象；缺点：创建的对象原型指向null，无法识别对象。
## 构造函数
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
## 原型模式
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
特点：所有对象实例共享它所包含的属性和方法，这即是原型模式的优点也是它的缺点，对于引用类型的属性来说，这个问题比较突出；需要注意的是：如果设置构造函数的prototype为对象字面量形式创建的新对象，那么constructor将不再指向该构造函数，并且会切断了现有原型与任何之前已存在的对象实例之间的关系。