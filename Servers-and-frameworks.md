There is a lot to be decided regarding
which frameworks, programming languages and servers to use.

# Architecture
## Alternatives
### Microservices
#### Pros
* Autonomous across all development teams.
* Increased modularity.
#### Cons
* Group has no previous knowledge on the topic.
* Global testing can be difficult.
* Communication between services can be complex.
### Monolithic
#### Pros
* The group has previous knowledge in developing application in this architecture.
* Simple to test, develop and deploy.
#### Cons
* Single point of failure.
* Redeploy entire application on updates.
### Microservices
#### Pros
* Autonomous across all development teams.
* Increased modularity.
#### Cons
* Group has no previous knowledge on the topic.
* Global testing can be difficult.
* Communication between services can be complex.
## Decision
Since this project is carried out in a smaller team developing microservices seems too complex and some of the benefits are lost. A monolithic architecture will be a lot simpler and a lot faster to develop. The team also has previous experience working with monolithic applications, therefore the team has chosen to develop this application using a monolithic architecture.

# Rendering
## Alternatives
### SSR
#### Pros
* Can be good if the application only has static pages.
* Initial page loads faster.
#### Cons
* Difficult to render dynamic data.
* Heavier load on the server.
### CSR
#### Pros
* Easier to make a user friendly application compared to SSR.
* Group has previous knowledge in this architecture.
* Faster rendering after initial load.
#### Cons
* Slower initial load.
## Decision
Using CSR it's easier to make the UI user friendly, which is important for the application. Other than that, the group feels that when weighing the pros and cons against this assignment, the pros of CSR outweigh the cons.

# Frameworks
## Server
### Vanilla node
### Express
### Django
### Meteor
Since the group has previous experience with express and there seems to be no outstanding advantage to any other framework in order to complete the application, the group has chosen to use express. 
## Client
### Vanilla JavaScript
### Angular
### Vue
### React
The group has previously worked in React and React has more than the capabilities needed to complete the application.

## State manager
### Redux
### React hooks
The group decided to use Redux because its an realtivly easy state manager which works well in combination with React. No one in the gruop has used React hooks before and it seemed more complicated.
