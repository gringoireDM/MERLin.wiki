A module in MERLin' is a framework. It can be an EventsProducer and in this case it is responsible for capturing user interactions and exposing an Events Descriptor to events listeners. 

An Events Descriptor is a list of events that can be triggered by a module. Modules use `RxSwift` to define and describe events.

When creating a module it is necessary to create a class that acts as an interface with the outside world. This class must be of type `Module` (or a subclass of Module) and it should expose a personalised event layer.

The module class is the entry point of a module and is the correct place to perform configuration and dependency injection of the components in the module. For example, if you are working with an MVVM architecture the module class is the correct place to set up connections between the view and the view-model, inject dependencies for data interaction, etc.

A module can expose interfaces for objects it uses and manipulates, but will never expose the real object implementation in respect to the SOLID principles. In fact it should be useable as a black box without knowing which is its particular architectural implementation. 

A module is not always exposing a single ViewController. Each module might even have an internal navigation system to fulfil the purpose of the module. For example a product list might have an internal navigation to fulfil the change of sorting options and filtering. This kind of approach should be used in case a particular viewController will never be re-used or needed in other contexts;

## Build contexts

To build a module instance, a build context is required. A Build context represents the initial conditions that triggered the module to be built, for example a product detail page Module will need the id of the product it must show, as well as the Product List module will need the id of the category it has to display. It will also contain a disambiguation variable declaring which routing flow caused the creation of the module.