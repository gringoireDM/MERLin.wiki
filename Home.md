![](https://github.com/gringoireDM/MERLin/raw/master/MerlinLogo.png)

MERLin' is a reactive framework that aims to simplify the adoption of an events based architectural style within an iOS apps. It emphasise the concept of modularity, taking to the highest level the principle of separation of concerns. 

MERLin' uses RxSwift to power the messaging design pattern chosen.

With high modularity comes high testability, control over dependencies and a lower build time.

# Why?

When a greenfield app is started, the analysis of its complexity drives the team to choose one, among many possible architectural design pattern to build each feature. Consistency, at that point, is important and while the development continues you might find your choice an overkill for many feature, or not good enough for more complex ones. 

I've seen apps built in VIPER where presenters were simply proxying the interactors. In fact the presenter didn't had much to do given the low feature's complexity. I also saw MVVM applications where the ViewModel was doing too much... What's the tradeoff? 

How do you choose an architecture that takes in account not the overall app complexity, but the complexity of any single feature? 

Asking myself this questions I found that the answer is: you can't. 

If your app is simple enough you might find common ground among features and be able to happily build them following the same architectural design pattern. Unfortunately, in real life if you choose VIPER soon or later you'll get a couple of features were presenter and interactor are overkill.

It's when I started thinking "wait... but when we use third party libraries, do we care about their specific architectural choices?" Obviously the answer is no. More curious developers might dig in their implementation but ultimately, we use the library as a black box. Give input -> expect an output -> do something with this output.

Can we treat our features as black boxes as well? 

That's when I started thinking about modularity. A Module representing a feature, initialised with some inputs, able to give me outputs.

That's when the `M` of merlin is born. 