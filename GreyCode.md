# GreyCode

The Greycode Spec is an example of [Grey Encoding](https://en.wikipedia.org/wiki/Gray_code). This specification only describes counting in two digits. 

## Version 1

This is the pluscal version. However, one cannot express an invariant across two states, e.g., use both non-prime and prime variables. Thus I inserted _ghost variables_ to track transitions between states. 

GreyCode with "Action" or Ghost variables: https://github.com/JeremyLWright/specs/blob/e414f223650d55c312f71d57379f5ac3735d3715/algorithm/GreyCodeCounter/GreyCodeCounter.tla

## Version 2

[Alex](https://github.com/Alexander-N) pointed out that the action variables and pluscal were overly complex for what is essentially a simple counting state machine. Thus, version 2 is straight TLA+ with a Temporal equation to describe the invariant.

https://github.com/JeremyLWright/specs/blob/26697b077183afe96e689b0578d5107ca9e4d60a/algorithm/GreyCodeCounter/GreyCodeCounter.tla

The implication and temporal variables makes the code much tighter.
