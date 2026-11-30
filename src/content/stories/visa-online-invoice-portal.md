---
subtitle: 'A portal that invoices Visa member banks worldwide, including a separate path for browsers as old as IE7.'
metrics:
  - value: 'IE7+'
    label: 'served by an essential version'
  - value: 'PR checks'
    label: 'coverage and Sonar issues'
flowLoop:
  before:
    - title: 'Open the portal'
      detail: 'A user arrives with whatever browser they have.'
    - title: 'Check browser support'
      detail: 'The app sends them to the right version automatically.'
  branches:
    - label: 'Browsers the main app supports'
      steps:
        - title: 'Main portal'
          detail: 'The full interface.'
    - label: 'Older browsers, back to IE7'
      steps:
        - title: 'Essential portal'
          detail: 'A stripped-down version with the essentials, using jQuery and polyfills.'
  after:
    title: 'Same backend'
    detail: 'One backend feeds both versions of the interface.'
flowCaption: 'How a user reaches the right version (simplified)'
---

## Context

The Visa Online Invoice Portal generates invoices for Visa’s member banks around
the world. I contributed to the main portal. Support for IE7 and, later, the move
to Angular 6 were efforts I drove, and I was the primary contributor to both for
most of the work.

While on the portal I needed accurate decimal calculations on the frontend, which
led me to start [js-big-decimal](/stories/js-big-decimal/).

## What I did

For delivery, I set up a Jenkins pipeline for the branches of the IE7 portal, with
the stages they needed. I also extended the main portal’s Jenkins setup to work
with Sonar and Bitbucket, so coverage reports and Sonar issues were flagged in
pull requests.

Later, I started a drive to modernise the frontend with Angular 6, for better
maintainability, and got management’s approval to go ahead.

## Supporting IE7

The main app used AngularJS and many modern browser functions that IE7 did not
support. Rather than force one interface to fit every browser, the answer was a
second, stripped-down version with the essential features, built with jQuery and
polyfills.

Both versions used the same backend. The app checked what the browser supported
and routed the user to the new or the old interface automatically.

## Outcome

The portal was already live by the time I moved on to Global OpCerts.
