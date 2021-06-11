## Status Page

### Pipeline Diagram
<img src="images/CI_CD_diagram.png"/><br>

**What works for our CI/CD pipeline (Final Phase):**

- Jest:
We use Jest to handle our small unit tests. These tests are automatically ran with github actions.

- Puppeteer:
We use Puppeteer as it is on the same platform as Jest and it handles are larger e2e testing.

- JSDoc: 
This will automatically create a document that details what’s going on in our JavaScript files. By starting comments with /** JSDoc will create an already formatted document depending on what we put, 
@param {string} for example will edit the return type. This will make it so we don’t have to worry about creating documentation from scratch.

- Prettier: 
This will handle our stylistic rules and pretty much overwrite our original code into a consistent styling according to Prettier rules. We use --fix with ESLint to automatically run prettier.

- ESLint: 
We are using ESLint to lint our code. It will automatically fix small stylistic errors like missed indents or forgotten semicolons (we run with the --fix option). The biggest part of it though is that it will spew warnings out on other messy code like unused variables and stuff like that. 

- Github Actions: 
Currently, we are using Github Actions to automate: testing, linting, and JSDoc creation. In test.yml we run our 7 jest tests, 2 unit tests and 5 e2e tests. In lint-prettify.yml we run yarn eslint ./src --fix which will start linting our code and automatically fix small syntax errors. Finally we have generate-doc.yml which generates a jsdoc for us.

- Github Projects:
We use this Github Kanban board as our backlog to keep track tasks that our team is going to do. With each column representing a different state of a task card, we can move the cards around to let others (and ourselves) know the progress of our tasks. This keeps us mindful of the work we have ahead in a sprint.

- Github Issues:
At the end, we started using both the projects board and Github issues so that we can assign certain issues to specific people and have them resolve it themselves. This made it much easier to keep track of who is doing what. However, we still used the projects board because moving tasks to different levels of progress made it easier to see what's currently being worked on, not just who has to do what. Also, the project allowed for tasks to be automatically converted to Issues so it was no problem bringing Github Issues in.

**Deployment goes here**

### Build and Deployment Example


[![IMAGE_ALT](https://img.youtube.com/vi/wMUTQG3ug1Y/0.jpg)](https://www.youtube.com/watch?v=wMUTQG3ug1Y)
