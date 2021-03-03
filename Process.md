It’s wise to first organize the work, then that organization can be followed in the entire project. The work can, and probably should,
be very loosely and flexibly organized, with a minimum of formalities. That, however, is still very far from having no organization at all. Here follows decisions
regarding the organization.

## Decision handling
The decision handling process will adhere to the following steps and will be logged on this GitHub wiki page
* Step 1: Identify the decision
* Step 2: Collect information regarding the decision
* Step 3: Weigh alternatives and choose the optimal one

## Work process
The group develops the application iteratively. The group sits down 1-2 times a week and together identify what needs to be done next. Once that's decided, the work is delegated between the members in a way that seems fair in terms of workload.

Each group member does their work in separate git branches, once a member feels they are done with their task, they issue a git pull request to the main branch. This will trigger the continuous integration process which performs some automatic checks on the code before anyone merges it into the main branch (Lint, Test and Build). It is up to each group member to also check that the application still works in Edge, Chrome, Firefox and safari before merging it into main. Once the application is merged into main it will be automatically deployed.

## Requirements
It’s most likely best to be informal regarding requirements, but
we will at least write down what must be done, in order not to
forget anything.

### Non-functional
* Capacity, the application should be able to handle at least 15000 applicants during a two week period
* Availability, the application should be reachable 95% of the time during the two week period and if the website crashes it shouldn't take more than 30 min to restore it
* Reliability, at most 1 out 100 sessions fails
* Standards, the application follows various standards regarding style and architecture.
* Usability, the developers will follow the [5E's](https://testkeis.wordpress.com/2008/07/14/5es-of-usability/)
* Security, the application should be secure.
* Authentication, users will need to be authenticated to use some services.
* Authorization, there is a need for two levels of authorization for recruiters and applicants respectively.
* Integrity and privacy, sensitive data will not be stored in plain text.
* Logging, if a user fails to login 3 times in a row, it should be logged.

### Functional
* Logging, all the systems main events are logged
* Anything the company publishes on the internet must work well in the browsers: Edge, Firefox, Chrome and Safari
* Create account, applicants should be able to create an account
* Login, both applicants and recruiters should be able to login to the website
* Apply for position, applicants should be able to apply for work at the amusement park
* List applications, recruiters should be able to list and filter the applications in regards to following parameters: time period the applicant can work, application date, competence, name.
* Show application, recruiters need to be able to view individual applications and optionally change the applications status.