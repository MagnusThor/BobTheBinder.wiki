#BobJS wiki

##About
Yet another MVVM framework - Bob The Binder is a tiny JavaScript framework for Model-View-View-Model that mainly is designed for real time applications. Awesome or super - heroic ?  No, it just reduces the list of things you have to worry about.

##Requirements

BobTheBinderJS works without any polyfill on the following browsers:

* Google Chrome 36+
* Opera 23 +

and with polyfill's applied BobTheBinder runs smoothly on the following browsers ( tested per 5th of Maj 2015)

* Firefox 36+
* IE 10+

_As BobTheBinderJS relies on Object.Observe a polyfill is a requirement for browsers that natively don't support that particular API_

##Data-binding

Declarative data-binding using Bob is a intuitive way of keeping the view and model syncronized. This is awesome because it minimizes DOM manipulation from the list of things you have to worry about. It doesnt matter if the model or the view changes, Bob makes sure it works both ways!


##Native JavaScript

Unlike many other frameworks, there is no need to inherit from roprietary types in order to wrap the model in accessors methods. Bob expects plain vanilla JavaScript objects. This makes your code easy to maintain,reuse, and attach or de-attach from Bob.

##How does it work?

This is the most simple example.

###JavaScript    


    var ViewModel = function () {
        this.item = {
            name: "John Doe",
            age: 40,
        }
    };

    var vm = new ViewModel();

    $(function() {
        Bob.apply(Bob.binders).bind($("#app"), vm);
    });

###html

    <div id="app">
        <p>
            The value if item.name is 
            '<mark data-bind="text:item.name"></mark>'
        </p>
        <div>
            <label>Name:</label>
            <input type="text" data-bind="value:item.name" />
        </div>
    </div>

##More basic examples 

More examples can be found at the following url 

http://magnusthor.github.io/BobTheBinder/

##Documentation

Right now the development and documentation is in progress.  We still are working on the "**Notifiers**" , a feature of Bob that simplifies and gives the opportunity to easily add bi-directional-data-synchronizations in real-time this not the main focus at the moment. The Wiki contains a brief description of what BobTheBinderJS contains.

##Roadmap

TBD 

##Todo app

Yes, of coz' there will be an **Todo app** example available soon.  
Until then you can have a look at a few simple examples found here - http://magnusthor.github.io/BobTheBinder/