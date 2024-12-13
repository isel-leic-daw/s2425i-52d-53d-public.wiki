**Lessons:**
* _09-09-2024_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _09-09-2024_ - [Lesson 02 - Spring Framework Intro](#lesson-02)
* _13-09-2024_ - [Lesson 03 - Spring Controller life-cycle, Dependencies and Beans](#lesson-03)
* _16-09-2024_ - [Lesson 04 - DI and IoC (Dependency Injection and Inversion of Control)](#lesson-04)
* _16-09-2024_ - [Lesson 05 - IoC/DI Container](#lesson-05)
* _20-09-2024_ - [Lesson 06 - Bean functions; Servlet API;](#lesson-06)
* _23-09-2024_ - [Lesson 07 - Spring Arguments Binding and MessageConverter](#lesson-07)
* _23-09-2024_ - [Lesson 08 - Lab 1 - Filter, Interceptor and Arguments Resolver](#lesson-08)
* _27-09-2024_ - [Lesson 09 - Organizing and testing backend software](#lesson-09)
* _30-09-2024_ - Lesson 10 - Lab 2 - Project - part 1
* _30-09-2024_ - Lesson 11 - Lab 3 - Project - part 1
* _04-10-2024_ - [Lesson 12 - HTTP API; RFC 7807 Problem Details; `Either`; `TransactionManager`](#lesson-12)
* _07-10-2024_ - [Lesson 13 - Lesson 13 - JDBI; `repository-jdbi`; Docker; Parameterized Tests;](#lesson-13)
* _07-10-2024_ - Lesson 14 - Lab 4 - Project - part 1
* _11-10-2024_ - [Lesson 15 - Environment Configuration, Setup and Teardown; CI;](#lesson-15)
* _14-10-2024_ - [Lesson 16 - SignUp; Login; Authentication Tokens;](#lesson-16)
* _14-10-2024_ - Lesson 17 - Lab 5 - Project - part 1
* _18-10-2024_ - [Lesson 18 - Server-sent events (SSE)](#lesson-18)
* _21-10-2024_ - Lesson 19 - Project **Phase 1** - presentations
* _21-10-2024_ - Lesson 20 - Project **Phase 1** - presentations
* _25-10-2024_ - [Lesson 21 - TypeScript Introduction](#lesson-21)
* _28-10-2024_ - [Lesson 22 - Browser as JS host](#lesson-22)
* _28-10-2024_ - [Lesson 23 - Modules: CommonJs vs ESM; Bundler e.g. WebPack](#lesson-23)
* _04-11-2024_ - [Lesson 24 - React Intro; React and ReactDom API; JSX;](#lesson-24)
* _04-11-2024_ - [Lesson 25 - Reconciliation; React Components;](#lesson-25)
* _08-11-2024_ - [Lesson 26 - State and React Hooks](#lesson-26)
* _11-11-2024_ - [Lesson 27 - Effects](#lesson-27)
* _11-11-2024_ - [Lesson 28 - `useEffect` Hook](#lesson-28)
* _15-11-2024_ - [Lesson 29 - `useReducer` Hook](#lesson-29)
* _18-11-2024_ - [Lesson 30 - Client-side routing](#lesson-30)
* _18-11-2024_ - Lesson 31 - Lab 6 - Project - part 2
* _22-11-2024_ - [Lesson 32 - Deep Linking; CORS; Authentication; React Context Intro;](#lesson-32)
* _25-11-2024_ - [Lesson 33 - React Context; Authentication; Form handling and state machine;](#lesson-33)
* _18-11-2024_ - Lesson 34 - Lab 7 - Project - part 2
* _29-11-2024_ - [Lesson 35 - Automatic Browser Testing; Lab 8 - Project - part 2](#lesson-35)
* _02-12-2024_ - Lesson 36 - Lab 9 (zoom) - Project - part 2
* _02-12-2024_ - Lesson 37 - Lab 10 (zoom) - Project - part 2
* _09-12-2024_ - Lesson 38 - Project **Phase 2** - presentations
* _09-12-2024_ - Lesson 39 - Project **Phase 2** - presentations
* _13-12-2024_ - [Lesson 40 - Deployment and Load Balancing](#lesson-40)

## <a name="lesson-01">Lesson 01 - DAW intro and distinguish from IPW and LS</a>

* SSR `!=` CSR
* IPW uses SSR (Server Side Rendering)
* LS uses CSR (Client Side Rendering)
* CSR `=>` JavaScript + `fetch` API
* FrontEnd with partial updates:
  * Example appending HTML fragment to an HTML page
* BackEnd with Spring Framework (1st half of semester):
  * Equivalent do Express in IPW but with different **approach** and tech (JVM)
  * Spring may be used with an HTTP Server such as jetty, Tomcat, or other
* FrontEnd (2nd half of semester):
  * React library and TypeScript programming language
  * WebPack module bundler

## <a name="lesson-02">Lesson 02 - Spring Framework Intro</a>

* Introduction to Spring Framework
* [Spring Initializr](https://start.spring.io/)
* Dependency for Spring Web (**NOT** Spring Reactive Web).
* Review Gradle Wrapper
* Review build.gradle.kts
* Analyze dependencies
* [Development Environment and Practices](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/00-02-development-environment-and-practices.adoc)
***
* Build the Spring project and run the `jar`
* Comparing Spring **Controllers** `!=` Express **Routes**
* Annotation `@RestController` and annotation `@GetMapping`
* Testing with the browser and in terminal with `curl`
* Analyzing the `Content-Type` response header and `Accept` request header
* [Content negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation)
***
* **Homework**:
  * Request `curl -i http://localhost:8080/hello` and the `Content-Type` is `text/plain;charset=UTF-8`
  * Request from a browser responds with `Content-Type` now `text/html; charset=UTF-8`.
  * QUESTION: Can you change the curl request command to has the response also
    with the `text/html` media type?

## <a name="lesson-03">Lesson 03 - Spring Controller life-cycle, Dependencies and Beans</a>

* _Controller life-cycle_
* Using logging statements and multiple HTTP requests observe how many
  `ControllerExample` instances are created?
  * **One instance** by default. This behavior can be changed.
* Observe the identifiers of the threads where the handler methods are called.
  * **One instance** whose handlers (methods) are invoked by multiple threads
* QUESTION: given the observations, what should be the restrictions to the instance state?
***
* `ControllerExample` `---->` `ServiceGreetings` (interface)
* `ControllerExample` has a **dependency** of `ServiceGreetings` (interface):
  * We need an instance of a class compatible with `ServiceGreetings` to 
  instantiate `ControllerExample`
* Spring has to resolve the **dependency**.
* How Spring instantiates `ControllerExample`?
  * ERROR: `Parameter 0 of constructor in ControllerExample required a bean of type 'ServiceGreetings' that could not be found.`
* Class implementing `ServiceGreetings` must have the `@Component` annotation.
* Classpath scanning and managed components - `@Component`
* **Bean** - "_an object that is instantiated, assembled, and managed by a **Spring container**_".
* Spring Container is called **Context**
***
* **Homework**:
* [Dependency Injection pattern, Martin Fowler](https://www.martinfowler.com/articles/injection.html)

## <a name="lesson-04">Lesson 04 - DI and IoC (Dependency Injection and Inversion of Control)</a>

* Review Spring Basics: _Controller_, _Handlers_, _Component_ and _Bean_.
***
* [Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html)
* Example of `MovieLister` `-->` `MovieFinder` `-->` `DataSourceClient`
* Only the _leafs_ of a _dependency graph_ have no dependencies.
* [Mock](https://en.wikipedia.org/wiki/Mock_object) - "_an object that imitates a production object_"
* Implementing `MovieFinderMock`
* _Property Injection_ versus _Constructor Injection_

## <a name="lesson-05">Lesson 05 - IoC/DI Container</a>

* Implementation of a simple DI and IoC function `loadInstanceOf(klass: KClass<T>) : T`
***
* **Context** - In the Spring Framework, the _IoC container_ is often referred to as **context**.
* `AnnotationConfigApplicationContext` - `scan()`, `refresh()`, `getBean()`
* `Scope`: `singleton` (by default) _versus_ `prototype`
* Lists injection

## <a name="lesson-06">Lesson 06 - Bean functions; Servlet API;</a>

* Example of `MovieLister` `-->` `MovieFinder` `-->` `DataSourceClientViaHttpClient` `-->` `HttpClient`
* `@Bean` - marks a bean function
***
* HTTP servlet API: `HttpServlet` and `HttpFilter`
  * `HttpServlet`: `doGet(HttpServletRequest, HttpServletResponse)`
  * `HttpFilter`: `doFilter(HttpServletRequest, HttpServletResponse, FilterChain)`
* [Servlet Container](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0#what-is-a-servlet-container):
  * implements and manages instances of `HttpServletRequest`, `HttpServletResponse`, `FilterChain`.
  * "_contains and manages **servlets** through their lifecycle._"
  *  e.g. Jetty, Tomcat, etc
* Servlet and Filter Pipeline
* E.g. running `ExampleServlet` and `ExampleFilter`on Tomcat or Jetty

## <a name="lesson-07">Lesson 07 - Spring Arguments Binding and MessageConverter</a>

* HTTP Servlet API `◄---` Spring MVC `--->` Servlet Container
* `@PathVariable` - Binding path variables to arguments.
* `@RequestParam` - Binding query string values to arguments (Nullable for optional).
* `@RequestBody` - Binding HTTP request body in JSON to an argument.
* [Bean Validation](https://beanvalidation.org) - "_Express validation rules in a standardized way using annotation-based constraints_"
* Dependency => `spring-boot-starter-validation` => `@Valid` 
* Built-in return value handling in Spring: String and JSON
***
* `WebMvcConfigurer` - configure Argument Resolvers and Message Converters
  * `HandlerMethodArgumentResolver`
  * `AbstractGenericHttpMessageConverter` => Processing the HTTP body (request and/or response).
* _Filters_ -> `DispatcherServlet` -> _Interceptors_ -> Arg resolution | Return value handling -> _Handlers_
* `HandlerMethod` - represents a Spring handler in a Controller instance.

## <a name="lesson-08">Lesson 08 - Lab 1 - Filter, Interceptor and Arguments Resolver</a>

* [Lab1](../../blob/main/lesson08-lab1/Lab01-Parsers-Convs-Filters-Intercep.adoc)

## <a name="lesson-09">Lesson 09 - Organizing and testing backend software</a>

* Review - Spring Web MVC provides: 
  * DI + Controllers/Handlers management + HTTP Server integration
  * Mapping between HTTP protocol <-> Controller handlers 
* Why a **Service**?
* **Service** `-->` **Domain** `<--` **Repository**
* Different implementations of Repository: JDBI, JPA, other.
* **Domain model**:
  * **immutable**;
  * **no side-effects**;
  * has no **dependencies** on Service or Repository.
* Use case for Agendify web app (~ e.g. Doodle)
* Testing the Service with Repositories mocks.
* [MockK](https://mockk.io/) - mocking library for Kotlin.
<img height="300" src="agendify-domain.svg">

****

* Resource: [Backend Code organization by Pedro Felix](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/01-02-backend-code-organization.adoc)

## <a name="lesson-12">Lesson 12 - HTTP API; RFC 7807 Problem Details; `Either`; `TransactionManager`</a>

* Maintain the **domain model** with associations that have single multiplicity.
* Managing Many-to-One relationships at the **Repository** Level.
* Manage Database **connections** and **transactions**;
* `TransactionManager` `---new-->` `Transaction` `--uses/new-->*` `Repository`
```kotlin
/**
 * block > operations using the repositories provided by a Transaction, 
 * e.g. createParticipant:
 * 1. repoParticipants.findByEmail(email) // return Failure if already exist
 * 2. repoParticipants.createParticipant(name, email, kind)
 */
interface TransactionManager { fun <R> run(block: Transaction.() -> R) : R }
```
* `TransactionManager` life-cycle managed by DI/IoC container
* `Transaction` life-cycle **out of the scope** of the DI/IoC container (managed by a `TransactionManager`).
* `Either<L,R>` - Strongly typed representation of failure.
* **Controller** should handle all types of `Failure` (i.e. `Either.Left`) returned by a **Service**.
* [RFC 7807 - Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc7807)
* Auxiliary sealed class `Problem` to manage `application/problem+json` responses.
* `WebTestClient`
***
* Lecture Notes by Pedro Felix:
  * [The architecture of the World Wide Web](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/02-01-web-architecture.adoc)
  * [HTTP - Hypertext Transfer Protocol](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/02-02-the-http-protocol.adoc)
  * [HTTP Protocol (slides)](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/02-03-the-http-protocol-slides.pdf)


## <a name="lesson-13">Lesson 13 - Lesson 13 - JDBI; `repository-jdbi`; Docker; Parameterized Tests;</a>

* JDBI (Java Database Interface) - high-level library that simplifies JDBC interactions.
* JDBI `Handle` - connection wrapper that manages database interaction and lifecycle.
* `repository-jdbi` - `TransactionManager` on `run(block)`:
  1. manages an `Handle` per `Transaction`;
  2. a `Transaction` instantiates repositories with given `Handle`.
* `repository-jdbi` folders:
  * `/src/sql` contains `create-schema.sql`
  * `/tests` contains docker file `Dockerfile-db-test` to build a Docker image to run Postgres.
  * `/tests/scripts/wait-for-postgres.sh` - checks when PostgreSQL is running and ready to accept connections.
* `Dockerfile` `<---` `Image` `<---*` `Container`:
  * **Dockerfile**: contains instructions for _building_ a Docker image.
  * **Image**: read-only _template_ used to create containers.
  * **Container**: _isolated_ execution environment that packages an application and its dependencies.
* "_The same way that **processes** are created from **executable** files, **containers** are created from container **images**._"
* Running **Service** tests with different repository implementations, such as in-memory and JDBI.
* Junit Jupiter API for `@ParameterizedTest` and `@MethodSource`

## <a name="lesson-15">Lesson 15 - Environment Configuration, Setup and Teardown; CI;</a>

* Make the **Gradle test** task dependent on **Docker Compose** to manage the PostgreSQL **container lifecycle**.
* **Docker Compose** tool for running multi-container Docker applications:
  * **Service**: Represents a single container, e.g. `db-tests`
  * `docker-compose.yml` - configuration file.
  * `docker compose up` - start the application by creating and starting all services.
  * `docker-compose down` - stops and removes containers.
* [Syntax style rules and enforcement](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/00-02-development-environment-and-practices.adoc#syntax-style-rules-and-enforcement), e.g. using [ktlint](https://pinterest.github.io/ktlint)
* [Continuous integration and continuous check](https://github.com/isel-leic-daw/s2425i-51d-51n-public/blob/main/docs/lecture-notes/00-02-development-environment-and-practices.adoc#continuous-integration-and-continuous-check), e.g. using [GitHub actions](https://docs.github.com/en/actions)
* [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
* Project `agendify` class `Environment` gets `DB_URL` from env variable.
* Running `http-api` tests with different implementations of repository: in-memory and JDBI.
* Context configuration with Profiles:
  * `spring.main.allow-bean-definition-overriding=true`
  * `@Profile`- associate a Bean or configuration to a Profile
  * `@ActiveProfiles` - select the profile to be activated with the context.
* Module `host`

## <a name="lesson-16">Lesson 16 - SignUp; Login; Authentication Tokens;</a>

* Authentication flow:
  1. &#128100; `-- username/password -------------->` login `-->` token
  2. &#128100; `-- Authorization: Bearer <token> -->` _validate_; _find user_; ...
  3. &#128100; `-- Authorization: ...` ...
* Bearer authentication scheme
* `TokenEncoder`:
  * takes a token and produces a _validation information_ that can be stored in the database.
  * the token should be hard to compute from this information, but easy to validate.
* Configurations: TTL and maximum number of tokens per user.
* HTTP pipeline:
  1. **`AuthenticationInterceptor`**:
     1. Checks if the handler requires authentication.
     2. If so, verifies the token and retrieves the associated user.
     3. Add an `AuthenticatedUser` object to the request attributes.
  2. **`AuthenticatedUserArgumentResolver`**
     1. Applied to handlers with an `AuthenticatedUser` argument.
     2. Retrieves the `AuthenticatedUser` object from the request attributes.

## <a name="lesson-18">Lesson 18 - Server-sent events</a>

* Using client established connections to send server initiated events.
* Sending events in the context of an **unfinished** response.
* The [**Server-sent Events** specification](https://html.spec.whatwg.org/multipage/server-sent-events.html), namely its media-type: `text/event-stream`
* `Last-Event-ID` HTTP request header and the `EventSource` object reestablishing the connection.
* Keep Alice ~ comment line (one starting with a `:` character)
* Spring MVC support for the SSE specification: `SseEmitter` class.
<img height="130" src="SseEmitter-classes.svg">

* Implementing route on Agendify Web App to listen SSE for updated `TimeSlot` instances.
<img height="300" src="UpdatedTimeSlotEmitter.svg">

## <a name="lesson-21">Lesson 21 - TypeScript Introduction</a>

* TypeScript type system.
* Primitive types: `string`, `number`, and `boolean`.
* Type `any`
* Object types.
* Optional properties - `<prop name>?:...`
* [**Structural Type** System](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html):
  * "_type checking focuses on the **shape** that values have._"
* **Type alias** - a name for any type. Syntax: `type <name> = ...`
* `interface` => an **_open_** type, which is **always extendable**.
* Unions, discriminated unions, and type narrowing.
* Generics
* Arrays
* See: [TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
***
* Exercises:
  * Fix the TypeScript code in the following [TypeScript Playground](https://www.typescriptlang.org/play?#code/C4TwDgpgBAZglgDwLLQLxQN4BMIGcDGATnGMHAPYB2AXFAERgA2AhvhABbmM6Gzm-MooSEPbNgUXJwCu3KACNo+MZQDmELHQC+AKB0B6fVDDEAtnDIA3aMLw78VXBOYBlYMTW14yNPXYRGRnI6e0dnADlpU0VCL0QUKHQARgAmAGYAFgBWUMonKGYAIXIuCGYaWHjfd2kIPUMCwkJmEFxc-Nd3ODUAQSaWuJ9EqABtOgAJAKC6ABp6AHV+bjoAXXqjcnkAKwh8CVs22yg3aRxKCXQMHSgbqEpmUwhBlBnr28p5WMqfV91250YcDYz18V1udweT3oPUBbFmbxuHy+qUyOT+DVwUSE4DsMGklD2FEoUCw5Bc5EewHY3VUAApumBpMAQQBKTB6cFwGBQWm2cjchlMxKodB0JweVR0Nlg8G3Bx5UoAOiCdMFwEVwHIAFUwJBCABhZi4CC0lkshFQLRQALG9myuWOJUq+mURkSAC0UDS5vBuj+8o6-RAAHkYG4JcHCJFohBCLgQcMxjCgRBZlAUdk1gYjFg4AQzN1xBpJFiDjojgAlPCyC5QHQAH0wAGtulgQXNY4R+LQAKJNfi6RsYFuUNvfF6SYDiaTxu5RGJ-PEEshUEnkHqUchU2MAFWpalphGrjGZUCrmJP0otuAA7hZlIfj+qR1gr-abvgjdA6JQIMAb-wTbup2-B0LQMrvg6CqMBAyrkHSR4XuqIGED6kG3J8ZRNgA3Bavp4XKX5+MAwBgO6iFgI4qbgQR9oBk68GPkhiovmh6EKEezA4bRloWn6OhAA)
  * [Exercise on the TypeScript type system](exercise-ts-ts)

## <a name="lesson-22">Lesson 22 - Browser as JS host</a>

* HTML tag `script` to embed or refer to JavaScript code.
* Without modules support:
  - No isolation between different JS files
  - Declarations visible in global scope
* Demo: conflict between top-level declarations in different JS files
* `<script type="module" ...` - causes the code to be treated as an **ES module**:
  - The processing of the script contents is **_deferred_**
  - That module may import other ES modules => HTTP request to that resource.
***
* [Exercises about document loading](exercise-browser-js)

## <a name="lesson-23">Lesson 23 - Modules: CommonJs vs ESM; Bundler e.g. WebPack</a>

* **Common JS** modules via JS API: object `exports` and function `require`
* **EcmaScript modules** _keywords_: `export` and `import`
* Demo: `main.js` `-->` `lib1.js` `-->` `lib2.js`
* Comparing dependency resolution on Node _vs_ Browser--HTTP server
* NO native Browser support for Common JS modules
***
* The motivation for an application build step:
  - transforming the **source files** into the resources provided to the browser.
* **Bundling** may include:
  - **reduction of the HTTP requests** needed to load the script resources.
  - Minification - reduction of the script size.
  - "_transpiling_" (Source-to-source compiler):
    - translate different language on the source files, namely TypeScript.
    - translate unsupported Browser features, e.g. Common JS.
* `webpack` and `webpack-cli`:
  * `src` and `dist`
  * bundling, minifying and "_transpiling_"

## <a name="lesson-24">Lesson 24 - React Intro; React and ReactDom API; JSX;</a>

* **GUI** development approaches: From **_Imperative_** to **_Declarative_**:
  * Imperative e.g. AWT, Windows Forms, GWT, others
  * Declarative e.g. React, Jetpack Compose, Flutter, others
* **React approach**:
  * **GUI** = **Tree**
  * State is **Immutable**
  * life-cycle: S1 `->` S2 `->` ...  `->` SN
  * _f(model) => Tree_
* Frontend Dev Environment:
  * **Dev dependencies**: _Webpack_, _Typecript_, _React_ and _React DOM_
  * **Config**: Typecript and Webpack config: `ts-loader`
  * **HTTP server**: `serve`, **`webpack-dev-server`**, or other
* React and ReactDom API
* **Virtual Tree != DOM Tree**
* **JSX**:
  * Syntax extension for JavaScript that lets you write HTML-like markup within JavaScript
  * Like a _web template_ syntax WITHOUT the need of special control flow dialects like `#each`, `:each`, and others

## <a name="lesson-25">Lesson 25 - Reconciliation; React Components;</a>

* **Reconciliation**: _Virtual Tree_ `=>` _DOM Tree_
  * "_React can decide exactly which components in the tree need re-rendering and skip over the ones that don’t._"
* **Defining components** and creating elements using components.
* **React Components** as _pure_ functions: 
  * **Idempotent** – the same result for the same inputs
  * No side effects
  * **Does not mutate** non-local values:
* **React Components**: 
  * **Never call** component functions directly 
  * **Don’t call** them as regular functions.
  * Components should **only be used in JSX**.
  * **React should call it**.
* Passing properties JSX to React Component

## <a name="lesson-26">Lesson 26 - State and React Hooks</a>

* "_Components need to "remember" things_"
* **State** `=>` "_A Component's Memory_"
* How to manage **State** in **Functional Components**?
  - Global State?? **AVOID** **mutable** global state  
  - Instance Fields?? **NO** Gui components through classes definition
  - Closures?? **NO** adequate isolation
* **DON'T DO THIS**:
```js
let count = 0
function Counter({}) {
  return (
    <div>
      <button onClick={() => {count++; root.render((<Counter/>))}}>
        +
      </button>
  ...
```
* **Hooks**: special functions ONLY available while React is rendering
* _let you “hook into” different **React features**_.
* You “use” React features at the top of your component, similar to how you “import” modules at the top of your file.
* E.g. `useState`, you are telling React that you want this component to **remember something**.
* **WITHOUT a conditional order** between several uses of `useSate()`!!!!
* Hooks rely on a **stable call order** on every **render** of the same component.
* `useState` gives you an array containing 2 values:
  - The state variable with the value you stored.
  - The state setter function .
    * `=>` trigger React to render the component again.
* State is **ISOLATED** and **PRIVATE** 
* **If you render the same component twice, each copy will have completely isolated state!**
* State is **fully private** to the component declaring it.

## <a name="lesson-27">Lesson 27 - Effects</a>

* State management reviews;
* Example: implementation of a `TextFieldValidator` Component.
***
* REMEMBER: **React Components** as _pure_ functions: 
  * **Idempotent** – the same result for the same inputs
  * **Does not mutate** non-local values:
  * **No** side effects
* **DON'T DO THIS**: Example of a recursive loop caused by **improper use of side effects**:
```js
function FetchAndShow({uri}: {uri: string}) {
    const [respBody, setRespBody] = React.useState("")
    fetch(uri) /* DON'T DO THIS!!!! */
        .then(resp => resp.text())
        .then(body => setRespBody(body) /* Runs after rendering is complete */ )
    return (...)
}
```
* **Infinite recursion**: _render_ `->` `FetchAndShow()` `->` `fetch` `->` _render_
  completion  -> `fetch` completion `->` `setRespBody` `->` _render_ `->`
  `FetchAndShow()` `->` `fetch` `->` _render_ completion  -> `fetch` completion
  `->` `setRespBody` `->` _render_ `->` **...**

## <a name="lesson-28">Lesson 28 - `useEffect` Hook</a>

* **Effects** - Run after render.
* `useEffect(callback, [dependency, ...])` - **schedule an effect**
* **effect dependencies**:
  * array of values;
  * if present, effect will only activate if the values in the list change.
* `useEffect(() => { ... return Cleanup Function },  [dependency, ...])`
* **Cleanup Function**
  * called if a component is Unmounted.
  * called each time before the Effect runs again.
* Some operations, such as fetch, cannot be easily canceled: 
  * In that case, we may choose to cancel subsequent UI updates.
* Example: implementation of a `StopWatch` Component.
***
* [Exercise React hooks](exercise-react)

## <a name="lesson-29">Lesson 29 - `useReducer` Hook</a>

* `WeakChecker`: React component to check for security leaks, such as length, use of numbers, special characters, avoidance of common weak passwords, etc.
  * version 1: synchronous validation.
  * version 2: asynchronous validation through an external service.
* Validate password only after user stops typing `=>` use `setTimeout`
* !!! **RACE** condition between last validation error and current input value.
* **reduce:** `function reduce(State, Action): State`
* `const [state, dispatch]: useReducer(reduce, { <Initial State> })`
* React Component `=>` `dispatch(<instance of Action>)`
***
* [Exercise React hooks](exercise-react) - Make a new implementation with `useReducer`

## <a name="lesson-30">Lesson 30 - Client-side routing</a>

* server-side routing `<versus>` client-side routing
* The concept of client-side routing.
* The browser `history` API for changing the navigation history.
* Introduction to the React Router library.
* Redirection between routes.
* `<Outlet>` - in parent route elements to render their child route elements.
***
* [The browser’s history API](https://developer.mozilla.org/en-US/docs/Web/API/History)
* [React Router](https://reactrouter.com/en/main/start/overview)

## <a name="lesson-32">Lesson 32 - Deep Linking; CORS; Authentication; React Context Intro;</a>

* **Deep Linking**
* Webpack `devServer.historyApiFallback` - using the HTML5 History API, the `index.html` page will likely have to be served in place of any 404 responses
***
* **Origin**:  combination of a _scheme_ (e.g. HTTP or HTTPS), a _hostname_, and a _port_.
* **CORS** - [cross origin resource sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
* A server returning `Access-Control-Allow-Origin: *` means that the resource can be accessed by any ORIGIN.
* Using the webpack-dev-server to proxy requests to the HTTP API, as a way to avoid cross-origin requests.
***
* Using **Cookies** for storing and transporting authentication tokens.
* Comparison between **Cookie** usage and the `Authorization` header with explicit storage.
* `Set-Cookie` attributes:
  * The `httpOnly` attribute and the protection against XSS attacks.
  * The `SameSite` attribute and the protection against CSRF attacks.
  * The `secure` attribute.
***
* The **_context_** concept in React.
* React Context API:
  - **Definition**:  
    1. Define the type of context `T`
    1. `createContext<T>(): Context<T>`: Creates a new context object for the type `T`.  
    1. `Context<T>.Provider`: A React component used to provide the context value to its **descendants**.
  - **Provider**:  
    - Supplies a value to its **descendants** via the `Context<T>.Provider` component, e.g. used in JSX.  
  - **Consumers**:  
    - Components that are **descendants** of the `Provider` and access the context value.  
    - Use the `useContext(Context<T>): T` hook to consume the provided context value.  
***
* [Exercise React hooks 2](exercise-react-simple)


## <a name="lesson-33">Lesson 33 - React Context; Authentication; Form handling and state machine</a>

* React Context API
* Example: `ThemeContextType`, `ThemeContext`, `ThemeProvider`, `ThemeSwitcher`
* Example for Authentication: `AuthContextType`, `AuthContext`, `AuthProvider`
* Example of Authentication consumers:
  * `Home` - displays logged user profile
  * `Login` - updates logged user via `setUser` of the `AuthContext`
  * `AuthRequire` - wraps Components requiring authentication and redirects to `Login`
* React Router DOM:
  * `Navigate` component
  * `Location` - contains information about the URL path, as well as possibly some arbitrary state and a key.
***
* Login form
* Distinguish between SSR redirect and CSR redirect.
* Form state machine: `editing`, `submitting`, `redirect`
* Form actions: `edit`, `submit`, `success`, `error`

<img height="150" src="form-state-machine.png">

## <a name="lesson-35">Lesson 35 - Automatic Browser Testing</a>

* Playwright - Automation framework for Browser Testing.
* Playwright supports rendering engines including Chromium, WebKit, and Firefox.
* Installation through `npm init playwright@latest`:
  1. Name of your Tests folder (default is tests)
  2. Add a GitHub Actions workflow to easily run tests on CI
  3. Install Playwright browsers (default is true)
* Scripts on `package.json`:
  * `"test": "npx playwright test"`
  * `"test-report": "npx playwright show-report"`
* Configure local dev server on `playwright.config.ts`:
```js
webServer: {
  command: 'npm run start',
  url: 'http://127.0.0.1:8000',
  reuseExistingServer: !process.env.CI,
}
```

## <a name="lesson-40">Lesson 40 - Deployment and Load Balancing</a>

* `assemble` - **builds a _fat_ or _Uber_ JAR** containing the application classes and all dependency JARs.
* `./gradlew :lesson15-host:assemble` `--->` `lesson15-host-0.1.0-SNAPSHOT.jar` (_fat_ or _Uber_ JAR):
  * `META-INF` - Contains metadata, including the `MANIFEST.MF` with metadata such as the main class and classpath.
  * `BOOT-INF/lib` - all the external dependencies (JAR files), e.g. `jackson-annotations-2.17.2.jar`, `lesson09-agendify-domain-0.1.0.jar`, etc
  * `BOOT-INF/classes` - your application's compiled classes, e.g. `AppAgendify.class`, `Environment.class`, etc
  * `org/springframework/boot/loader/` - classes responsible for loading the Spring Boot application from the Uber JAR.
* Build JVM Image with agendify Spring MVC web application:
  1. `assemble` - builds the Uber Jar
  2. `extractUberJar` - extract classes and JARs from the Uber JAR into `build/dependency` folder
  3. Uses the `openjdk:21` image as the base and copies the extracted contents from `build/dependency` to the container's `/app` directory.
***
* Load balancing
* Improving performance via horizontal scaling.
* High availability by using multiple nodes.
* Balancing policies, such as "round-robin".
* Retry policies.
