The appy.widgets module contains all widget related functions and methods  

## Widget class  
Every callback gets a `widget` object which contains methods for managing the widget instance.  
A `widget` object can also be created in non-callback context by using the static [`by_id`][widget static methods ref] and [`by_name`][widget static methods ref] methods. (see [user present example][user present example ref])  
This is used for example, in [`interface`][interface ref] callbacks such as a BroadcastReceiver.  

### Configurations  
Access [configuration dict][configuration ref] using the `config` or `raw_config` attributes.  
Access [global configuration dict][global configurations ref] using the `global_config` or `raw_global_config` attributes.  

### Layout attributes  
Similar to [element layout attributes][layout attributes ref], representing the element's parent, either its container or the entire widget.  
All attributes except width and height are 0.  
All element attributes are available.  
Can also be globally accessed using `widgets.parentattributes`.  

#### Whole attributes  
In order to access the entire widget's dimensions while inside a container, use `whole`  
(or globally: `widgets.wholewidgetattributes`).  
```py  
from appy.widgets import TextView, ListView, register_widget  
def create(widget):  
    return [ListView(top=10, left=10, bottom=10, right=10,  
                     #                                                  Child width would be the same as the ListView container  
                     #                                                                      Child height would always be a fifth of the whole widget  
                     children=[TextView(text=str(i), autoTextSize=True, width=widget.width, height=widget.whole.height / 5) for i in range(10)])]  
register_widget('whole example', create)  
```

### State  
Access this widget instance's [`state`][state ref].  
Additionally, these helper methods are available:  
* `locals(self, *attrs)` - Declare `attrs` as [local scope][state scope ref] state variables.  
* `nonlocals(self, *attrs)` - Declare `attrs` as [nonlocal scope][state scope ref] state variables.  
* `globals(self, *attrs)` - Declare `attrs` as [global scope][state scope ref] state variables.  
* `local_token(self, token)` - Set up local scope token [token][token ref].  
* `nonlocal_token(self, token)` - Set up non-local scope token [token][token ref].  
* `global_token(self, token)` - Set up global scope token [token][token ref].  
* `clean_local(self)` - Clean local state (widget instance).  
* `clean_nonlocal(self)` - Clean non-local state (widget type).  
* `clean_global(self)` - Clean global state.  

### Timers  
See [timers][timer ref].  
* `set_absolute_timer(self, timepoint, f, **captures)` - Set a timer to an exact absolute datetime to be called once. Returns timer id.  
* `set_timeout(self, seconds, f, **captures)` - Set a timer to an exact relative time to be called once. Returns timer id.  
* `set_interval(self, seconds, f, **captures)` - Set a timer to an interval to be called multiple times. Returns timer id.  
* `cancel_timer(self, timer_id)` - Cancel timer by timer id.  
* `cancel_all_timers(self)` - Cancel all timers of this widget instance.  

> [!NOTE]  
> `set_interval` for long intervals (>~1 hour) uses inexact timers (as opposed to `set_absolute_timer` and `set_timeout`).  
> If an exact repeating timer is needed, use `set_timeout` and reschedule it manually each time.  

### Events  
* `invalidate(self)` - Generate update event. [Update callback][register_widget ref] will be called after exiting the current callback, similar to [`post`][post ref].  
* `set_loading(self)` - Set widget ui to loading until next ui change.  
* `post(self, f, **captures)` - Call a [callback][callback ref] after exiting the current callback (similar to android's `handler.post`). See [`post`][post ref]  
* `invoke_click(self, element)` - Generate [`click`][click ref] event on element.  
* `invoke_item_click(self, element, position)` - Generate [`itemclick`][itemclick ref] event on collection element.  

### Misc  
* `size(self)` - Get the actual current widget instance size in pixels. Returns a tuple: `(width, height)`  
* `widget_id` - `int` representing the current widget instance. Can be used to create a Widget instance.  
* `R` and `androidR` - The `R` and `android.R` classes in android containing resources such as drawables.  
* `set_last_error(error: str | BaseException)` - Set the last error message for this widget, useful if you want to report an error but can still continue.  
* `set_file_error(error: str | BaseException)` - Similar to `set_last_error` but the error will be associated with the entire python file instead of this specific widget instance.  
* `set_settings_action_text(text)` - Set the custom action display text for this widget's configure dialog. See also [`on_settings_action`][on_settings_action ref].  
* `views_snapshot()` - Gets a read-only element list snapshot similar to the `views` argument in [widget callbacks][register_widget common arguments ref]. Useful in contexts where the `views` argument is unavailable (such as accessing it from another widget instance).  
* `description` - Read-only, a line describing this specific widget instance displayed in Appy's widget select menus. Can be used to manually implement a widget selection dialog.  
* `title` - Get or set this widget's app title. (See [on_app callback][on_app callback ref]).  

#### ͏
> [!TIP]  
> It is advised to use this method instead of accessing the java classes directly with `java.clazz.appy.R.drawable()` or `java.clazz.android.R.drawable().`  
> Since in android resources are simply integers that might change when updating to a new app version.  

### Creating widget instances  
* `by_id(widget_id)` - Static method to create a Widget instance from `widget_id`  
* `by_name(name)` - Static method to get the Widget instances for all existing instances of the widget type (Same name is given to [`register_widget`][register_widget ref]). Returns a `list`.  

## Additional functions  
#### `download_resource(url)`  
Downloads a resource from url.  
Returns the local path to the resource.  
This function blocks.  
Use the `file_uri` function when passing the url to element's `*URI` attributes.  

```py  
from appy import widgets  
from appy.widgets import ImageView, register_widget  

def create(widget):  
    image = ImageView()  
    image.imageURI = widgets.file_uri(widgets.download_resource('https://upload.wikimedia.org/wikipedia/en/a/a9/Example.jpg'))  
    return [image]  

register_widget('image widget', create)  
```  

#### `file_uri(path)`  
Converts a file path to a file uri that can be passed to element's `uri*` attributes.  
Not all paths can be converted.  

#### `drawable_resource_to_bytes(resource_id, background_color=None, canvas_size_factor=None)`  
Converts an android drawable resource into a PNG and returns it as `bytes`.  
`canvas_size_factor` is an optional scaling of the canvas around the drawable.  
`1` does nothing, `2` makes a canvas twice the size of the drawable and places it at its center.  

> [!TIP]  
> It is recommended to use a value of `2` and supply a `background_color` as well when generating an icon for an [app][apps ref].  

#### `cache_dir()`  
Returns the preferred directory for saving and accessing files.  
Files in this directory are guaranteed to be accessible through `file_uri` by widget elements or other apps.  

#### `preferred_script_dir()`  
Returns the preferred directory for saving python files.  
This directory should be accessible to file managers.  

#### `request_permissions(*permissions, timeout=None)`  
Display permission request popup.  
Each permission should be a str of a field in the [Android Manifest.permission class][permissions ref], for example: `"ACCESS_FINE_LOCATION"`.  
Returns a tuple: `(list of approved permissions, list of denied permissions)`.  
This function blocks until the user reacts to all requests, but no more than `timeout` seconds (if given).  

#### `has_permissions(*permissions)`  
Check whether `permissions` are approved.  
Returns a tuple: `(list of approved permissions, list of denied permissions)`.  

#### `request_config_change(config, all_widgets=False, timeout=None)`  
Display a config change popup for the supplied config key.  
If `all_widgets` is `True`, the config popup will let the user change the widget config for all instances (See [Configuration][configuration ref]).  
If `all_widgets` is `False`, the config popup will be set to change the configuration of that specific widget by default but will still allow the user to change the configuration for all instances as well.  
This function blocks until the user is done, but no more than `timeout` seconds (if given).  

#### `request_global_config_change(config, all_widgets=False, timeout=None)`  
Same as above, but displays the [global configuration][global configurations ref] popup instead.  
Can be called as a static method as well, but doing so would automatically set `all_widgets=True`.  

#### `declare_global_config(key, default_value, description=None)`  
Create a [global configuration][global configurations ref] entry.  
If it already exists, it is updated.  

#### `get_global_config_dict(widget_id, raw=False)`  
Static version of the `global_config` and `raw_global_config` [attributes][configuration attributes ref].  

#### `start_config_activity(all_widgets=False)`  
Go to the configuration screen of this widget (See [Configuration][configuration ref]).  
This lets the user quickly configure the behaviour of the widget.  
If `all_widgets` is `True`, go to the configuration screen for all widgets.  
If `all_widgets` is `False`, go to the configuration screen of this specific widget instance.  
This function does not block.  

#### `start_global_config_activity(all_widgets=False)`  
Same as above, but displays the [global configuration][global configurations ref] screen instead.  
Can be called as a static method as well, but doing so would automatically set `all_widgets=True`.  

<h4 id="show_dialog"></h4>  

#### `show_dialog(title, text, buttons=('Yes', 'No'), edittexts: tuple[DialogEditText, ...] | DialogEditText = tuple(), icon_res=None, timeout=None)`  
Show a dialog to the user, optionally with editable text boxes or option selectors.  
`edittexts`: a single `DialogEditText(initial_text='', hint='', options=None)` object or a tuple of them.  
If `options` is not `None`, the corresponding text box will not be editable and the user will be able to choose between the given options.  
This function returns either `button_index` or `(button_index, texts...)`  
`button_index` is the button index that the user clicked on or `-1` if the dialog was cancelled.  
`texts` are the values of the editable text boxes.  
This function blocks until the user reacts to the dialog, but no more than `timeout` seconds (if given).  

#### `show_option_dialog(title, options: tuple[str | tuple[str, str], ...], timeout=None)`  
Show an option dialog to the user.  
If an options element is a single `str`, it is the text to display as that option.  
If an options element is a pair, the first `str` is the text to display. If the user picks this option, a confirmation dialog will appear with the second `str` as its text.  
Returns the index of the chosen option or `-1` if the dialog was canceled.  
This function blocks until the user reacts to the dialog, but no more than `timeout` seconds (if given).  

#### `show_confirmation(title, text, icon_res=None, timeout=None)`  
Helper function to show a confirmation dialog to the user.  
`icon_res` and `timeout` are the same as in `show_dialog`.  

#### `toast(text, long=False)`  
Shows a [Toast][Toast ref] message.  

#### `color(r=0, g=0, b=0, a=255)` or `color(name, a=255)`  
Create a 32bit color: 0xAARRGGBB.  
`name` can be any `str` that represents a color (hex or color name).  

#### `background(widget=None, name=None, color=None, drawable=None)`  
Creates a background element ([RelativeLayout][RelativeLayout ref])  
Available `drawable` values are: `'rounded_rect'` (default), `'rect'`, and `'oval'`.  
The default color is (0, 0, 0, 100) (semitransparent black) but can be changed via the `background_color` [global configurations][global configurations ref].  
If widget is passed, `background` would have access to its `widget_id` which allows for setting individual background color per widget with [global configurations][global configurations ref].  

> [!NOTE]  
> The order in the element lists determines the z-index of the element.  
> Therefore, background should be the first element in the list.  

#### `simple_notification(title, content, channel_name, channel_description, icon=None, click=None, notification_id=None, build_hook=None)`  
Creates an android notification with an optional [callback][callback ref] when clicked.  
If two notifications with the same `notification_id` are created, the second one replaces the first.  
If `notification_id` is None, a random one is generated. Otherwise it is expected to be a non-zero integer.  
If `build_hook` is not None, it is called with the [Notification.Builder][NotificationBuilder ref] java object to allow for further customization.  
Returns the `notification_id`.  

> [!TIP]  
> If you want to keep updating a single notification, it's easier to use a constant `notification_id` than to save the last generated id and cancel it.  

> [!NOTE]  
> `notification_id`s are global. So to avoid id collisions with other widgets it is recommended to randomly generate one.  
> Generating a random id at the start of the python file will both prevent collisions  
> and stay constant during the run. (It will change only if the python file is reloaded).  

#### `cancel_notification(notification_id)`  
Cancels a notification if it exists. Does nothing if it doesn't.  

#### `restart()`  
Restart the entire process.  

#### `register_widget(name, create, update=None, config=None, config_description=None, on_config=None, on_share=None, on_app=None, on_settings_action=None, debug=False)`  
Registers a widget named `name`.  
See [register_widget][register_widget ref]  

#### `java_context()`  
Get an [android Context object][java android ref] (Appy service), to be used in various android methods.  

#### `call_general_function(func, **kwargs)`  
Call `func` with `**kwargs`. `func` can be a tuple: `(callable, dict)` and the dict will be passed to the callable as well.  
See [callbacks][callback ref].  
This is used to allow for captures, while keeping `func` serializable.  

> [!TIP]  
> All callback callers use this.  

> [!TIP]  
> `func` can be a [coroutine][async def ref] and `call_general_function` can be awaited on.  

> [!NOTE]  
> Only arguments and captures declared by the callable will be passed to it.  
> If the callable accepts **kwargs, all arguments and captures will be passed to it.  

#### `call_general_function_no_async_run(func, **kwargs)`  
Same as `call_general_function` but does not automatically call [`asyncio.run()`][asyncio run ref] if `func` is a [coroutine][async def ref] and the caller is not.  
This should only be used when the normal behaviour is undesired.  

#### `wipe_state()`  
Clear all [state][state ref].  

## elist class  
List of elements.  
A list with additional element finding functions:  

#### `find_all(name=None, id=None)`  
Searches recursively for elements that match `name` or `id` (only one may be supplied).  
Returns a list of all matches or `[]` if none found.  

#### `find(name=None, id=None)`  
Searches recursively for elements that match `name` or `id` (only one may be supplied).  
Returns the first such match or `None` if none found.  

#### `get(name=None, id=None)`  
Searches recursively for elements that match `name` or `id` (only one may be supplied).  
Returns the first such match or raises KeyError if none found.  

#### `__getitem__(self, item)`  
If `slice`, get elements by slice.  
If `int`, get element by id or by index if id is not found.  
If `str`, get element by name (first occurrence).  

#### `__delitem__(self, item)`
If `slice`, deletes elements by slice.  
If `int`, delete elements by id or by index if id is not found.  
If `str`, deletes all elements by name (non-recursively).  

#### `all(self)`  
Iterate over all elements and their children.  


[user present example ref]: Examples#user-present  
[interface ref]: Java-Interface#interfaces  
[configuration ref]: State-and-Configuration#configurations  
[configuration attributes ref]: #configurations  
[global configurations ref]: State-and-Configuration#global-configurations  
[layout attributes ref]: Elements#position-and-size  
[state ref]: State-and-Configuration#state  
[timer ref]: Widget-Control#timers  
[timetime ref]: https://docs.python.org/3/library/time.html#time.time  
[post ref]: Widget-Control#post  
[callback ref]: Elements#callbacks  
[async def ref]: https://docs.python.org/3/library/asyncio-task.html  
[register_widget ref]: Widget-Control#register_widget  
[state scope ref]: State-and-Configuration#state  
[token ref]: State-and-Configuration#state-tokens  
[click ref]: Elements#basic-attributes  
[itemclick ref]: Elements#collection-attributes  
[java android ref]: Java-Interface#android  
[basic attributes ref]: Elements#basic-attributes  
[widget static methods ref]: #creating-widget-instances  
[Toast ref]: https://developer.android.com/guide/topics/ui/notifiers/toasts  
[NotificationBuilder ref]: https://developer.android.com/reference/android/app/Notification.Builder  
[RelativeLayout ref]: Element-Types-and-Methods#relativelayout-extends-view  
[apps ref]: Apps  
[permissions ref]: https://developer.android.com/reference/android/Manifest.permission  
[asyncio run ref]: https://docs.python.org/3/library/asyncio-runner.html#asyncio.run  
[on_settings_action ref]: Widget-Control#on_settings_action  
[on_app callback ref]: Widget-Control#on_app  
[register_widget common arguments ref]: Widget-Control#common-arguments  
