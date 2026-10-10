The `template` module provides commonly used widget components.  

## Refresh Button  
#### `RefreshButton(click, name=None, size=None, initial_refresh=None, widget=None, timeout=None, interval=None, **button_attributes)`  
A button element that handles updating information.  
When clicked, it fires an operation and becomes invisible until the operation is done.  
Also supports scheduling future updates using a [timeout timer][timer ref] or an [interval timer][timer ref].  
If `initial_refresh`, update will also occur when the button is created. `widget` argument must be supplied if `initial_refresh` is on.  
`**button_attributes` are passed directly to the underlying [Button][button ref].  

#### refresh_button_update_func(widget, views)  
Makes all refresh buttons with errors visible.  
This is meant to be called in the widget's [update callback][update callback ref] to recover after a widget refresh errors.  
`refresh_button_update_func` can be used as *the* [update callback][update callback ref] (See [weather example][weather example ref]).  

> [!IMPORTANT]  
> If an error occurs during the update operation, the refresh button will not become visible after [reloading][reloading ref] unless `refresh_button_update_func` is called.  

## Editable  
#### `Editable(title='', hint='', options=list[str] | None = None, emptytext='_', dialog_format_hook=None, result_format_hook=None, state_name=None, widget=None, presets: list[EditablePreset] | None = None, **kwargs)`  
A [TextView][textview ref] element that opens a dialog on click that enables editing its text.  
`title` and `hint` are the same as in [`show_dialog`][show_dialog ref].  
If `options` is set, the dialog only allows choosing from these options.  
Since an empty element is impossible to click on, use `emptytext` to specify what should be displayed when the user inputs an empty value. `emptytext` should be a value that is not a valid input as it is considered to be `''`.  
If `state_name` is supplied a [state][state ref] variable is automatically updated, similar to `AutoSwitch` and `AutoCheckBox` below. Note that `widget` also must be supplied if `state_name` is used.  
If `presets` is set, more buttons will appear in the dialog for selecting preset values. `EditablePreset.preset_cb` will be called when the preset is selected and is expected to return the preset value.  
`**kwargs` can contain any keyword argument that can be passed to [TextView][textview ref].  

#### `dialog_format_hook(text, widget)`  
Called before the dialog is launched with the current editable value as `text`, expected to return the value of the editable textbox in the dialog.  
If `None` is returned, the dialog will not be launched.  
An example usage for this is to display a number with a percent sign but stripping it before a dialog is launched so that only the number is editable.  

#### `result_format_hook(text, widget)`  
Called after the dialog is launched with the value entered in the dialog as `text`, expected to return the value that will be displayed.  
If `None` is returned, the previous value is used.  
An example usage for this is to add a percent sign to the displayed text after the user entered a number in the dialog.  

## AutoSwitch and AutoCheckBox  
#### `AutoSwitch(widget, state_name, checked_hook=None, initial_state=False, **kwargs)`  
#### `AutoCheckBox(widget, state_name, checked_hook=None, initial_state=False, **kwargs)`  
Provides a wrapper to [Switch][switch ref] or [CheckBox][checkbox ref] that updates a [state][state ref] variable automatically when checked.  
`checked_hook` will be called when the element is checked or unchecked but before the state variable is updated to allow a [scope][scopes ref] change.  
`**kwargs` can be any keyword arguments that can be passed to [Switch][switch ref] or [CheckBox][checkbox ref], respectively.  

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
#### `updating_text(name, initial_value=None, on_refresh=None, background=True, adapter=None, initial_refresh=None, timeout=None, interval=None, last_update=True, direction='left', config=None, config_description=None, create_hook=None, update_hook=None, config_change_hook=None, on_share=None, on_app=None, settings_action_hook=None, debug=None)`  
An alternative to [`register_widget`][register_widget ref] for creating a single text with refresh button displaying information (See [bit payoff example][bit payoff example ref])  
* `name`, `config`, `config_description`, `on_share`, `on_app` are passed directly to [`register_widget`][register_widget ref].  
* `background` can be a `bool` or a `dict`, a `bool` means whether a background is added and a `dict` will be passed as parameters to [`background()`][background ref].  
* `initial_refresh`, `timeout`, `interval` are passed to [`refresh_button`][refresh_button ref].  
* `on_refresh` is the operation to perform when refresh is clicked. Return `None` to indicate failure. Any other return value will be passed to `adapter`.  
* `adapter` is a function `(widget, textview_element, value)` used to transform the return value of `on_refresh` to the text displayed. If the operation failed, `adapter` will not be called. The `adapter` function can also change the text's style depending on the value (See [bit payoff example][bit payoff example ref]).  
* `initial_value` - If supplied, `adapter` will be called with `initial_value` when creating the widget. This is useless if `initial_refresh` is enabled.  
* `last_update` - If this is enabled, an additional text element will be added displaying the last successful refresh datetime.  
* `direction` - Can be either `'left'` or `'right'`. Determines where the [refresh button][refresh_button ref] is placed.  
* `create_hook` - Called after setting up the ui to allow for ui customization (See [crypto example][crypto example ref]).  
* `update_hook` - Called after refreshing the text (on_refresh + adapter) to allow for ui customization.  
* `config_change_hook` - Called when the widget's configuration is changed (same as the `on_config` argument to [`register_widget`][register_widget ref]). Unless this function returns `True`, configuration change also triggers a refresh.  
* `settings_action_hook` - Called when the widget's custom action is selected from it's config menu (same as the `on_settings_action` argument to [`register_widget`][register_widget ref]). Unless this function returns `True`, the custom action also triggers a refresh.  

## Updating list  
#### `updating_list(name, initial_values=None, on_refresh=None, background=True, adapter=None, initial_refresh=None, timeout=None, interval=None, last_update=True, direction='right', config=None, config_description=None, create_hook=None, update_hook=None, config_change_hook=None, on_share=None, on_app=None, settings_action_hook=None, debug=None)`  
An alternative to [`register_widget`][register_widget ref] for creating a refreshable list of values (See [crypto example][crypto example ref]).  
Same as [`updating_text`][updating_text ref] except:  
* `initial_values` (instead of `initial_value`) is a list of values.  
* `on_refresh` is expected to return a list (or `None` for failure)  
* `adapter` will be called on each element in that list (`initial_values` or `on_refresh` return value) with an [`elist`][elist ref] containing a single textview (See [collection children][collection children ref]). `adapter` can modify that list to customize list items.  

> [!NOTE]  
> `updating_text` and `updating_list` automatically handle [`reset_refresh_buttons_if_needed`][reset_refresh_buttons_if_needed ref].  

## Auto grid placement  
#### `grid_of(elements, orientation='horizontal', alignment='center', padding_top=0, padding_left=0, padding_right=0, padding_bottom=0, min_element_width=None, max_element_width=None, min_element_height=None, max_element_height=None, **grid_attributes)`  
Place `elements` in a responsive grid, see [stocklist example][stocklist example ref].  
returns a list of elements containing `elements` and additional [vars][Var ref].  
> [!IMPORTANT]  
> The return value of this function must be added to the widget's element list.  

Elements are placed in horizontal/vertical rows that fits the grid size.  
All rows except for the last one contain the same number of elements.  
`orientation` can be 'horizontal' or 'vertical'.  
`alignment` can be 'start', 'end', 'center', 'left', 'right', 'top', 'bottom'.  
`padding_*` affects the padding of each element, can be a [layout attribute][layout attributes ref].  
`min_element_*` and `max_element_*` affects the element size excluding padding.  
`**grid_attributes` are the layout attributes of the grid. By default, the grid covers the whole widget.  

[timer ref]: Widget-Control#timers  
[update callback ref]: Widget-Control#update  
[weather example ref]: Examples#weather  
[reloading ref]: Widget-Control#update  
[register_widget ref]: Widget-Control#register_widget  
[refresh_button ref]: #refresh-button  
[background ref]: Widgets-Module#backgroundnamenone-colornone-drawablenone  
[reset_refresh_buttons_if_needed ref]: #reset_refresh_buttons_if_neededwidget-views  
[elist ref]: Widgets-Module#elist-class  
[updating_text ref]: #updating-text  
[collection children ref]: Elements#collection-attributes  
[crypto example ref]: Examples#crypto  
[bit payoff example ref]: Examples#bit-payoff  
[stocklist example ref]: Examples#stocklist  
[Var ref]: Elements#attribute-variables
[layout attributes ref]: Elements#position-and-size  
[textview ref]: Element-Types-and-Methods#textview-extends-view  
[button ref]: Element-Types-and-Methods#button-extends-textview 
[show_dialog ref]: Widgets-Module#show_dialog  
[switch ref]: Element-Types-and-Methods#switch-extends-textview  
[checkbox ref]: Element-Types-and-Methods#checkbox-extends-textview  
[state ref]: State-and-Configuration#state  
[scopes ref]: State-and-Configuration#state  
