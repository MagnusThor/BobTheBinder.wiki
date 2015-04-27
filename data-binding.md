##About data-binding
Data-binding using Bob is easy. There is no need to inherit from proprietary types in order to wrap the model in accessors methods. You just  associate DOM elements with model data using a concise, readable syntax (`data-bind`). When your model mutates the DOM elements you associate automatically updates.

##Data-binding syntax

A binding consists of the elements, the binder-name and the binder-value , these are separated using a colon (:) , a binding can consists of multiple bindings. A binding is expressed as follows for instance.

`<p data-bind="text:item.name,click:sayHello"></p>`

***

##Bindings

TBD

***

##Binding value

Binding value are properties (variables) bound to your model, primitives, objects etc.  You cannot directly use [JavaScript expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators) as your binding value.

`<mark data-bind="text:item.name"></mark>`

Where the value will be the .name property of the view models item object

    var ViewModel = function () {
        this.item = {
            name: "John Doe",
            age: 40,
        }
    };


This will give us rendered results as follow.

    <p>
    The value if item.name is '
    <mark data-bind="text:item.name">
        John Doe
    </mark>
    '
</p>

***