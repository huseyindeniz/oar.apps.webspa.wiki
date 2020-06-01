### Prerequsities for the Team Member Machine

1. Docker should be installed.
2. Nodejs should be installed.
3. Git Bash or any terminal that supports Docker and be able to run sh files should be present.
4. Recommended ide is vscode.

### First Time Workflow for the Team member
1. Clone this repository to your local machine.
2. Open project folder in vscode.
3. Open git bash terminal on vscode.
2. Switch to the dev branch
2. Duplicate the .env file in the root directory, and rename it to .env.local
3. Uncomment the dev section in the .env.local

Now, you are ready for testing.

### How to run the application.
1. Open a terminal. Go to the /api/apigateways.web directory under the root directory.
2. run <code>./start.sh</code> in terminal
3. Open a second terminal, run <code>./start.sh</code> in the root directory.
4. You can start testing.
4. To stop the applications, run this command: <code>./stop.sh</code> on each terminal.

At this point, when a new PR merged to the qa branch, you will be notified to run your tests. I don't know what kind of test tools you should run, and I'm not planning to focus on this topic for a while. You know what to do, right? When you finished your tests, inform your team lead.

### Team Lead Workflow

#### WebSPA App QA Team Lead

1. If the latest merge on the qa from feature/bug branches tests fail, reverts back the branch to the previous state. And sends a report to the Dev Team. 
2. If the latest merge on the qa from feature/bug branches tests succeed, creates a pull reqest to the dev branch.
