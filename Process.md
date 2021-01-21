It’s wise to first organize the work, then that organization can be followed in the entire project. The work can, and probably should,
be very loosely and flexibly organized, with a minimum of formalities. That, however, is still very far from having no organization at all. Here follows decisions
regarding the organization.

# Decision handling
The decision handling process will adhere to the following steps and will be logged on this github wiki page
* Step 1: Identify the decision
* Step 2: Collect information regarding the decision
* Step 3: Weigh alternatives and choose the optimal one

# Requirements
It’s most likely best to be informal regarding requirements, but
maybe you want to at least write down what must be done, in order not to
forget anything.

## Non-functional
* Capacity, the webbapplication should be able to handle at least 100 applicants and recuiters at the same time
* Availability, the webbapplication should be reachable 95% of the time during the two week period and if the website crashes it shouldn´t take more than 30 min to restore it
* Reliability, at most 1 out 100 sessions fails
* Standards, the webbapplication should use REST, Linter
* Usability, the developers will follow the [5E's](https://testkeis.wordpress.com/2008/07/14/5es-of-usability/)
* Security
* Authentication
* Authorization
* Integrity and privacy
* Logging, if a user fails to login 3 times in a row, it should be logged

## Functional
* Logging, all the systems main events are logged
* Anything the company publishes on the internet must work well in the browsers: Edge, Firefox, Chrome and Safari
* Create account, applicants should be able to create an account
* Login, both applicants and recuiters should be able to login to the website
* Apply for position, applicants should be able to apply for work at the amusment park
* List applications, recuiters should be able to list and filter the applications in regards to following parameters: time period the applicant can work, application date, competence, name
* Show application, 