The `template` module provides commonly used widget components.  

## Refresh Button  
#### `refresh_button(on_click, name=None, initial_refresh=True, widget=None, timeout=None, interval=None)`  
A button element that handles updating information.  
When clicked, it fires an operation and becomes invisible until the operation is done.  
Also supports scheduling future updates using a [timeout timer][timer ref] or an [interval timer][timer ref].  
If `initial_refresh`, update will also occur when the button is created. `widget` argument must be supplied if `initial_refresh` is on.  

#### reset_refresh_buttons_if_needed(widget, views)  
Makes all refresh buttons with errors visible.  
This is meant to be called in the widget's [update callback][update callback ref] to recover after a widget refresh errors.  
`reset_refresh_buttons_if_needed` can be used as *the* [update callback][update callback ref] (See [weather example][weather example ref]).  

> -----------------------------------------------------------------------------  
> ### ![][note image] Note  
> If an error occurs during the update operation, the refresh button will not become visible after [reloading][reloading ref] unless `reset_refresh_buttons_if_needed` is called.  
>  
> -----------------------------------------------------------------------------  

## Background  
#### `background(widget, name=None, color=None, drawable=None)`  
Creates a background element ([RelativeLayout][RelativeLayout ref])  
Available `drawable` values are: `'rounded_rect'` (default), `'rect'`, and `'oval'`.  
The default color is (0, 0, 0, 100) (semitransparent black).  

> -----------------------------------------------------------------------------  
> ### ![][note image] Note  
> The order in the element lists determines the z-index of the element.  
> Therefore, background should be the first element in the list.  
>  
> -----------------------------------------------------------------------------  

## Keyboard  
#### `keyboard(widget, layout=None)`  
Creates a keyboard (list of buttons) (EditText is not allowed in android widgets).  

`layout` is a list (rows) of lists (columns) specifying the key layout.  
Each element can either be a key (chr) or a dict specifying:  
* `label` - The button text.  
* `key` - The actual character to insert when typing (for example: label='space', key=' ').  
* `handler` - Custom handler `(textview_element)` for when the button is clicked (for example when implementing the backspace button)  
* `width`, `height` - custom sizes for special keys (like space)  
  
#### `keyboard_english`  
A default lower-case qwerty layout.  

## Updating text  
#### `updating_text(name, initial_value=None, on_refresh=None, background=None, adapter=None, initial_refresh=None, timeout=None, interval=None, last_update=None, config=None, create_hook=None, update_hook=None)`  
An alternative to [`register_widget`][register_widget ref] for creating a single text with refresh button displaying information (See [bit payoff example][bit payoff example ref])  
* `name`, `config` are passed directly to [`register_widget`][register_widget ref].  
* `background` is passed to [`background()`][background ref] as the `color` parameter.  
* `initial_refresh`, `timeout`, `interval` are passed to [`refresh_button`][refresh_button ref].  
* `on_refresh` is the operation to perform when refresh is clicked. Return `None` to indicate failure. Any other return value will be passed to `adapter`.  
* `adapter` is a function `(widget, textview_element, value)` used to transform the return value of `on_refresh` to the text displayed. If the operation failed, `adapter` will not be called. The `adapter` function can also change the text's style depending on the value (See [bit payoff example][bit payoff example ref]).  
* `initial_value` - If supplied, `adapter` will be called with `initial_value` when creating the widget. This is useless if `initial_refresh` is enabled.  
* `last_update` - If this is enabled (not False), an additional text element will be added displaying the last successful refresh datetime.  
* `create_hook` - Called after setting up the ui to allow for ui customization (See [crypto example][crypto example ref]).  
* `update_hook` - Called after refreshing the text (on_refresh + adapter) to allow for ui customization.  

## Updating list  
#### `updating_list(name, initial_values=None, on_refresh=None, background=None, adapter=None, initial_refresh=None, timeout=None, interval=None, last_update=None, config=None, create_hook=None, update_hook=None)`  
An alternative to [`register_widget`][register_widget ref] for creating a refreshable list of values (See [crypto example][crypto example ref]).  
Same as [`updating_text`][updating_text ref] except:  
* `initial_values` (instead of `initial_value`) is a list of values.  
* `on_refresh` is expected to return a list (or `None` for failure)  
* `adapter` will be called on each element in those list (`initial_values` or `on_refresh` return value) with an [`elist`][elist ref] containing a single textview (See [collection children][collection children ref]). `adapter` can modify that list.  

> -----------------------------------------------------------------------------  
> ### ![][note image] Note  
> `updating_text` and `updating_list` automatically handle [`reset_refresh_buttons_if_needed`][reset_refresh_buttons_if_needed ref].  
>  
> -----------------------------------------------------------------------------  


[timer ref]: Widgets#timers  
[update callback ref]: Widgets#update  
[weather example ref]: Examples#weather  
[reloading ref]: Widgets#update  
[RelativeLayout ref]: Element-Types-and-Methods#relativelayout-extends-view  
[note image]: note.png  
[register_widget ref]: Widgets#register_widget  
[refresh_button ref]: #refresh-button  
[background ref]: #background  
[reset_refresh_buttons_if_needed ref]: #reset_refresh_buttons_if_neededwidget-views  
[elist ref]: Widget-Module#elist-class  
[updating_text ref]: #updating-text  
[collection children ref]: Elements#collection-attributes  
[crypto example ref]: Examples#crypto  
[bit payoff example ref]: Examples#bit-payoff  
