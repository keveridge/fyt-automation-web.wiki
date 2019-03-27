# Prioritizing automation tests

## Overview

Teams have a finite amount of time with build and test their applications. When developing features, your team will be forced to prioritize the order in which they are developed based on your goals.

The same is true when writing test automation. While you may wish to write tests for each feature and edge case, not every test is equally value. 


## Prioritization strategies

So how should you prioritize the writing of your automation tests? Below is a recommended priority order order for test implementation.


### 1. Smoke tests

Smoke tests are the first tests to be executed. If the smoke tests fail, it allows the team to reject the build of the application before expending effort or more time-consuming feature or regression tests.

At a minimum, implement smoke test that check that:

- the application has deployed correctly;
- the most impactful or common points of failure are operating as expected (e.g. connections to micro-services and databases);
- there are no JavaScript errors;
- the user is able to navigate and view all key screens.


### 2. Return On Investment (ROI) tests

Next, write tests for the those features that give you the greatest return on your investment, as identified by your project goals.

> ℹ️ _For example_
>
> If your application is an e-commerce site then one of your goals may be to maximize revenue.
>
> The team would therefore prioritize tests that ensure the user can complete the checkout flow ahead of those verifying that the user can sign-up to an email newsletter.


### 3. New feature tests

Once your most valuable features have tests, focus on implementing tests for each new feature. This will allow you to build a broad test coverage across your application.

> ⚠️ _Scenario coverage_
>
> Start by prioritizing the happy path scenarios for your features as they'll give you the greatest return for investment.
> If your test automation velocity keeps apace with your feature development, continue to implement error paths and edge case scenarios, prioritizing based on your project goals.


### 4. Defect tests

And lastly, if you will have resources remaining, implement tests for each newly discovered defect. This will provide you with fast feedback in the event the defect reoccurs, helping you to ensure that you've applied a permanent fix.


## Summary

By using the prioritizing strategies above, you can ensure you get the most from your the automated tests you implement, even if you're unable to meet all of your automation goals.
