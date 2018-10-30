## Getting started

* Once you have cloned the repository and set up the environment, you should immediately create a branch called `development_yourfirstname_yourlastname`

## Creating features and fixing issues
* Each feature and independent fix should exist on their own branch
* Follow the steps regarding creating issues [here](https://github.com/TheDesignExchange/app/wiki/Creating-an-Issue)
* Since pushes and merges will occur regularly, follow this process to make sure you are up to date when creating a new branch:
    1. `git checkout staging`
    2. `git pull` to update your local repository
    3. `git checkout [your development branch]`
    4. `git reset --hard origin/staging` which will update your development branch with the staging
    5. Then create a branch off your development branch following this naming convention: `[fix or feature]/[feature or fix title]/#[issue number]`. For example `fix/modal_display_error/#107`. This kind of branch is called a "feature branch".
* All of your changes related to that issue should stay on this branch only. If you decide to address another issue, make sure you follow the steps outlined above to create a separate branch in order to prevent changes from another issue getting into different branches

## Workflow
Here is our general workflow for processing features and bugs:

1. Assign yourself an issue and/or receive an assignment from the issues 
2. Make sure your local repository is updated and create a feature branch associated with the issue
3. Make your changes and test them locally ([commit early and often](https://github.com/TheDesignExchange/app/wiki/Commit-Guidelines))
4. When you are done making changes, you can push your branch like this `git push origin [feature branch name]`. Example: `git push origin fix/modal_display_error/#107`.
5. You can now open a pull request to merge your branch with `staging`, but don't merge yet! Assign 1-2 developers to review you changes. Follow [these steps](https://github.com/TheDesignExchange/app/wiki/Creating-a-Pull-Request) on making a pull request. **In the description for the pr, include references to the issues using "#[issue_num]".** 
6. The changes will then go through a final review during the development meeting, after which we will merge into `staging` and deploy `staging` to the staging site.
7. The staging site will then be reviewed during the all-hands meeting
    * If minor changes are requested, make the appropriate changes following steps 3 to 5
    * If major changes are request, we will go through another week following all the steps above 
8. We'll merge `staging` into `master` and deploy `master` to the production site. All done!

Here's a handy "Am I ready to deploy?" checklist:

- [ ] Did you test your changes locally?
- [ ] Did you test your changes on staging?
- [ ] Did you open a pull request for this?
- [ ] ~~Did the CI tests finish successfully?~~ (they don't work right now)
- [ ] If your change is significant, did you present them at a meeting?