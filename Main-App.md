## Control tab  
#### Indicator  
&nbsp;&nbsp;![success][success indicator]&nbsp;&nbsp;&nbsp;The python framework is up and running.  
![loading][loading indicator]&nbsp;&nbsp;The python framework is initializing, details in Logcat.  
&nbsp;&nbsp;![error][error indicator]&nbsp;&nbsp;&nbsp;An error occurred during initialization, details are probably in Logcat.  
  
#### Manage Widgets  
[Recreate][create ref] or clear widgets.  

#### Reset Examples  
Extracts all [examples][examples ref] scripts to the examples dir (again). This is useful if new examples were added.  

#### Dump Stacktrace  
Dumps the current stacktrace of all threads (java and python). Can be viewed in [Crashes tab](#crashes-tab).  

#### Restart  
Restart the entire process. Same as calling [`restart`][restart ref]  

#### Reinstall Package  
Restart and reinstall appy package.  

#### Clear Cache Dir  
Remove all files and directories from the widgets cache dir.  

## Files tab  
Manage python files.  
Each python file can be reloaded (re-reading the file) or unloaded.  
The info button displays the last exception caused by this python file.  

#### File browser  
Use the goto button to navigate to the examples folder and load python files from there.  

## Configurations tab  
View and edit widgets [configurations][configuration ref].  
Configurations are set for all widgets of the same type but can also be overridden for specific instances.  
Configurations are encoded as json strings and are converted to python dicts.  

## Apps tab
View and manage [widget apps][apps ref].  

## Logcat tab  
Displays the android logcat.  

## Pip tab  
Run shell commands (specifically pip).  
Use the stop button to kill the child process.  

## State tab  
View and manage all [state][state ref] scopes. Useful for debugging.  

## Timers tab  
View and manage all active [timers][timer ref]. Useful for debugging.  

## Crashes tab  
View all crashes and stacktraces. You can also export them to a zip file.  

## Settings tab  
* Size factor. Used to correct wrong sized widgets, can be configured globally or for specific widgets.  
* Width and height corrections. Used to correct wrong widget measurements reported by the widget provider, can be configured globally or for specific widgets.  
* Auto reload python files.  
* Debug bounding boxes. Add bounding boxes to all elements of all widgets, used to debug element placements and sizes.  
* Disable or enable [GIL][gil ref] in python (GIL disabled by default).  
* Preferred script directory. Click to copy to clipboard.  
* Appy python version.  


[success indicator]: success_indicator.png  
[loading indicator]: loading_indicator.gif  
[error indicator]: error_indicator.png  
[state ref]: State-and-Configuration#state  
[timer ref]: Widget-Control#timers  
[wipe_state ref]: Widgets-Module#wipe_state  
[examples ref]: Examples  
[restart ref]: Widgets-Module#restart  
[configuration ref]: State-and-Configuration#configurations  
[faulthandler ref]: https://docs.python.org/3/library/faulthandler.html  
[create ref]:  Widget-Control#create  
[apps ref]: Apps  
[gil ref]: https://docs.python.org/3/c-api/threads.html  