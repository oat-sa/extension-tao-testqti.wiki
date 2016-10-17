Test Runner
===========

- [Runner](#runner)



## Runner

There is currently two versions of the QTI Test Runner.

The first version, let call it the Old Test Runner, is based on iframes and use a monolithic architecture, which is not easy to extend.

The new version, let call it the New Test Runner, is based on a modular approach.
It is built using the test engine provided by the [taoTests extension](https://github.com/oat-sa/extension-tao-test/wiki/Test-Runner).
This engine is based on the *Delegation* design pattern and provide a way to extend the features by using plugins.
