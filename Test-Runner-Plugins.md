Test Runner Plugins
===================

- [Plugins](#plugins)
    - [Content Plugins](#content-plugins)
        - [Dialog](#dialog)
        - [Exit Messages](#exit-messages)
        - [Feedback Modal Message](#feedback-modal-message)
        - [Feedback Inline Message](#feedback-inline-message)
        - [Modal Feedback](#modal-feedback)
        - [Feedback](#feedback)
        - [Loading Bar](#loading-bar)
        - [Overlay](#overlay)
        - [Collapser](#collapser)
        - [Rubric Block](#rubric-block)
    - [Control Plugins](#control-plugins)
        [Connectivity Check](#connectivity-check)
        [Duration Record](#duration-record)
        [Progress Indicator](#progress-indicator)
        [Test State](#test-state)
        [Timer Indicator](#timer-indicator)
        [Title Indicator](#title-indicator)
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

Those plugins are intended to be related to the test content.


### Dialog

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | No | - | - | -

Displays popups that requires user interactions.
This plugin is required since it is responsible of the messages display.

- **Since:** v2.18.0
- **Identifier:** `dialog`
- **Namespace:** `taoQtiTest/views/js/runner/plugins/content/dialog/dialog`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `alert.*` | `message`, `callback` | Displays an alert message, the provided callback will be invoked once the test taker will acknowledge
listen | `confirm.*` | `message`, `accept`, `reject` | Displays a confirm message, the provided callbacks will be invoked with respect to the test taker response
listen | `closedialog.*` | `accept` | Close all dialogs. The namespace of the event allows to restrict the target. By default all dialogs will be closed with reject. The `accept` parameter allows to close with accept.


### Exit Messages

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | Yes | No | - | - | -

Displays messages when a test taker leaves the test.

- **Since:** v2.30.0
- **Identifier:** `exitMessages`
- **Namespace:** `taoQtiTest/runner/plugins/content/dialog/exitMessages`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `leave` | `data` | When the `leave` event comes with a message, displays it and wait before allowing to end the session
emit | 'alert.leave' | `data.message` | Displays an alert message to bring the exit reason to the test taker


### Feedback Modal Message

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | Yes | - | - | Yes

Sub-plugin used by the QTI Feedback feature. Displays the feedback using a modal alert.

- **Since:** v5.10.0
- **Identifier:** `itemAlertMessage`
- **Namespace:** `taoQtiTest/views/js/runner/plugins/content/dialog/itemAlertMessage`
- **Config:** Set the TAO registry entry `['taoQtiItem/qtiRunner/core/QtiRunner']['inlineModalFeedback']` to `false`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
emit | `plugin-resume.itemAlertMessage` | | The test taker has acknowledged the feedback


### Feedback Inline Message

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | Yes | - | - | Yes

Sub-plugin used by the QTI Feedback feature. Displays the feedback by injecting inline messages inside the item.

- **Since:** v5.10.0
- **Identifier:** `itemInlineMessage`
- **Namespace:** `taoQtiTest/views/js/runner/plugins/content/dialog/itemInlineMessage`
- **Config:** Set the TAO registry entry `['taoQtiItem/qtiRunner/core/QtiRunner']['inlineModalFeedback']` to `true`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
emit | `plugin-resume.itemInlineMessage` | | The test taker has acknowledged the feedback


### Modal Feedback

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | Yes | - | - | Yes

Displays QTI feedback

- **Since:** v5.10.0
- **Identifier:** `modalFeedback`
- **Namespace:** `taoQtiTest/runner/plugins/content/modalFeedback/modalFeedback`
- **Config:** Set the TAO registry entry `['taoQtiItem/qtiRunner/core/QtiRunner']['inlineModalFeedback']` either to `true` or `false`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `modalFeedbacks` | `renderingQueue`,`done`,`inline` | Displays the feedback as requested
listen | `plugin-resume.itemAlertMessage` | | Closes the feedback as the test taker acknowledge it
listen | `plugin-resume.itemInlineMessage` | | Closes the feedback as the test taker acknowledge it


### Feedback

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | No | - | - | -

Displays notifications into feedback popups.

- **Since:** v2.18.0
- **Identifier:** `feedback`
- **Namespace:** `taoQtiTest/views/js/runner/plugins/content/feedback/feedback`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `error` | `err` | Displays message when an error occurs
listen | `danger` | `message` | Warns the user about something, with a danger level
listen | `warning` | `message` | Warns the user about something
listen | `info` | `message` | Displays an info message
listen | `alert.*` | | Closes existing feedback
listen | `confirm.*` | | Closes existing feedback
listen | `unloaditem` | | Closes existing feedback


### Loading Bar

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | Yes | No | - | - | -

Shows a loading bar when the test is loading

- **Since:** v2.32.0
- **Identifier:** `loading`
- **Namespace:** `taoQtiTest/views/js/runner/plugins/content/loading/loading`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `unloaditem` | | Displays the loading bar
listen | `renderitem` | | Hide the loading bar


### Overlay

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | Yes | Yes | - | -

Add an overlay over items when disabled

- **Since:** v2.18.0
- **Identifier:** `overlay`
- **Namespace:** `taoQtiTest/runner/plugins/content/overlay/overlay`

- **Config:**
    - `plugins`:
        - `overlay`: @since 2.26.0
            - `full`: When set to `true`, completely obfuscate the current item when displayed (default: `false`)

    ```php
        'plugins' => [
            'overlay' => [
                'full' => false
            ],
        ],
    ```

- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `disableitem` | | Displays the overlay
listen | `enableitem` | | Hides the overlay
listen | `unloaditem` | | Hides the overlay


### Collapser
Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | Yes | Yes | - | -

Reduce the size of the tools when the available space is not enough

- **Since:** v5.5.0
- **Identifier:** `collapser`
- **Namespace:** `taoQtiTest/runner/plugins/content/responsiveness/collapser`

- **Config:**
    - `plugins`:
        - `collapser`:
            - `collapseTools`: When set to `true`, manage the size of the tools bar (default: `true`)
            - `collapseNavigation`: When set to `true`, manage the size of the navigation bar (default: `false`)
            - `hover`: When the buttons are reduced, allow an expand when the mouse is over a button (default: `false`)

    ```php
        'plugins' => [
            'collapser' => [
                'collapseTools' => true,
                'collapseNavigation' => false,
                'hover' => false
            ]
        ],
    ```

- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `renderitem` | | Update the size of the bar
listen | `loaditem` | | Update the size of the bar


### Rubric Block

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | Yes | No | - | - | -

Displays the test rubric blocks

- **Since:** v2.18.0
- **Identifier:** `rubricBlock`
- **Namespace:** `taoQtiTest/runner/plugins/content/rubricBlock/rubricBlock`
- **Events:** This plugins does not trigger events, however it listen to

- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `ready` | | Hides the rubric blocks if any
listen | `loadrubricblock` | | Inject and displays the rubric blocks if any
listen | `renderitem` | | Shows the rubric blocks if any
listen | `unloaditem` | | Hides and removes the rubric blocks if any


## Control Plugins

Those plugins are intended to provide a control on the test


### Connectivity Check

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | Yes | No | - | - | -

Pauses the test when the network looses the connection

- **Since:** v2.32.0
- **Identifier:** `connectivity`
- **Namespace:** `taoQtiTest/runner/plugins/controls/connectivity/connectivity`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `window`.`offline` | | The browser looses the connection
listen | `window`.`online` | | The browser retrieves the connection
listen | `error` | | Detect connection error
listen | `proxy`.`receive` | | Detect reconnection through the proxy
listen | `disconnect` | | Set the runner state to `disconnected`
listen | `reconnect` | | Remove the `disconnected` state from the runner
emit | `disconnect` | | Emit this event when the browser has loss the connection
emit | `reconnect` | | Emit this event when the browser has retrieved the connection


### Duration Record

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | No | - | - | -

Record accurately time spent by the test taker

- **Since:** v2.24.0
- **Identifier:** `duration`
- **Namespace:** `taoQtiTest/runner/plugins/controls/duration/duration`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `renderitem` | | Enables the plugin
listen | `enableitem` | | Enables the plugin
listen | `disableitem` | | Disables the plugin
listen | `move` | | Disables the plugin
listen | `skip` | | Disables the plugin
listen | `error` | | Disables the plugin
listen | `plugin-get.duration` | | Loads the duration from store
listen | `finish` | | Removes the duration store


### Progress Indicator

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | Yes | Yes | Yes | - | -

Displays the current progression within the test by using a progress bar.

- **Since:** v2.17.0
- **Identifier:** `progressbar`
- **Namespace:** `taoQtiTest/runner/plugins/controls/progressbar/progressbar`
- **Config:** Please refer to [the Test Runner Options chapter](Test-Runner-Config.md#platform-options)
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `ready`| | Updates the progress bar
listen | `loaditem`| | Updates the progress bar


### Test State

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | No | - | - | -

Manage the test state. Detects if the test has been paused or finished, and then leave it.
Also detects state inconsistency, then leave immediately the test.

- **Since:** v2.29.0
- **Identifier:** `testState`
- **Namespace:** `taoQtiTest/runner/plugins/controls/testState/testState`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
emit | `destroy` | | Force to leave the test if the state is inconsistent
emit | `leave` | `data` | Force to leave the test it has been paused or finished, provide a message to display


### Timer Indicator

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
Yes | Yes | Yes | Yes | Yes | -

Manage the timers, triggers timeout
Add countdown when remaining time

- **Since:** v2.18.0
- **Identifier:** `timer`
- **Namespace:** `taoQtiTest/runner/plugins/controls/timer/timer`
- **Config:** Please refer to [the Test Runner Options chapter](Test-Runner-Config.md#platform-options)
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `storechange` | | Clear the storage when changing store
listen | `loaditem` | | Updates the timers
listen | `resumeitem` | | Updates the timers
listen | `renderitem` | | Enables the timers
listen | `enableitem` | | Enables the timers
listen | `disableitem` | | Disables the timers
listen | `disconnect` | | Disables the timers
listen | `move` | | Detects if the test taker leaves a timed section. Update, remove or add the timers.
listen | `finish` | | Clear the storage when the test is finished
emit | `confirm.exittimed`| `message`, `accept`, `reject` | Prompts the test taker that he/she is leaving a timed section
emit | `enableitem` | | Restore the item if the test taker refuse to leave the timed section
emit | `enablenav` | | Restore the item if the test taker refuse to leave the timed section
emit | `info` | `message` | Displays a message about the remaining time with info layout
emit | `warning` | `message` | Displays a message about the remaining time with warning layout
emit | `danger` | `message` | Displays a message about the remaining time with danger layout
emit | `error` | `message` | Displays a message about the remaining time with error layout


### Title Indicator

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | Yes | No | - | - | -

Display the title of current test element

- **Since:** v2.17.0
- **Identifier:** `title`
- **Namespace:** `taoQtiTest/runner/plugins/controls/title/title`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---
listen | `renderitem` | | Updates the displayed title


## Navigation Plugins


### `review/review`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `review`
- **Namespace:** `taoQtiTest/runner/plugins/navigation/review/review`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---

### `next`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `next`
- **Namespace:** `taoQtiTest/runner/plugins/navigation/next`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---

### `nextSection`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `nextSection`
- **Namespace:** `taoQtiTest/runner/plugins/navigation/nextSection`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---

### `previous`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `previous`
- **Namespace:** `taoQtiTest/runner/plugins/navigation/previous`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---

### `skip`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `skip`
- **Namespace:** `taoQtiTest/runner/plugins/navigation/skip`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---


## Security Plugins

### `disableRightClick`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `disableRightClick`
- **Namespace:** `taoQtiTest/runner/plugins/security/disableRightClick`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---


## Tools Plugins

### `comment/comment`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `comment`
- **Namespace:** `taoQtiTest/runner/plugins/tools/comment/comment`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---


### `documentViewer/documentViewer`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `documentViewer`
- **Namespace:** `taoQtiTest/runner/plugins/tools/documentViewer/documentViewer`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---


### `itemThemeSwitcher/itemThemeSwitcher`

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `itemThemeSwitcher`
- **Namespace:** `taoQtiTest/runner/plugins/tools/itemThemeSwitcher/itemThemeSwitcher`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---


### Calculator

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v2.28.0
- **Identifier:** `calculator`
- **Namespace:** `taoQtiTest/runner/plugins/tools/calculator`
- **Events:**


### Zoom

Required | Default | Configurable | Platform Option | Test Option | Other Option
--- | --- | --- | --- | --- | ---
No | No | No | - | - | -



- **Since:** v
- **Identifier:** `zoom`
- **Namespace:** `taoQtiTest/runner/plugins/tools/zoom`
- **Events:**

Mode | Event | Parameters | Description
--- | --- | --- | --- | ---


# Registry


# Features

