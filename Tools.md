You will have to take quite a lot of decisions regarding build
tools, version control, deployment, etc. Here are a few things to consider early in
the project, the list is not ordered by time.

## Build Tool
Since the group has decided to develop the application in JavaScript with Express and React, the build tool which will be used is **npm**.

## Version Control
The team will use **git** and **GitHub** for version control. The **GitHub**-wiki will also be used to document decisions regarding the project.

## IDE/Code Editor
All group members will use **Visual Studio Code** as code editor. All group members have previously used this editor and feel comfortable developing in it. By having all members use the same code editor it will also be easier to deal with any code editor specific issues that arise as members of the group can help each other.

## Continuous Integration 
The are a lot of different solutions for handling software workflow, however since the group already use GitHub, the group has decided on using **GitHub Actions** for continuous integration. The workflow steps which the group have decided on are Lint, Test and build. These steps will be automatically performed on pull requests to the main branch.

## Continuous Deployment
The alternatives are endless and since the group previously have had good experiences with **Heroku** the team has decided to use **Heroku** as the deployment platform. **Heroku** also provides other services which are of interest to the group, like their PostgreSQL service. The deployment will trigger automatically on new code in the main branch.
