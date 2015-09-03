Okay, so you've made a feature of you fixed something. Nice job! Let's make those changes live.


## About production and staging

We have two sites:

- Production: [thedesignexchange.herokuapp.com](https://thedesignexchange.herokuapp.com/)  
  This is the actual site people use.
- Staging: [thedesignexchange-staging.herokuapp.com](https://thedesignexchange-staging.herokuapp.com/)  
  This site is a sandbox that has an identical set up as production, except its data may be outdated, wrong or missing.


## Deployment calendar

- Developers can deploy experimental changes to staging at any time.
- We will review proposed changes **at the weekly Tuesday meetings**.
- We will deploy approved changes to production **shortly after each meeting**.


## Overview of deploy process

If you write code, here's what the process looks like:

- Make sure you're working on a branch that's not master.  
  Our convention: `featurename-yourname`. Even if multiple people are working on the feature. The goal is to make one person accountable for each feature.
- Test locally first!
- Open a pull request for merging your branch into `master` but don't merge yet!
- Ask Jackie or Sean to deploy your branch to staging, anytime.
- Present your changes at a DesignExchange meeting.
- Stay a little after the meeting with Jackie or Sean. We will work with you to merge your pull request. 
- `master` will be deployed to production shortly after every meeting.


## "Am I ready to deploy?" checklist

- [ ] Did you test your changes locally?
- [ ] Did you test your changes on staging?
- [ ] Did you open a pull request for this?
- [ ] ~~Did the CI tests finish successfully?~~ (they don't work right now)
- [ ] If your change is significant, did you present them at a meeting?
