The DesignExchange app is constantly changing.  
Here's how we submit, review, and deploy changes.

## About production and staging

We have this app running on two sites:

- Production: [thedesignexchange.herokuapp.com](https://thedesignexchange.herokuapp.com/)  
  This is the actual site people use.
- Staging: [thedesignexchange-staging.herokuapp.com](https://thedesignexchange-staging.herokuapp.com/)  
  This site is a sandbox that has an identical set up as production, except its data may be outdated, wrong or missing.


## Deployment calendar

We operate on a **weekly** release cycle.

| when            | for everyone                                                                                                                                                                        | for developers                                                                                                                  |
|:----------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------|
| Tue-Fri         | Not much going on. The developers are hard at work!                                                                                                                                 | You can make whatever changes you want to staging.                                                                              |
| sometime Friday | We will send out proposed changes to everyone. It will be a GitHub pull request [here](<https://github.com/TheDesignExchange/app/labels/release>), and it will also be in an email. | We will make a pull request from staging to master (this sends the email), and deploy the `staging` branch to the staging site. |
| Fri-Tue         | Please look at the staging site, and if there are any issues, please bring them up by replying to to the email or the GitHub pull request.                                                 | We will re-deploy staging as necessary to fix issues brought up.                                                                |
| Wednesday meeting | We will all look at the staging site and review the changes together. If all looks good then we'll make the changes live on the main site!                                          | We'll merge the pull request, and deploy `master` to production.                                                                |

## Developers, please read this!

Okay, so you've made a feature of you fixed something. Nice job! Let's make those changes live. Here's what the process looks like:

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
