
## Git Process

### Golden rules

1. Remember to pull first


### Committing a branch:

1. Always start working on a branch.

2. Create an issue.

3. Create the branch on Github and pull to local. 

4. After a branch is committed, the other pair rebases to master.

### Test branches
- Develop tests in a testing branch, merge back into its dev branch after they are written and passing
- e.g. in GitHub, switch to branch `user_issues_1` and create new branch there called `user_issues_1_test`. Then `user_issues_1_test` is a branch off  `user_issues_1`

## Making Pull Requests

When making a pull request, wait 3-4 minutes for Travis CI to complete checking tests. 

## Challenges encountered

1. Authentication on Brenda's account - used Keychain Access in MacOS to resolve. 
