# Tech Stacks For A SaaS Startup

Based on success and failure experiences, we provide a wide-ranging overview about startup tech stacks. Instead of surrendering to the number of choices, we provide concrete recommendations for many subareas of an IT-based startup. The focus of this article is on web-applications and mobile apps.

## SPAs vs. PHP — Two Worlds of Web Development

Throughout this article, we assume that a startup builds a full-stack web-app or smartphone app. For full-stack projects, one of the first questions is whether to use Single Page Applications (SPAs) or something like a PHP-framework. Whereas SPAs are (typically) running on a client, languages like PHP are running on a server. Although there exists an overlap between those two choices, I still consider them as two separated “worlds of web development”.

For this article, we only focus on SPAs. If we settle on SPAs, then this also influences the choice of our backend framework.

## Backend

Since we decided to focus on SPAs, our backend does not need to implement any user interface. Instead of a user interface, our backend should provide a Web-API. Therefore, we can rule out a whole bunch of “old” backend technologies like Ruby on Rails. To confine the scope, we only discuss three backend options that are particularly interesting: Node.js backends, Kotlin Backends, and Python Backends.

### Node.js Backends

If I were to build a full-stack (web)-application from scratch, then I would choose a Node.js backend. I see two main strengths of Node.js: The first strength is the option to build an entire app with TypeScript, such that both front-end and backend are built with TypeScript. Using TypeScript as the only core language can be advantageous for small teams on a tight release schedule. The second strength is the Node Package Manager (npm) ecosystem. npm is one of the greatest software ecosystems of the world. Many open-source libraries are specifically built for Node.js, leading to a further cut-down on development time.

### Kotlin Backends

The Java Virtual Machine (JVM) was and still is one of the largest software ecosystems of the world. In the backend space, the JVM is still relevant because of frameworks like Spring Boot or Ktor. Compared to the old Java world, Kotlin is a much more expressive and powerful language. There is no single feature that sets Kotlin ahead of Java. Instead, it is the combination of many improvements and features. Since Kotlin is a drop-in Java replacement, it is obviously well-suited for developers with a Java background.

### Python Backends

Although I like TypeScript and Kotlin more, there are startups where Python/Django is a valid backend choice. This is the case for my startup with a data science background. All our data scientists are working with Python. By using a Python backend, the transition from the data scientist’s desk to the production code is a very short path.
Our backend framework is Django. Django has proven well for spinning up a Web-API within a short time, using a Postgres database.

## Mobile Apps

Some IT-based startups might build mobile apps for Android and iOS. A primary question is whether to build multiple separate apps for Android/iOS/web or a single app with a cross-platform framework. A few years ago, a common recommendation was to build multiple separate apps because of the superior performance and user experience. However, I believe that this recommendation is no longer valid. In short, current recommendation is to start cross-platform development with Capacitor/React. While I recommend Capacitor/React, I cannot give a general recommendation for all apps. Also keep in mind that it is possible to mix Capacitor with any proportion of platform-specific code.

## Infrastructure And Deployment

For deployment, startups will typically use a “cloud-first”-infrastructure based on serverless services or containers. Docker is particularly developer-friendly because it enables to quickly spin up a local container and iterate fast. If we get the cache layers right, then a code change and rebuild of a Docker image is only a matter of a few seconds.
In contrast, I still have dreaded memories of an internship in a “pre-Docker-company”. This company built a monolithic application as a virtual machine (VM). The VM was scripted with Ansible and Vagrant. A build of this VM took more than 20 minutes! The developers had to setup various hacks to avoid rebuilding the VM whenever possible. Moreover, touching the Ansible Playbooks felt like crawling in the dark because it took so long to get feedback from the system. Nobody in the company wanted to touch those Playbooks, which is why I made some experimental changes during the internship. My conclusion is: Regardless of how we build applications, iteration speed should always be a first and foremost priority.
