---
subtitle: 'It started with a need for accurate decimals, because in JavaScript 0.1 + 0.2 does not equal 0.3.'
metrics:
  - value: 'npm'
    label: 'published while at Visa'
  - value: 'TS'
    label: 'browser and Node'
flowLoop:
  before:
    - title: 'Input'
      detail: 'Pass values as strings, so no precision is lost before the library sees them.'
  branches:
    - label: 'Add, subtract and multiply'
      steps:
        - title: 'Work on digits'
          detail: 'The whole value is not turned into a floating-point number.'
        - title: 'Keep the result'
          detail: 'These operations do not round it to a set number of places.'
    - label: 'Divide'
      steps:
        - title: 'Long division'
          detail: 'The digits of the answer are worked out step by step.'
        - title: 'Round'
          detail: 'The answer is rounded: 8 decimal places and half-even by default. Both can be changed.'
  after:
    title: 'Decimal result'
    detail: 'The value stays in decimal form, as a string or a bigDecimal object.'
  outcome:
    title: 'Round or format'
    detail: 'When needed, round with a choice of modes, or format the number for display.'
flowCaption: 'How a calculation works (simplified)'
---

## Context

I started `js-big-decimal` while working on the Visa Online Invoice Portal, where
I needed accurate decimal calculations on the frontend. JavaScript numbers are
binary floating point, so some ordinary decimal values cannot be held exactly.

The early code began as a rounding filter for AngularJS. It grew into a library
for decimal arithmetic and was published to npm in 2017.

## What I did

I wrote the initial core logic. The library takes numbers as strings and works on
their decimal digits, and it offers a choice of rounding modes. It is written in
TypeScript and works in the browser and in Node.

Since then, other people have contributed to it too.

## The hard part

The two goals were accuracy and efficiency, and where they pulled apart I leaned
towards accuracy.

Publishing it was not the end of the work. Maintaining it has meant handling bug
reports, breaking changes that came with newer JavaScript libraries, and feature
requests.

## Outcome

It is not perfect, and it is not the most optimised option. It does solve a real
problem, and its use has grown over the years: npm downloads rose every year from
2017 to 2025, and by late November 2026 had already passed the total for 2025.
They now stand at more than 13 million, with over 100,000 a week.
