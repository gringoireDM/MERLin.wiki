Routing in this architectural model is a plug-in implemented through events listener. Whenever an event can be transformed as a routing event the `RoutingEventsListener` interested in that particular event will transform the event into a routing step. Each `RoutingEventsListener` has a reference to a Router that then will be able to transform the RoutingStep into an actual UI action (push, present and so on).

Routers are the only objects that have a strong connection with the module manager so that they can ask it for a viewController to perform a specific routing step.

Routers have references to the module manager, but this still happens through abstraction; in fact Routers use ViewControllerFactory. (Routers do not know about the existence of modules)

When a router is asked to perform a routing step, the router will ask the module manager to transform the routing step into a viewController they can use to push/present on screen.

![Routing Flow](https://github.com/gringoireDM/MERLin/blob/master/MERLinFlow.png)

