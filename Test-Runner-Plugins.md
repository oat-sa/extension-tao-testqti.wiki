Test Runner Plugins
===================

- [Plugins](#plugins)
    - [Content Plugins](#content-plugins)
    - [Control Plugins](#control-plugins)
    - [Navigation Plugins](#navigation-plugins)
    - [Security Plugins](#security-plugins)
    - [Tools Plugins](#tools-plugins)
- [Registry](#registry)
- [Features](#features)


# Plugins

Thanks to the modular architecture of the new Test Runner, most of the features are provided through plugins.

Plugins are gathered by categories, in order to facilitate their management. There is also a system of tags to complete the categories.
Here is a list of the standard categories:

- `content`: plugins that deal with the test content
- `controls`: plugins that control the test
- `navigation`: plugins that provide tha navigation within the test
- `security`: plugins related to the test security
- `tools`: general purpose tools the test may offer

Some plugins can be configured through the platform options, as described in the [dedicated chapter](Test-Runner-Config.md#plugins).
The options related to each plugins are detailed with the documentation of the concerned plugin.

Plugins must be registered into a config file, that is managed by a [TAO registry](#registry).
Through the registry, plugins can be enabled or disabled for the whole platform.

A system of [features](#features) also allows to enable/disable plugins per deliveries.


## Content Plugins

### dialog/dialog
### dialog/exitMessages
### dialog/itemAlertMessage
### dialog/itemInlineMessage
### feedback/feedback
### loading/loading
### modalFeedback/modalFeedback
### overlay/overlay
### responsiveness/collapser
### rubricBlock/rubricBlock


## Control Plugins

### connectivity/connectivity
### duration/duration
### progressbar/progressbar
### testState/testState
### timer/timer
### timer/timerComponent
### title/title


## Navigation Plugins

### review/navigator
### review/review
### next
### nextSection
### previous
### skip


## Security Plugins

### disableRightClick


## Tools Plugins

### comment/comment
### documentViewer/documentViewer
### itemThemeSwitcher/itemThemeSwitcher
### calculator
### zoom


# Registry


# Features

