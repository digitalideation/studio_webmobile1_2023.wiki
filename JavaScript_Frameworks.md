- [Single-Page Applications (SPAs)](#single-page-applications-spas)
  - [Multi-page application model](#multi-page-application-model)
  - [Single-page application model](#single-page-application-model)
  - [Separation of content and layout](#separation-of-content-and-layout)
  - [Client-side routing](#client-side-routing)
  - [Implications for search engines](#implications-for-search-engines)
- [JavaScript frameworks](#javascript-frameworks)
  - [Common features](#common-features)
  - [The big three](#the-big-three)
  - [How to choose a framework](#how-to-choose-a-framework)
  - [Performance implications](#performance-implications)
- [Web Components](#web-components)
- [You may not need a framework](#you-may-not-need-a-framework)
- [Your task](#your-task)
- [Sources / reading material](#sources--reading-material)
# Single-Page Applications (SPAs)
Single-page applications (SPAs) load a single HTML file and dynamically load new content from the server. They avoid complete page loads after the initial load and can offer a smoother user experience (at the cost of a longer initial load). Typically they include some client-side logic to manage multiple views instead of loading new HTML pages. They also make it easier (compared to multi-page applications) to preserve state across multiple views.

## Multi-page application model
![Multi-page application](resources/mpa.png)



## Single-page application model
![Single-page application](resources/spa.png)


## Separation of content and layout
SPAs will often separate content and layout in the client. When content and layout are combined the result typically looks like the below example.

  ```html
    <div class="commute">
        <h2>
        Maria Husmann's commute
        </h2>
        <p>
        <span>This is Maria</span>
        </p>
        <img src="/photos/maria/portrait.png" />

        <p>Maria commutes from Zug</p>

        <img src="/photos/places/zug.png" />
        <p>to Emmenbrücke</p>
        <img src="/photos/places/emmenbruecke.png" />
    </div>
  ```

 When content and layout are separated, the layout will contain a basic structure of the website and possibly placeholder elements. The content itself is often represented in JSON and then inserted by the client through JavaScript interaction with the DOM. 

  ```html
    <div class="commute">
        <h2>
        <span class="person"></span>'s commute
        </h2>
        <p class="intro">
        This is <span class="person"></span>
        </p>
        <img class="portrait" />

        <p class="commute-start"></p>

        <img  class="start" />
        <p class="commute-destination"></p>
        <img  class="destination" />
    </div>
  ```

  ```json
    {
        "first_name": "Maria",
        "last_name": "Husmann",
        "start": "Zug",
        "destination": "Emmenbrücke",
    }
  ```




## Client-side routing
In the classic multi-page application model, any time the user navigates around the website (by clicking a link or submitting a form), the URL of the page changes and a new HTML file is requested from the server. In client-side routing, these URL changes are captured by the client (=browser) and the client logic determines what to display. The client may still request content from the server, but typically this would be JSON data rather than new HTML page (see multi-page application and SPA figures above)


## Implications for search engines
Search engines crawl websites and index them. When content is loaded dynamically with JavaScript, it is harder from crawlers to find the content. Google has published some [best practices](https://developers.google.com/search/docs/advanced/javascript/javascript-seo-basics?hl=en) for search engine optimization (SEO) with JavaScript

# JavaScript frameworks
JavaScript framework play a big part in modern software development. They can help structure code, encourage re-use of code and provide all sorts of tooling for developers. Today, job descriptions for front-end or full-stack development positions will almost always ask for experience with a client-side JavaScript framework. Which one you have experience with is often of less importance (at least for junior positions), so don't worry too much about choosing the right one.

## Common features

- **Declarative rendering**: The separation of content and layout is supported through declarative rendering. The frameworks each have slightly different template syntax.
  
  ```html
    <div class="commute">
        <h2>
        {{ person.fields.firstname }} {{ person.fields.lastname }}'s commute
        </h2>
        <p>
        This is <span class="person">{{ person.fields.firstname }}</span>
        </p>
        <img :src="person.fields.photo.fields.file.url" />

        <p>{{ person.fields.firstname }} commutes from {{ start.fields.name }}</p>

        <img :src="start.fields.photo.fields.file.url" />
        <p>to {{ destination.fields.name }}</p>
        <img :src="destination.fields.photo.fields.file.url" />
    </div>
  ```
- **Component model**: Instead of having one giant file that contains the whole application, JavaScript frameworks offer mechanisms to split the code base into components. The components can then be used in multiple location through the application. Components can exist at the level of views (= page) or UI elements (for example a card element).

  Below is an illustration from the Vue documentation.

  ![Vue's component model](https://vuejs.org/assets/components.7fbb3771.png)

- **Virtual DOM**: Some frameworks (Vue and React, not Angular) have a virtual DOM that is kept in memory. It links the declarative representation of the UI and updates the real DOM when necessary. To do so efficiently, algorithms have been developed to detect changes between two versions of virtual DOM ([for example React's reconciliation](https://reactjs.org/docs/reconciliation.html)).
- **Routing**: Support for client-side routing is integrated into the framework or offered as an add-on.
  

## The big three
- [**Angular / AngularJS**](https://angular.io/): Initial release as AngularJS in 2010, complete re-write in 2016 and released under the name Angular. Developed by Google.
- [**React**](https://reactjs.org/): Released in 2013 by Facebook.
- [**Vue**](https://vuejs.org/): Released in 2014, developed by Evan You and maintained by an open-source community.


## How to choose a framework
Things to consider include

- Community support
- Maturity & long term support
- Quality of the documentation
- Size & performance
- Developer habitability
- Features
- Existing code, company guidelines
- License model
- Learning curve
- Financing, organization
- Ecosystem, tooling
- ...

If you're interested in looking at a small demo project implemented with different frameworks, have a look at [TodoMVC](https://todomvc.com/). Note that the project is older and may not use the newest version of each framework. Or have a look at how Wikimedia debated the choice in this [RFC](https://phabricator.wikimedia.org/T241180).

## Performance implications
JavaScript framework bring an overhead compared to plain HTML & JavaScript websites (sometimes called VanillaJS). The framework JavaScript code needs to be downloaded and executed in addition of your application code. 


# Web Components
The JavaScript frameworks mentioned above solve address some of the challenges that arose when developers started to build more complex applications with JavaScript. A major feature of these frameworks is support for re-usable components. For example, a special card element can be written once and re-used in multiple places. However, re-use is only supported well within the same framework and it is not advisable to mix and match components from React, Vue, and Angular in single website. 

To bring a component model natively to the web platform, a set of new standards has been created. The standards support encapsulation, templating and the custom elements natively in the web platform through [shadow DOM, HTML templates and custom elements](https://developer.mozilla.org/en-US/docs/Web/Web_Components).

Frameworks exist for web components that provide syntactic sugar and additional features on top of the web standards, for example [Stencil](https://stenciljs.com/) or [lit](https://lit.dev/). Vue also integrates the web component standards and can integrate native web components as well as export Vue components as web components ([see docs](https://vuejs.org/guide/extras/web-components.html#web-components-vs-vue-components)).

# You may not need a framework
Remember that you can write websites without a JavaScript framework and not every websites needs to be a Single Page Application. If your content is relatively static and simple, you may have better performance with an old-school website consisting of one or more linked HTML files.

# Your task
- Work through the Vue tutorial (or the framework of your choice). You can choose from:
  - [Vue Master Video](https://www.vuemastery.com/courses/intro-to-vue-3/intro-to-vue3)
  - [Text based, offical](https://vuejs.org/tutorial/#step-1)
  - [Text based, MDN](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks#vue_tutorials)

- Create a simple application that displays the commutes of your team. You can find a sample solution [here](https://github.com/digitalideation/studio_webmobile1_2023/tree/main/mapbox-solution).

# Sources / reading material
1. [Single-Page Applications vs. Multi-Page Applications](https://web.dev/learn/pwa/architecture/)
2. [App shell model](https://developer.chrome.com/blog/app-shell/)
3. [MDN Introduction to JavaScript Frameworks](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/Introduction)
4. [Wikimedia RFC: Adopt a modern JavaScript framework for use with MediaWiki](https://phabricator.wikimedia.org/T241180)
5. [TodoMVC](https://todomvc.com/)
6. [Angular](https://angular.io/)
7. [React](https://reactjs.org/)
8. [React Virtual DOM](https://reactjs.org/docs/faq-internals.html)
9. [React License issue](https://medium.com/@raulk/if-youre-a-startup-you-should-not-use-react-reflecting-on-the-bsd-patents-license-b049d4a67dd2)
10. [Vue](https://vuejs.org/)
11. [Performance: Making Sense of the JS Framework Benchmark ](https://dev.to/ryansolid/making-sense-of-the-js-framework-benchmark-25hl)
12. [Towards a Unified Theory of Web Performance](https://infrequently.org/2022/03/a-unified-theory-of-web-performance/)
13. [MDN Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)
14. [CSS tricks: an introduction to Web Components](https://css-tricks.com/an-introduction-to-web-components/)
15. [Lit web component framework](https://lit.dev/)
16. [Stencil web component framework](https://lit.dev/)
17. [Vue and web components](https://vuejs.org/guide/extras/web-components.html#web-components-vs-vue-components)
18. [Client-side routing in Vanilla JS](https://www.willtaylor.blog/client-side-routing-in-vanilla-js/)
19. [Martin Splitt on Search Engine Optimization](https://www.youtube.com/watch?v=QrSxInZzEmI)
20. [JavaScript SEO bascis](https://developers.google.com/search/docs/advanced/javascript/javascript-seo-basics?hl=en)
21. [Advanced Vue: State management with reactivity](https://vuejs.org/guide/scaling-up/state-management.html#simple-state-management-with-reactivity-api)
22. [Advanced Vue: Pinia store](https://pinia.vuejs.org/)
23. [On the merits & limitations of React & single-page apps](https://www.youtube.com/watch?v=ChfjZV-aA_Y)
