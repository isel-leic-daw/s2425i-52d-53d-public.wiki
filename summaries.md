**Lessons:**
* _09-09-2024_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _10-09-2024_ - [Lesson 02 - Spring Framework Intro](#lesson-02)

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
* Comparing Spring Controllers `!=` Express Routes
* Annotation `@RestController` and annotation `@GetMapping`
* Testing with the browser and in terminal with `curl`
* Analyzing the `Content-Type` response header and `Accept` request header
* [Content negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation)

