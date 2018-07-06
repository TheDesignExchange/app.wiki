## Getting started

* Once you have cloned the repository and set up the environment, you should immediately create a branch called `development_yourfirstname_yourlastname`

## Creating features and fixing issues
* Each feature and independent fix should exist on their own branch
* Since pushes and merges will probably happen regularly, follow this process to make sure you are up to date when creating a new branch:
    1. `git checkout staging`
    2. `git pull` to update your local repository
    3. `git checkout [your development branch]`
    4. `git reset --hard origin/staging` which will update your development branch with the staging
    5. Then create a branch off your development branch in this style `[fix or feature]/[feature or fix title]/#[issue number if it exists]`. For example `fix/modal_display_error/#107`. 
* All of your changes related to that issue should stay on this branch only, if you decide to address another issue, make sure you follow the steps outlined above in order to prevent changes from another issue getting into different branches

Okay, so you've made a feature or you fixed something. Nice job! Let's make those changes live. Here's what the process looks like:

- **Branch.** Make sure you're working on a branch that's not master. This branch is called "feature branch". Our naming convention for feature branches is `featurename-yourname`. Even if multiple people are working on the feature. The goal is to make one person accountable for each feature.
- **Test.** Test locally first! If you want to test your branch experimentally on staging, merge to `staging` and push -- this will automatically deploy to staging.
- **Pull request.** Open a pull request for merging your branch into `staging` but don't merge yet! Ask Jackie or Sean to review your changes. If it looks good we'll merge into `staging` and deploy `staging` to the staging site.
- **Review in person.** Present your changes at the Tuesday meeting. Acquire lots of ooohs and aaahs.
- **Deploy!** Shortly after the meeting, we'll merge `staging` into `master` and deploy `master` to the production site.

Here's a handy "Am I ready to deploy?" checklist:

- [ ] Did you test your changes locally?
- [ ] Did you test your changes on staging?
- [ ] Did you open a pull request for this?
- [ ] ~~Did the CI tests finish successfully?~~ (they don't work right now)
- [ ] If your change is significant, did you present them at a meeting?