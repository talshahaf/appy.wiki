## Control tab  
#### Indicator  
&nbsp;&nbsp;![success][success indicator]&nbsp;&nbsp;&nbsp;The python framework is up and running.  
![loading][loading indicator]&nbsp;&nbsp;The python framework is initializing, details in Logcat.  
&nbsp;&nbsp;![error][error indicator]&nbsp;&nbsp;&nbsp;An error occurred during initialization, details are probably in Logcat.  
  
#### Manage Widgets  
[Recreate][create ref] or clear widgets.  


#### Clear Timers  
Cancel all existing [timers][timer ref]. This might interfere with the normal behaviour of widgets.  

#### Clear State  
Clears all [state][state ref] scopes (local, nonlocal, global). Same as calling [`wipe_state`][wipe_state ref]  

#### Reset Examples  
Extracts all [examples][examples ref] scripts to the examples dir (again). This is useful if new examples were added.  

#### Dump Stacktrace  
Dumps the current stacktrace of all threads (java and python). Can be viewed in [Crashes tab](#crashes-tab).  

#### Restart  
Restart the appy process. Same as calling [`restart`][restart ref]  

## Files tab  
Manage python files.  
Each python file can be reloaded (re-reading the file) or unloaded.  
The info button displays the last exception caused by this python file.  

#### File browser  
Use the goto button to navigate to the examples folder and load python files from there.  

## Configurations tab  
View and edit widgets [configurations][configuration ref].  
Configurations are encoded as json strings and are converted to python dicts.  

## Apps tab
View and manage [widget apps][apps ref].  

## Logcat tab  
Displays the android logcat.  

## Pip tab  
Run shell commands (specifically pip).  
Use the stop button to kill the child process.  

## State tab  
View all [state][state ref] scopes. Useful for debugging.  

## Crashes tab  
View all crashes and stacktraces. You can also export them to a zip file.  

## Settings tab:  
* Size factor. Used to correct wrong sized widgets, can be configured globaly or for specific widgets.  
* Width and height corrections. Used to correct wrong widget measurements reported by the widget provider.  
* Auto reload python files.  
* Preferred script directory. Click to copy to clipboard.  
* Appy python version.  


[success indicator]: success_indicator.png  
[loading indicator]: loading_indicator.gif  
[error indicator]: error_indicator.png  
[state ref]: State-and-Configuration#state  
[timer ref]: Widget-Control#timers  
[wipe_state ref]: Widget-Module#wipe_state  
[examples ref]: Examples  
[restart ref]: Widget-Module#restart  
[configuration ref]: State-and-Configuration#configurations  
[faulthandler ref]: https://docs.python.org/3/library/faulthandler.html  
[create ref]:  Widget-Control#create  
[apps ref]: Apps  
