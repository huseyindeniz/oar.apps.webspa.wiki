1. <b>master</b>: Main branch for the releases.
    - Never changes directly. 
    - Accepts merges with the dev.
2. <b>dev</b>: Branch the most closest to master.
    - Never changes directly. 
    - Accepts merge with the qa. 
    - Sends PRs to the master.
3. <b>qa</b>: Quality assurance branch for testing.
    - Never changes directly. 
    - Accepts merge with feature or bug branches. 
    - Sends PRs to the dev.
4. <b>feature*</b> : Main development branches. 
    - Cuts from the dev.
    - Accepts merge with the dev.
    - Sends PRs to the qa.
5. <b>bug*</b>: Bug fix branches. 
    - Cuts from the dev. 
    - Accepts merge with the dev.
    - Sends PRs to the qa.
6. <b>hotfix</b>: Hot bug fix branches. 
    - Cuts from the master. 
    - Sends PRs to the master.
