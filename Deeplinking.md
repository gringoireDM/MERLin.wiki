MERLin' provides an easy way to make a page deeplinkable. In fact to make that happen it is as easy as make the module conforming to the `Deeplinkable` protocol, or to the `DeeplinkContextUpdatable` protocol

`Deeplinkable`: Means that your module can be deeplinked but its content will never be updated. This means that any new deeplink that should open the same module will create a new instance of it instead of updating the current one.

`DeeplinkContextUpdatable`: Means that your module can be deeplinked, and if a new deeplink occurs that should generate an instance of the same module type currently on screen, this can be recycled to accommodate the new deeplink instead of pushing on screen a new instance.

## Deeplinkable conformance

To conform `Deeplinkable` all it's requested is to provide 

- the schemas the module can respond to (ex.: `["myapp", "my_app", ...]`
- the regexes that the module will use to parse the deeplink 
- the class of the ViewController that corresponds to the deeplink
- a function that will build the module from the deeplink
- a function that given a module instance, can return a deeplink url that represents the module in its current state

## DeeplinkContextUpdatable conformance

A `DeeplinkContextUpdatable` needs to conform `Deeplinkable` plus it requires the `updateContext(fromDeeplink:)` function to be defined.

This function will have the duty to decide if the context can be updated, and how to update the context to reflect the changes in the module required by the deeplink.

Example: A `ProductDetailModule` will have to update the product id variable of the context to show the details of the new product.

If the return of this update is false, the default implementation of the `route(toDeeplink:)` function of the router will cause the creation of a new module through the `module(fromDeeplink:)` function.