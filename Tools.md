You will have to take quite a lot of decisions regarding build
tools, version control, deployment, etc. Here are a few things to consider early in
the project, the list is not ordered by time.

# Build tool
Since the group has decided to work with express and javascript, the building tool that are used are npm.

# Version control
The team will work in Github both for documenting decisions and the code handling.

# Deployment
## Alternatives
* Firebase
* Amazon ECS
* GKE
* Heroku

The alternatives are endless and since the group has previous good experience with Heroku and since the group has decided to use Heroku postgres the team decided to use Heroku as the deployment platform.

# IDE
All group members will use visual studio code as the IDE, witch is advantage in case that it is a IDE all group members have work with before and if there would become any problems regarding the IDE the group members will be able to help each other out.

# CI/CD
The are a lot of different companies that provide workflow handling however since the group already use Github for most of the project and cause it seems to be a straightforward solution the group has decided to use github actions for handling of continuous integration and Heroku for continuous deployment. Before a pull request are allowed to be mearched the pull request must pass all tests and the groupmember responseble for merging must test the branch on the different browsers which are listed in the functional requirments.

# Test
The group has decided to use Jest as testing tool. Jest works for both Express and React.
