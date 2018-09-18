# Testing Frameworks considered
## Cucumber
pros:
* bdd first testing framework
* large support base

cons:
* Not python based

## behave
pros:
* python testing framework
* bdd first testing framework
* fairly large developer support
* solves issues that cucumber, lettuce, and Freshen frameworks were unable to solve
* designed as python's "cucumber" replacement

cons:
* Separate test runner than pytest

## Tavern
pros:
* python testing framework
* large developer support base
* Easy installation (pytest plugin)
* supported through docker 

cons:
* not designed as a bdd first testing framework

## Decision
Due to the limitations of bdd type testing from Tavern, behave seems to be a better fit for what we are trying to accomplish. It is better able to describe the behavior of the API's usages and thus will better influence how the tests are written. Although Tavern is supported through pytest, the separate test runner from behave is not such a large factor that it outweighs the self explaining testing syntax offered by the behave framework.