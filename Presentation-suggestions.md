## Presentation suggestions:

Some suggestions for the phase 1 project presentation:

* Have a set of **slides** to visually complement the presentation.
* Start by presenting the HTTP API, without implementation details:
    * Used media types.
    * If using hypermedia, present the used link relations. It would be nice if there is a graph illustrating the resource types and links between them.
    * If using `application/problem+json`, present the error types and the custom fields for each type.
    * Present examples of some request and response messages.
    * Present examples of the documentation.
    * Present examples that use HTTP methods other than `GET` or `POST.
* Present the relevant implementation details, starting on the MVC pipeline, the request handlers, the services, and finally the repositories and the database model.
* Demonstrate the use of the backend service by doing a user journey, such as user creation, token creation, channel creation, message posting and observation, ...
* Clearly state the GIT tag on which the demonstration is being done.
* Clearly state what was achieved and what still need to be done or improved.
* Clearly state the main design and implementation challenges.
* Clearly specify the types and number of automated tests implemented for each module, along with the code coverage percentage per module.
* **Aim for a 10 minute presentation, in order to leave some room for questions and answers. The plan is to start a new presentation every 15 minutes.**

**The presentations will be done in the classroom. However we will use a Zoom session for screen sharing (using muted audio).**

Respect the reserved time slots.
