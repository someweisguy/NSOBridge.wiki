## Application Overview

NSO Bridge is an application designed to assist Non-Skating Officials (NSOs) with managing roller derby gameplay and production. It is designed to act as a bridge between the different parts of hosting a roller derby bout to ensure that the game day goes as smoothly as possible. Much in the same way that a skater can act as a bridge to keep the pack together, NSO Bridge is designed to act as a bridge to keep all the NSOs together.

This application is made with FastAPI. FastAPI provides an API documentation page which can be found on the `/docs` page of the server address.

### Bouts

A Bout is the primary model with which users interact. Each Bout has at least two Teams which compete against each other in Jams. A Bout has a period Clock which counts down to the end of the period. Teams may stop the period Clock by calling a Timeout. Teams may also call official reviews. In this application, official reviews are considered a sub-type of Timeout.

The primary responsibility of a Bout is to perform state management. As such, a Bout can be thought of as a state-machine. A Bout can be in one of several states.

* `stopped` the Bout is not running. This occurs before the first Jam begins, during halftime, or after the final period before the Bout is final.
* `lineup` the Bout is running but there is no running Jam nor Timeout. The period Clock may or may not be running.
* `jam` there is a Jam in progress.
* `timeout` there is a Timeout in progress.
* `final` the Bout is complete and the score has been finalized.

