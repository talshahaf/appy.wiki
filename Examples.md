## Crypto  
[Code][crypto code ref]  
A widget that monitors crypto currencies.  
* Using a [collection][collection attributes ref] ([`ListView`][ListView ref]).  
* Using [templates][templates ref] ([`updating_list`][updating_list ref]).  
* Displaying an image from url (See [`download_resource`][download_resource ref]).  
* Using [nonlocal state][state ref].  
* Using [configurations][configuration ref].  

## Bit Payoff  
[Code][bit payoff code ref]  
Displays the profit from Bitcoin purchased in a currency of choice.  
* Using [templates][templates ref] ([`updating_text`][updating_text ref]).  

## Widget Develop  
[Code][widget develop code ref]  
A widget that downloads widgets from configured urls, for fast development cycles without using `adb`.  
* Using [`set_interval`][timer ref].  
* Using [configurations][configuration ref].  
* Using [`on_config`][on_config ref].  

## RSS  
[Code][rss code ref]  
A simple RSS viewer.  
* Using a [collection][collection attributes ref] ([`AdapterViewFlipper`][AdapterViewFlipper ref]).  
* Using [`refresh_button`][refresh_button ref].  
* Displaying an image from url (See [`download_resource`][download_resource ref]).  
* Using [`on_settings_action` callback][on_settings_action ref].  
* Using [`set_settings_action_text`][set_settings_action_text ref].  

## Weather  
[Code][weather code ref]  
Nobody ever mentions the weather.  
* Using [`request_permissions`][request_permissions ref].  
* Using [`AttributeFunction`][AttributeFunction ref].  
* Using [`reset_refresh_buttons_if_needed`][reset_refresh_buttons_if_needed ref].  
* Using [`on_config`][on_config ref].  
* Using [`textSize='auto'`][auto text size ref].  

## Countdown  
[Code][countdown code ref]  
Counting down to some timepoint.  
* Using [`Chronometer`][chronometer ref].  
* Using [`on_config`][on_config ref].  

## Tasklist  
[Code][tasklist code ref]  
A simple task list widget.  
* Using [`request_config_change`][request_config_change ref].  
* Using [`on_config`][on_config ref].  
* Using [`Widget.by_name`][Widget.by_name ref].  
* Using [nonlocal state][state ref].  

## Recurrent  
[Code][recurrent code ref]  
Recurrent task tracker.  
* Using [`set_absolute_timer`][timer ref].  
* Using [`show_dialog`][show_dialog ref].  
* Using [`simple_notification`][simple_notification ref].  
* Using [`cancel_notification`][cancel_notification ref].  

## Stocklist  
[Code][stocklist code ref]  
Display a list of stock information.  
* Using [coroutine callbacks][async callbacks ref].  
* Using concurrent requests (requests_futures).  
* Using complicated [layout attributes][layout attributes ref] to make responsive layout.  
* Using [attribute functions][AttributeFunction ref] and [Vars][var ref].  
* Using [`grid_of`][grid_of ref].  
* Using [text shadows][shadow attributes ref].  

## Sharing  
[Code][sharing code ref]  
An example of displaying an image shared from another app.  
* Using [`on_share`][on_share ref].  
* Using [`widgets.file_uri`][file_uri ref].  

## Pilling  
[Code][pilling code ref]  
A widget that uses the PIL python library to display an image.  
* Using [`AttributeFunction`][AttributeFunction ref].  
* Using [`PIL`][pil ref].  
* Using [`cache_dir`][cache_dir ref].  
* Using [`widgets.file_uri`][file_uri ref].  

## Plotting  
[Code][plotting code ref]  
A widget that uses matplotlib and numpy to display graphs.  
* Using [`matplotlib`][matplotlib ref].  
* Using [`AttributeFunction`][AttributeFunction ref].  
* Using [`cache_dir`][cache_dir ref].  
* Using [`widgets.file_uri`][file_uri ref].  

## Pong  
[Code][pong code ref]  
An example widget for communicating with html and notifications.  
* Registering a [BroadcastReceiver][java android ref].  
* Using [`request_permissions`][request_permissions ref].  
* Calling [java methods][java method ref].  
* Using [`cache_dir`][cache_dir ref].  
* Using [`widgets.file_uri`][file_uri ref].  
* Using [`Widget.by_id`][Widget.by_id ref].  
* Using [`__del__`][__del__ ref].  
* Using [`post`][post ref].  
* Using [`simple_notification`][simple_notification ref].  
* Using [`cancel_notification`][cancel_notification ref].  

## User Present  
[Code][user present code ref]  
Counting user present intents.  
* Registering a [BroadcastReceiver][java android ref].  
* Using [`__del__`][__del__ ref].  
* Using [`post`][post ref].  
* Using [`Widget.by_name`][Widget.by_name ref].  
* Using [nonlocal state][state ref].  


[callback ref]: Elements#callbacks  
[layout attributes ref]: Elements#position-and-size  
[inverted layout attributes ref]: Elements#inverted-attributes  
[collection attributes ref]: Elements#collection-attributes  
[ListView ref]: Element-Types-and-Methods#listview-extends-view  
[updating_list ref]: Templates#updating-list  
[download_resource ref]: Widgets-Module#download_resourceurl  
[cache_dir ref]: Widgets-Module#cache_dir  
[state ref]: State-and-Configuration#state  
[configuration ref]: State-and-Configuration#configurations  
[timer ref]: Widget-Control#timers  
[updating_text ref]: Templates#updating-text  
[AdapterViewFlipper ref]: Element-Types-and-Methods#adapterviewflipper-extends-view  
[Chronometer ref]: Element-Types-and-Methods#chronometer-extends-textview  
[refresh_button ref]: Templates#refresh-button  
[background ref]: Widgets-Module#backgroundnamenone-colornone-drawablenone  
[request_permissions ref]: Widgets-Module#request_permissionspermissions-timeoutnone  
[request_config_change ref]: Widgets-Module#request_config_changeconfig-timeoutnone  
[async callbacks ref]: Elements#async-callbacks  
[AttributeFunction ref]: Elements#attribute-functions  
[var ref]: Elements#attribute-variables  
[grid_of ref]: Templates#auto-grid-placement  
[shadow attributes ref]: Elements#shadow  
[auto text size ref]: Elements#auto-text-size  
[reset_refresh_buttons_if_needed ref]: Templates#reset_refresh_buttons_if_neededwidget-views  
[java android ref]: Java-Interface#android  
[__del__ ref]: Widget-Control#unloading  
[post ref]: Widget-Control#post  
[Widget.by_name ref]: Widgets-Module#creating-widget-instances  
[Widget.by_id ref]: Widgets-Module#creating-widget-instances  
[templates ref]: Templates  
[java method ref]: Java-Interface#fields-and-methods  
[on_config ref]: Widget-Control#on_config  
[on_share ref]: Widget-Control#on_share  
[file_uri ref]: Widgets-Module#file_uripath  
[show_dialog ref]: Widgets-Module#show_dialogtitle-text-buttonsyes-no-edittexts-tupledialogedittext---dialogedittext--tuple-icon_resnone-timeoutnone  
[simple_notification ref]: Widgets-Module#simple_notificationtitle-content-channel_name-channel_description-iconnone-clicknone-notification_idnone-build_hooknone  
[cancel_notification ref]: Widgets-Module#cancel_notificationnotification_id  
[set_settings_action_text ref]: Widgets-Module#misc  
[on_settings_action ref]: Widget-Control#on_settings_action  
[pil ref]: https://pillow.readthedocs.io/en/stable/
[matplotlib ref]: https://matplotlib.org/stable/users/index
[crypto code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/crypto.py
[bit payoff code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/bitpayoff.py
[widget develop code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/widget_develop.py
[rss code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/rss.py
[weather code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/weather.py
[countdown code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/countdown.py
[tasklist code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/tasklist.py
[recurrent code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/recurrent.py
[stocklist code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/stocklist.py
[sharing code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/sharing.py
[pilling code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/pilling.py
[plotting code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/plotting.py
[pong code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/pong.py
[user present code ref]: https://github.com/talshahaf/appy/blob/master/app/src/main/python/examples/userpresent.py
