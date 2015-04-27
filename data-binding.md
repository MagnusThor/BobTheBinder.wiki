##About data-binding
Data-binding using Bob is easy. There is no need to inherit from proprietary types in order to wrap the model in accessors methods. You just  associate DOM elements with model data using a concise, readable syntax (`data-bind`). When your model mutates the DOM elements you associate automatically updates.

##data-binding syntax

A binding consists of the elements, the binder-name and the binder-value , these are separated using a colon (:) , a binding can consists of multiple bindings. A binding is expressed as follows for instance;

`<p data-bind="text:model.name">I will be replaced with the value of the .name property of the model.</p>

