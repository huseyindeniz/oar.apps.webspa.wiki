### Prerequsities for the Team Member Machine
1. Docker should be installed.
2. Nodejs should be installed.
3. Git Bash or any terminal that supports Docker and be able to run sh files should be present.
4. Recommended ide is vscode.

### Team Responsibilities
1. Developing WebSPA app.
2. Integrating oar.apigateways.web API to the project.

### Notes
There are two applications in this repository.
1. The WebSPA app that you are responsible for developing.
2. The MockAPI server that helps mocking the real rest api server.

The api/oar.apigateways.web directory is sent by the root project dev team. You don't need to change this directory. But, you use this directory for creating your typescript types(models). Also, this directory contains a MockAPI server. You don't need the real API server. You only know this directory.

### First Time Workflow for the Team member
1. Clone this repository to your local machine.
2. Open project folder in vscode.
3. Open git bash terminal on vscode.
2. Switch to the dev branch
2. Duplicate the .env file in the root directory, and rename it to .env.local
3. Uncomment the dev section in the .env.local

Now, you are ready to development. 

### Team Workflow for Development
1. Switch to the <b>dev</b> branch.
2. <code>git checkout -b <feature_name/bug_name></code> to create a new feature/bug branch.
3. Switch to the feature/bug branch.
4. Work on this branch until the feature/bug finished.
5. Create a PR to the <b>qa</b> branch.
6. GOTO Step 1

### How to Run the Application

1. Open a terminal. Go to the /api/apigateways.web directory under the root directory.
2. run <code>./start.sh</code> in terminal
3. Open a second terminal, run <code>npm start</code> in root directory.
4. You can start development.
4. To stop the applications, run this command: <code>./stop.sh</code> on the first terminal. And ctrl+c in the second terminal.

### Team Lead Workflow

When the dev merges with the qa:

1. Creates a pull request to the master branch if the milestone features completed.
2. Merges the pull request on the master branch.


