This is a postmortem of an issue with the app. I'm writing this down because the problem may happen again in the future. Thanks to Jackie for bringing this to attention and attempting many fixes.)

---

On 2015-10-25, we noticed that the search page on staging was returning 500.

Further inspection (`heroku logs --app thedesignexchange-staging --tail`) revealed that the Solr service was up but couldn't find some resource:  
<img width="623" src="https://cloud.githubusercontent.com/assets/1570168/10715191/dcec2cfc-7ac9-11e5-8d08-c8d476c4702d.png">

We tried the following solutions, none of which worked:

1. **Restarting the dyno**  
   `heroku restart --app thedesignexchange-staging`  
   This did nothing.

2. **Deploying a known working version**  
   Production at the time was on [`134e9fe`](https://github.com/TheDesignExchange/app/commit/134e9fec103eb0651dfbe8a58160092f4c351d89) ([here is one way to check](https://dashboard.heroku.com/pipelines/9007e28f-c55a-44b5-94d1-b3aced82fcc8)). We deployed that to staging. Deployment succeeded by the error persisted.

3. **Resetting the database**  
   `heroku pg:info --app thedesignexchange-staging` to get `DATABASE_NAME`  
   `heroku pg:reset DATABASE_NAME --app thedesignexchange-staging`  
   `heroku run --app thedesignexchange-staging rake db:schema:load db:migrate db:seed`  
   Things ran without error until `rake db:seed`, which ran into a similar Solr error.

The conclusion from these three attempts was that it was literally  Solr that was screwing up, which was something we didn't encounter often before.

The following Stack Overflow answer offers the real solution:

[<img width="765" src="https://cloud.githubusercontent.com/assets/1570168/10715201/c27df570-7aca-11e5-87fc-d968a69ffff3.png">](http://stackoverflow.com/a/31409337/782045)

This worked immediately.

**Unanswered questions**

- Why did this happen in the first place?  
  Some code we pushed? Someone changed some setup? Something out of our control?
- If some code we pushed, how can we make pushes to staging not affect subsequent pushes? This will make results more reproducible. Possibly we can wipe and reseed the db after each push to staging.
- If someone changed some setup, is there a place to see an audit log?
- How do we keep this from happening to production?
- Regarding how hard it was to find a solution: Is our current solution the best? Should we move back to in-house?