Below is a list of common problems when using and developing with Appy:  

### Widget content is overlapping/too large  
Widgets appear differently depending on your screen resolution and display settings.  
The easiest way to solve this is to either make the widget larger or configure a different size factor for that widget in the [settings][settings ref] tab.  

### Widget content on the edges is not visible / widget content does not take all of its available space  
Sometimes there's a mismatch between the widget's size as reported by the widget provider and its actual size.  
To solve that, adjust the width correction and the height correction settings in the [settings][settings ref] tab.  
Use smaller values to make the widget smaller (useful in the first case).  
Use larger values to make the widget bigger (useful in the second case).  

### Tracing back exceptions  
Tracing exceptions can be hard as the runtime context switches back from java to python multiple times.  
You can view the last unhandled exception for a loaded file in the [files tab][files tab ref].  
It's best to start from the bottom of the trace and work your way up.  

Most common errors include:  
- Setting a non existent [property][element properties ref] on an [element][elements ref] or passing a wrong type to that property.  
- Passing a wrong type to a java method.  

### Code updates and `create`  
The [`create`][create ref] callback is only called once. So:  
- Changes to its code might not be reflected.  
- Other parts of the code that depend on the existence of elements might break.  

Make sure to recreate the widget when changing the [`create`][create ref] callback by:  
- Manually remove and add a new widget to your homescreen.  
- Recreate widget on the [Manage widgets][manage widgets ref] menu.  
- Click on the recreate button that's added when `debug=True` is passed to [register_widget][register_widget ref].  

### State updates  
Same as above, new code might find itself with an old [state][state ref].  
Make sure to account for that, use [state tokens][state tokens ref], or manually view and fix the state in the [state tab][state tab ref].  

### Layout attributes  
- Not using [inverted][inverted attributes ref] properly.  
- Using [attribute variables][attribute variables ref] and not including them in the element list.  
- [Using `debug` on an intermediate attribute][layout functions debug warning ref].  

### Other caveats  
- [state writeback][state writeback ref].  
- [`setdefault` not shadowing][setdefault warning ref].  
- Not using [`R` and `androidR`][R androidR ref].  


[files tab ref]: Main-App#files-tab
[settings ref]: Main-App#settings-tab
[elements ref]: Elements
[element properties ref]: Element-Types-and-Methods
[create ref]: Widget-Control#create
[manage widgets ref]: Main-App#manage-widgets
[register_widget ref]: Widget-Control#register_widget
[state ref]: State-and-Configuration#state
[state tokens ref]: State-and-Configuration#state-tokens
[state tab ref]: Main-App#state-tab
[state writeback ref]: State-and-Configuration#%CD%8F-1
[R androidR ref]: Widgets-Module#%CD%8F
[setdefault warning ref]: State-and-Configuration#%CD%8F
[inverted attributes ref]: Elements#%CD%8F
[layout functions debug warning ref]: Elements#%CD%8F-1
[attribute variables ref]: Elements#attribute-variables
