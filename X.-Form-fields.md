##"value" binding

When binding the model to form-fields such as `<input>` you use the "value" binder. 

     <input type="text" id="name" data-bind="value:name" />

This applies when the elements that can be tied directly to an object property. 

##"selectchange" binding (select)

When binding to a collection (array ) of objects and properties to a `<select>` form fields you must use this syntax

      <select id="list" data-options="options" data-bind="selectchange:options" data-with="$root.likes.value">
                        <option data-bind="text:value,value:value,select:$root.likes.value"></option>
       </select>

Provide the `<select>` with the options from the model using the "selectchang"e binder , associate the object of the model that will contain the "result" of the selected options by using `data-with`.  Using _$root_ will refer to the "root" of the model of ours.

Futher on as the options provided in the `selectchange` binder will be rendered within the descendants of the DOM element associated.    

          <option data-bind="text:value,value:value,select:$root.likes.value"></option>


The descendants shown above will pick the text from the value property if each item in the collection (array ) provided as well as the actual value of the option is based on the same property.  whether the element is selected or not is determined by the "select" binder , in this case `$root.likes.value`

A model related to the example above looks like this:

       var ViewModel = function () {
            this.name = "Iggy pop";
            this.options = [
                 { value: 'Soda' },
                { value: 'Beer' },
               
                { value: 'Coffe' },
                { value: 'Milkshake' }
            ];
        };



