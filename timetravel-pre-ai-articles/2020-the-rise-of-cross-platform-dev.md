# Develop Apps Twice As Fast - The Rise Of Cross-Platform Development

The landscape of app development has changed dramatically over the last five years. In light of this change, there is still a major decision when developing a new Android/iOS-app: Should we either develop two separate apps for Android and iOS, or should we use a cross-platform framework? Despite the controversy of this question, I claim the following:

- **(1.) There exist right and wrong frameworks for every app, and picking a wrong framework leads to higher costs and/or a decline in quality.**
- **(2.) Those "right and wrong" frameworks are changing every few years.**

The outcome of picking a "wrong" framework can be very different. In the best case, it will only cost us more money without any further effects. In the worst case, it can slow down an entire business and lead to failed quality-goals. The first half of this article discusses the business implications of this framework decision, whereas the second half discusses technical details. If you do not care about either business matters or technical matters, then feel free to skip one half of this article.

## Time Savings Are Quality

Choosing a right framework is not only about development costs. Instead, the developer's productivity has a direct impact on app-quality. Consider a common scenario: We have a team between two and seven developers to deliver an app within a given time-frame. If those developers are spending time for a suboptimal framework, then this will likely lead to a decay in quality. For example, they have less time for optimizing the user experience. They have less time for writing tests. They have less time for improving quality in a pro-active manner instead of only responding to bug reports. **Therefore, in a fixed-size developer team, time savings may be directly related to app-quality.**

## Challenge Common Sayings

Now let's get into the business of choosing a good app-framework. Remember, a major decision is whether or not we should develop multiple separate apps for iOS/Android/web. Consider the following saying that was common a few years ago:

> "Only native apps can achieve the best user experience. Cross-platform frameworks do not achieve the expected performance."

A few years ago, I partially agreed to these sayings. Indeed, cross-platform frameworks were rather limited compared to native Android/iOS-apps. However, in such a rapidly-changing field, it is very dangerous to repeat common sayings just because those sayings have been repeated a lot of times. Instead, we need to challenge and reassess our frameworks every few years. To make such a reassessment, this article compares three different frameworks in-depth:

- Android's native UI framework, targeting only Android.
- The SwiftUI framework, targeting only iOS.
- The Capacitor/React framework, targeting all of Android/iOS/web/PCs.

We focus on those three frameworks because they are particularly successful and widespread. Nevertheless, the technical half of this article also discusses alternative frameworks.

## Executive Summary

The results of the technical deep-dive in the lower half of this article are as follows:
**Native app development still has its niche, but cross-platform development outperforms native development for most apps.**
This means that cross-platform development is now more viable than it was a few years ago. Two major changes have increased the value of cross-platform development: Firstly, the web-ecosystem improved dramatically over the last years. Secondly, the "Capacitor-tool" filled a critical niche that was previously unfilled in the cross-platform world. In other words, Capacitor finally got it right to enable cross-platform development without any major limitations.

## How Much Time Does Capacitor Save

In app-development, time is money. Therefore, this article is all about developer-time. Of course this depends on many variables, but here are some guidelines that I believe to be realistic:

- Capacitor saves 66% time for apps that target web + iOS + Android.
- Capacitor saves 50% time for apps that target iOS + Android.
- Capacitor saves 10% time compared to apps that target only Android and use Android's native UI framework.
- Capacitor has a 10% overhead compared to apps that target only iOS and use SwiftUI.

## Skills And Knowledge

When making a decision for an app-framework, it is critical to consider the developers that are supposed to use the framework. After all, a discussion about cost savings should always take the human implications into accounts.

**Native skills:** For native apps, the required skills include highly-specific platform knowledge for either iOS or Android. Due to the learning curves, it is rare to find developers who are excellent at both iOS and Android. Therefore, it is common to have two separate teams that specialize in either Android or iOS. Obviously, those two teams are not always affordable for small- to medium-sized projects.

**Capacitor skills:** For Capacitor, the required skills include modern TypeScript-development with frameworks like React. If a web-developer is already using TypeScript, then the switch to Capacitor is easier.
With Capacitor, we may also native skills in addition to web-development skills. But the good news is that it suffices to have one or two team members with native skills.

## Long-term Support

When making a decision for an app-framework, long-term support might be an important business criterion.
In terms of long-term support, Capacitor/React is an excellent choice. Although React has changed rapidly in recent years, many core principles remained stable. In fact, I believe that React is more stable than the native UI frameworks that have been created by Google or Apple. And even in the unlikely event that the maintenance of Capacitor stops, it should be easy to replace Capacitor with similar tools.

## Part 2 - Technical Evaluation

Having talked about business criterion's, let's finally get into technical details. After all, we want to validate the above-stated assertions with credible arguments. Before we get into the technical comparison, let us first explain what Capacitor is.

### What Is Capacitor

Capacitor is a simple tool for cross-platform app development. "Simple" means that Capacitor does not have a lot of code. Capacitor does not try to solve every problem of cross-platform development. In particular, Capacitor does not try to replace the native tools from Google and Apple. Instead, Capacitor provides the following functionality to augment native tools:

- Interfaces for bridging a WebView with native code.
- Command-line tools for synchronizing web-code with native projects.
- An ecosystem of plugins for a few common native tasks (e.g. splashscreen, native storage and so on).

This turns out to be a great design choice. Whereas other cross-platform tools suffer from the huge complexity of native tools, Capacitor keeps it simple and stupid. This makes it possible to easily resolve potential bugs. Should something go wrong, then Capacitor is simple enough to step through with a native debugger, instead of having to rely on documentation.
Be aware that this design choice comes with a trade-off: To use Capacitor effectively, we need native skills in addition to web-skills. Nevertheless, using native skills is better than getting stuck with a tool that tries to abstract too much complexity.

## Capacitor vs. Native Apps

Having explained what Capacitor is, we will now compare Capacitor against native frameworks. We compare the frameworks with respect to the following criterion's:

- **C1 - The UI framework:** How good is it for building user interfaces?
- **C2 - Library ecosystem:** Which libraries are available to save time?
- **C3 - Functionality and performance:** What are the fundamental limitations?
- **C4 -Debugging:** How well can we resolve complex bugs?
- **C5 - Iteration speed:** How fast is the development process?
- **C6 - Programming languages:** How good is the language support?

## Framework Choices

Before we get into those criterion's, let us first specify what we are comparing. For Android, we consider Android's XML-UI with common libraries like android.view. For iOS, we consider native iOS-apps that are built with SwiftUI. For Capacitor, we consider React-apps that use Ionic/Material-UI or similar UI components. Now you might ask yourself:

> Why is this article about React-apps? I can build Capacitor-apps with Angular or another framework!

This is entirely true, but we need to make some choices to talk about real app development. Capacitor itself is not a complete framework. Therefore, we choose React because it is a great UI framework that integrates with many third-party components. Nevertheless, most parts of this article remain valid if you use Angular instead of React.

## Criterion 1: The UI Framework

The UI framework is a critical part of any app development framework. After all, app development is centered around user interfaces. To compare UI frameworks, we compare (1.) SwiftUI, (2.) Capacitor/React and (3.) Android's native UI framework.
Note that React is not a complete UI framework on its own. Instead, React is typically combined with component-libraries like Ionic or Material-UI. Having said that, let's start with SwiftUI.

**SwiftUI:** SwiftUI is great for building apps that look similar to most other iOS apps. The development speed of SwiftUI is good, yielding quick results that are presentable to users. However, SwiftUI is not so good for building complex, non-standard UIs. To summarize, SwiftUI is a great framework if we do not deviate too much from standardized iOS apps.

**Capacitor/React:** Non-standard UIs are a strength of Capacitor/React. With React, we have a huge choice of third-party components to build whatever UI we like. Replicating those third-party components with SwiftUI would be a time-consuming work. On the other hand, the flexibility of React means that we need to make more choices on our own. To summarize, there is no clear winner between SwiftUI and React. What is better depends on the kind of user interface that we are building.

**Android Native:** Android's native UI framework is arguably the worst of all three. It is painful for building complex UIs, and it is also painful for building simple UIs. Even simple tasks like showing a list of items are more complicated than they should be. To show a list of items, we might need several adapters, XMLs and other cruft. Android's XML format is not good compared to React + CSS. For example, Android's XML debugging tools are inferior to the Chrome DevTools.
Finally, Android's UI framework encourages an inferior coding style compared to SwiftUI's and React's declarative coding style.
To be fair, things have improved in recent years. Android has replaced some of the old cruft with improved UI components. However, Google has only recently started to replace the current UI framework with modern alternatives (Jetpack Compose/Flutter).

## Criterion 2: Library Ecosystem

For Capacitor/Android-native/SwiftUI, we have npm, Gradle and CocoaPods as package managers. Out of those three, I deem npm as a clear winner. npm is one of the greatest software ecosystems that ever existed.
Capacitor is able to profit from many highly-specialized npm-packages that do not have any Gradle- or CocoaPods-equivalent. With npm, Capacitor apps have a choice between many different UI components. For example, Ionic and Material-UI are two great libraries that provide UI components for Capacitor-apps. Moreover, npm can be a huge advantage for complex UI elements. For example, npm provides dozens of sophisticated chart libraries to visualize data points.

## Criterion 3: Functionality And Performance

A few years ago, cross-platform apps were technically limited compared to native apps. Cross-platform apps did not have access to certain features, or they were several months behind the newest innovations in native frameworks.
Fortunately, with the advent of Capacitor, this is no longer true. The reason is that Capacitor enables to mix and match TypeScript with native code. Unlike earlier cross-platform frameworks, Capacitor does not generate any native code. Instead, Capacitor treats all native code as first-class citizen that is tracked by our version control. This makes it easy to expand the native code without ceremony. For example, if a specific feature is too slow for TypeScript, then we can easily implement the feature with native code. Furthermore, Capacitor enables to do performance optimizations with native tools (e.g. Xcode, Android Studio). Therefore, I make the following performance-claim:
**Without any limitation, Capacitor provides all the capabilities that are provided by native frameworks. Therefore, the skills and resources of developers are the largest performance-constraint of Capacitor-apps.**

## Criterion 4: Debugging

A few years ago, debugging was a huge pain point of cross-platform frameworks. Cross-platform frameworks were generating a huge pile of code. All too often, the generated code did not work as expected. Debugging the generated code was a pain in the ass because the code was hard to tweak manually. Fortunately, with the advent of Capacitor, this is no longer true. Capacitor treats all native code as first-class citizen that is tracked by our version control. This makes it easy to use the native debuggers of Android Studio or Xcode. For example, this makes it easy to apply bug-fixes in the native code. Hence, Capacitor's native debugging is equally powerful as the native frameworks.
With respect to UI debugging, I consider Capacitor as even more powerful than the native frameworks. The reason is that Chrome DevTools inspect the "UI tree" (DOM) in a much better way than the current native tools. Moreover, Capacitor/React has access to very powerful state-debugging tools like Redux DevTools.

## Criterion 5: Iteration Speed

With respect to iteration speed, I believe that Capacitor/React has a slight advantage over native apps. Thanks to Webpack Dev Server, hot reloading works pretty well for React apps. Thanks to Chrome DevTools, interactive experiments with React-components are possible. For example, Chrome DevTools enables to interactively tweak CSS properties to tweak the user interface. All of this can be done both in the browser or with native devices. In particular, Capacitor provides the capability to run a native app with hot reloading via Webpack Dev Server.
Fortunately, also the native frameworks made efforts to speedup the development iterations. For example, SwiftUI has copied many great concepts from React-apps.

## Criterion 6: Programming Languages

For Capacitor/Android-native/SwiftUI, the dominating languages are TypeScript, Kotlin and Swift. The good news is that all of those languages are way better than their predecessors JavaScript/Java/Objective-C.
Among the greatest features are the type systems of those three languages. Before TypeScript/Kotlin/Swift, programmers were plagued with inferior type systems. Either they were using a clumsy and unproductive type system (e.g. Java 6), or they were using no reasonable type-checking at all (e.g. JavaScript). With the advent of TypeScript/Kotlin/Swift, we now have type systems that consistently outperform languages like Java or JavaScript. Hence, TypeScript/Kotlin/Swift raised the bar for both quality assurance and developer productivity.
Nevertheless, I consider Kotlin to be the slightly superior language. Firstly, Kotlin's type system is safer than TypeScript's type system. Secondly, Kotlin's coroutines are more flexible than TypeScript's promises. For example, coroutines orchestrate parallel code very well, whereas promises are more restricted to asynchronous code. Of course, there are a many more differences between those languages. For example, Kotlin has a better support for immutability, whereas TypeScript has a great support for composite type-structures.

## Conclusion

The conclusion of those seven criterion's is that Capacitor is superior to native frameworks for most "typical" cross-platform apps.

## The Future Of Cross-platform

As of 2021, Capacitor wins the cross-platform race. In 2025, the situation might be completely different. Right now, Google is developing two entirely new UI frameworks: Jetpack Compose and Flutter. One problem with those frameworks is that they entirely depend on Google, and Google is known for killing large software projects at any time. Moreover, Jetpack Compose only works for Android. Nevertheless, I expect that Jetpack Compose or Flutter will at least outclass Android's current UI framework.
In the iOS world, SwiftUI is the shiny newcomer. I expect SwiftUI to replace Storyboards. Other than that, I do not expect any adoption because SwiftUI is limited by Apple. If somebody manages to actually overtake Capacitor, then it will be rather Google than Apple.
