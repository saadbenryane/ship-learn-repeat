# Johari et al. 2017: peeking at A/B tests

*Checking results repeatedly and stopping early inflates false positives.*

Back to the [research index](../index.md).

## The argument
Ordinary p-values and confidence intervals assume you look once. Looking repeatedly and stopping when results look good finds many false winners.

## Who and when
Ramesh Johari, Pete Koomen, Leo Pekelis and David Walsh, KDD 2017.

## Failure mode it names
Small samples and peeking.

## How Ship Learn Repeat answers it
Fix the sample size and stopping rule in advance, or use always-valid methods such as the ones the paper proposes (deployed at Optimizely).

## Sources
- https://dl.acm.org/doi/10.1145/3097983.3097992
