## Project Overview

Create a donation form on a Drupal 8 site, with the form and related features in a custom module. Collect input for who is making the donation, how much, and use Stripe for processing payments. Host on github and allow for a simple installation, possibly using Composer, and requiring only enabling of the custom donate module.

### Optional Features

- Allow the user to select from a list of donation amounts or enter a custom value
- Track the status of the transaction from Stripe in Drupal with a record of the donation
- Use AJAX to validate the form inputs

### Initial Thoughts

The use of github and developing on a simple Drupal 8 installation with a custom module sounds straight forward. Because I am not familiar with Drupal 8 installations with Composer; however, I am passing on install-with-Composer option for now, in favor of completing the main application task first, and perhaps other optional features. 

Other areas will need research, since my experience for this last couple of years has been with D6 and D7. 

- Stripe: add-on payment method for Commerce/Ubercart, or is there a stand-alone solution, or go directly to Stripe via API?)
- D8 forms, have they changed?

Other areas, such as module development, AJAX, widgets for select lists, recording transactions are straight forward.

## Development Environment

Use the free dev hosting available on Pantheon, using a familiar workflow, with an external github repository. If time, circle back around and look into the Composer installation idea. Used this procedure to get started:

1. Create a basic D8 development site on Pantheon, `kckd8`.
2. Find the `SSH Clone URL`, under `Connections`, in the Pantheon dev site page. Use this to make a local clone (using mac book pro, iterm2)
3. In the local clone, rename the git remotes from `origin` to `pantheon`. (I prefer to use `origin` to refer to the github repos.)
4. Create a repository on Github for `kckd8`.
5. Back in the local clone, set up a remote called origin using `git remote add origin git@github.com:kckarrick/kckd8.git`.
6. Then push to origin using `git push -u origin master`.

## Research

### Stripe

Seems there are multiple solutions, but it appears that for D8, knowledge of use of Composer is  needed. I found and installed Composer from `https://getcomposer.org`, copied to /usr/local/bin/composer.


## Change of Plan

After a couple of hours looking into this, I realize that I will not have the level of expertise on D8/Composer that I would like, in order to present my best solution, in the time I have this weekend. If I were on a job where D8 was required, I would gladly make it my mission, but I am knowledgeable with D7 today. With the idea of going with D7, these points are considered:

- There is a Webform Stripe module that may serve as a starting point
- If that works, most programming required, may be for the extra credit features.
- Set up a new environment and github repos and try it
- Probably need some sort of sandbox account at Stripe
- Install the modules and see what's there.
- Webform, Webform Stripe, Stripe PHP library, and a few common support modules needed

### Process Notes

Since the free dev site on Pantheon does not allow multi-dev creation, we have to use a special git push to test changes: `git push --force pantheon kck-modules-for-stripe-form:master`.

Set up Pantheon machine token to get terminus working so we can update the db after module installs with `terminus drush kckd7.dev updb`.

### Result

Installing the webform stripe module and supporting modules in D7 has resulted in a solution without any coding. This leads me to wonder about the next step. Since the Webform Stripe module is not yet available for D8, porting this to D8 would be a worthy effort. 

## Donate Extend (donate_ex)

Returned a couple of days later to this project and added the `donate_ex` modules which enhances the Stripe Webform implementation with these features:

- Add radio boxes for preset donation amounts, where a selection of `Other` gives the user the option of entering a text value. All handled by jquery.
- Capture data from successful donation payments, and record in `donate_ex_payments` table.
- Provide a report for viewing all payments, reverse chronologically. (CSV output at /donate/report/csv)
