# App
## Control tab
#### Indicator
&nbsp;&nbsp;![success][success indicator]&nbsp;&nbsp;&nbsp;The python framework is up and running.
![loading][loading indicator]&nbsp;&nbsp;The python framework is initializing, details in Logcat.
&nbsp;&nbsp;![error][error indicator]&nbsp;&nbsp;&nbsp;An error occurred during initialization, details are probably in Logcat.
    
#### Clear Widgets
Revert all widgets to the initial widget manager. [State][state ref] is unaffected.

#### Clear Timers
Cancel all existing [timers][timer ref]. This might interfere with the normal behaviour of widgets.

#### Clear State
Clears all [state][state ref] scopes (local, nonlocal, global). Same as calling [`wipe_state`][wipe_state ref]

#### Restart
Restart the appy process. Same as calling [`restart`][restart ref]

## Logcat tab
Displays the android logcat.

## Pip tab
Run shell commands (specifically pip).
Use the stop button to kill the child process.

## Files tab
Manage python files.
Each python file can be reloaded (re-reading the file) or unloaded.
The info button displays the last exception caused by this python file.

#### File browser
Use the goto button to navigate to the examples folder and load python files from there.

## Configurations tab
View and edit widgets [configurations][configuration ref].
Configurations are encoded as json strings and are converted to python dicts.

## Crashes tab
The first panel displays unhandled java exceptions which caused the whole process to crash.
The second panel displays process crashes using the [faulthandler python module][faulthandler ref].

## Settings tab:
* Width and height corrections. Used to correct wrong widget measurements reported by the widget provider (See [correction][correction ref])


[success indicator]: success_indicator.png
[loading indicator]: loading_indicator.gif
[error indicator]: error_indicator.png
[state ref]: state_config#state
[timer ref]: widgets#timers
[wipe_state ref]: widget_module#wipe_state-
[restart ref]: widget_module#restart-
[configuration ref]: state_config#configurations
[faulthandler ref]: https://docs.python.org/3/library/faulthandler.html
[correction ref]: setup#correcting-widget-size
