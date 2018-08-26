The messaging system of this framework works based on the idea that if a module is an `EventsProducer` it will expose an `EventsDescriptor`.

An `EventsDescriptor` is usually a class that collects a series of `RxSwift` observables that will emit events as soon as the right interaction happens. 

Example:

```swift
public class ProductDetailPageEvents: EventsDescriptor {
    public var viewControllerOnScreen: BehaviorSubject<Bool>?  = BehaviorSubject<Bool>(value: false)
    public var productLoaded = PublishSubject<FullProductProtocol>()
    public var didAddToCart = PublishSubject<BagProductProtocol>()
    public var didAddProductToWaitlist = PublishSubject<FullProductProtocol>()
    public var didShareProduct = PublishSubject<MinimumProductProtocol>()
    public var didChangeSize = PublishSubject<ProductSizeProtocol>()
    public var didChangeColor = PublishSubject<ProductColorProtocol>()
    
    
    public var allEventsDescriptions: [Observable<String>] {
        return [
            viewControllerOnScreen!.map { "PDP on screen: \($0)" },
            productLoaded.map { "Full product loaded \($0.remoteId)" },
            didAddToCart.map { "Product added to cart \($0.remoteId)" },
            didAddProductToWaitlist.map { "Product \($0.remoteId) added to waitlist." },
            didShareProduct.map { "Product \($0.remoteId)" },
            didChangeSize.map { "User selected a size for the product: \($0.value)" },
            didChangeColor.map { "User selected a color for the pdorudt: \($0.label)" }
        ]
    }
}
```

This class `ProductDetailPageEvents` is exposing all the events that can happen on a Product Detail page.

The user can add the product to the cart, to the waitlist, he can share the product, change its size and colour. You can add to this class any event you believe it makes sense for your events listeners to be tracked. for example you might want to track users behaviours like `didSwipeImage` to track in an analytics events listener that the user used the swipe feature of the image carousel. This events list can be unlimited and all depends on your requirements and which events actually makes sense for your module to expose.