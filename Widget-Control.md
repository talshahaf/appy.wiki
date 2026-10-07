## register_widget  
### `register_widget(name, create, update=None, config=None, config_description=None, on_config=None, on_share=None, on_app=None, on_settings_action=None, debug=False)`  
Declare a new widget. Once this is called, the widget will appear in the widget menu.  

#### Common Arguments  
Most of the arguments to this function are [callbacks][callback ref] that are supplied with some common arguments:
* [`widget`][widget class ref] - Used to control widget behaviour.  
* `views` - [`elist`][elist class ref], contains all the [elements][element ref] displayed in this widget. Supports inserting modifying and removing elements. Changes will be applied after the callback returns (See [Post][post ref]).  

#### `create`  
[Callback][callback ref] `(widget, is_app)` when the widget is chosen, expected to return a list of elements to be displayed.  
`is_app` is an optional argument indicating whether this widget is created as an [app][apps ref].  

#### `update`  
[Callback][callback ref] `(widget, views)` when the widget is updating, which occurs when:  
* The widget is resized.  
* The widget is reloading after an error (reload button was clicked).  
* Process restart.  
* [`Widget.invalidate()`][Widget.invalidate ref] is called.  

#### `config`  
`dict(str : jsonable object)` of configurations for the widget `(name : default value)`.  
Configurations declared here are customizable through the [configurations tab][configuration tab ref], allowing each user to change the behaviour of the widget without editing code.  

#### `config_description`  
`dict(str : str)` of descriptions. These will be displayed on the [configurations tab][configuration tab ref].  
Keys must match existing config names.  

#### `on_config`  
[Callback][callback ref] `(widget, views, key)` when the widget configuration is changed. `key` is the changed configuration name.  

#### `on_share`  
[Callback][callback ref] `(widget, views, mimetype, text, data)` when data is shared with the widget.  
Android allows sharing of `text` and/or multiple files (`data` as `dict(file_uri : file_data)`).  
`mimetype` should hint at the data format but is fully decided by the sharer and might not be correct.  

#### `on_app`  
[Callback][callback ref] `(widget)` when a widget is created as an [app][apps ref].  
This callback can optionally return the app title and the app icons to use:  
`title` should be `str`.  
`icons` should be a single `bytes` or a `PIL.Image` object, or a `dict` with keys as selectors specifing when to use which icon.  
Currently supported selectors are either `menu` for the app grid icon and `shortcut` for homescreen shortcuts.  

The returned value can be either: `None`, `title`, `icon/icons`, a pair: `(title, icon/icons)` or `dict(title=title, icon(s)=icon(s))`.  

#### `on_settings_action`  
[Callback][callback ref] `(widget, views)` when the custom action button in the widget configure menu is clicked.  
Custom action is used to implement a user action without specifically adding a button and crowding the widget's UI.  
The custom action display text can be set using [`widget.set_settings_action_text`][set_settings_action_text ref].  

> [!IMPORTANT]  
> Reloading a python file will not call any callbacks and reloading the widget instance (after an error) will only call update.  
> Therefore, changes made in `create` for example, will require creating a new widget instance or recreating the widget using [Manage Widgets][manage widgets ref].  
> For easier development, the `debug` parameter addresses this issue.  

#### `debug`  
`True|False` when `True`, the widget is created with a little red dot on the top right corner, clicking it would cause the widget's `create` method to be called again.  

## Persistency  
Because Android services can be killed and restarted anytime, everything must be saved to disk and therefore be serializable.  
This includes [state][state ref], [callbacks][callback ref], [configurations][configuration ref] and [elements][element ref] (and all of their attributes, such as [tag][tag ref]).  
Serialization is done using `pickle`. Specifically, there is no serialization of lambda-functions. See [callbacks][callback ref].  

## Threading  
All widget callbacks are called from worker threads and only one widget instance's callback will run at any given moment.  
However, [java interfaces][interface ref] can be called from any thread, (depends on the caller).  
For thread communication between interfaces and the widget's ui, use [`Widget.post()`][Widget.post ref] or [`Widget.invalidate()`][Widget.invalidate ref].  
See [user present example][user present example ref].  

## Post  
[`Widget.post()`][Widget.post ref] is used to schedule a call to a callback, which will be called after the current callback has exited.  
This is useful in some cases, because ui updates occur only when callbacks exit.  
For example, when making a button that changes it's visibility and requesting a url.  
This is because the url operation blocks, and updating the ui requires returning from the callback:  

```py  
...  

def operation(widget, views):  
    # any operation that blocks the widget instance's thread.  
    time.sleep(10)  
    # operation is done, make the button visible again  
    views['btn'].visibility = java.clazz.android.view.View().VISIBLE  
    # UI is updated after exiting post callback  
  
def click(widget, views):  
    # will be called after click callback is exited, allowing the button to become invisible  
    widget.post(operation)  
    views['btn'].visibility = java.clazz.android.view.View().INVISIBLE  
    # UI is updated after exiting click callback  
  
...  
```  

Alternatively, `post` can also be used to [communicate between threads][threading ref].  

## Timers  
Timers are set using [`set_interval`][set_interval ref], [`set_timeout`][set_timeout ref] and [`set_absolute_timer`][set_absolute_timer ref].  

> [!WARNING]  
> Timers are cancelled automatically when the associated widget instance is deleted.  
> Active timers will not be cancelled after python file reloading. This might cause unexpected behaviour.  

## Widget  

### Errors  
When an exception is raised, the widget instance will display an error widget which allows reloading (calling update).  
The last exception from each widget type can be viewed in the [File tab][file tab ref].  

> [!IMPORTANT]  
> Not all exceptions can be associated to a specific widget and therefore will not be displayed there.  
> The logcat tab should be used in those cases.  

Appy process crashes can be viewed in the [crash tab][crash tab ref].  

### Unloading  
When a python file is unloaded, all Appy related ([state][state ref], [timers][timer ref], [posts][post ref]) are cleaned up.  
For non-appy related stuff, such as unregistering a broadcast receiver, a global `__del__` function can be defined. (See [user present example][user present example ref])  

> [!CAUTION]  
> `__del__` should not be used to cleanup python objects  
> `__del__` should not block  
> `__del__` should not raise exceptions  


[callback ref]: Elements#callbacks  
[Widget.invalidate ref]: Widgets-Module#events  
[state ref]: State-and-Configuration#state  
[configuration ref]: State-and-Configuration#configurations  
[element ref]: Elements  
[tag ref]: Elements#basic-attributes  
[interface ref]: Java-Interface#interfaces  
[Widget.post ref]: Widgets-Module#events  
[timer ref]: #timers  
[post ref]: #post  
[threading ref]: #threading  
[user present example ref]: Examples#user-present  
[set_interval ref]: Widgets-Module#timers  
[set_timeout ref]: Widgets-Module#timers  
[set_absolute_timer ref]: Widgets-Module#timers  
[file tab ref]: Main-App#files-tab  
[crash tab ref]: Main-App#crashes-tab  
[configuration tab ref]: Main-App#configurations-tab  
[manage widgets ref]: Main-App#manage-widgets  
[apps ref]: Apps  
[set_settings_action_text ref]: Widgets-Module#set_settings_action_text  
[widget class ref]: Widgets-Module#Widget-class  
[elist class ref]: Widgets-Module#elist-class  
