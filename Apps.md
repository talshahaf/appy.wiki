### Overview
Apps are widgets that are hosted by the Apps tab and take up the whole screen.  
Apps are useful when the widget needs to be large or when there's no need for it to be visible on homescreen all the time.  
Any widget can be added as an app without changing any code but special behaviour as an app is recommended (icon and size considerations).  

### Notable changes  
#### `is_app` parameter to [`create`][create ref]  
The [`create`][create ref] callback passed to [`register_widget`][register_widget ref] can receive a boolean parameter `is_app` that allows generating a different layout (or other changes) depending on whether it's an app or a widget.  

#### `on_app` Callback  
[`on_app`][on_app ref] is an optional callback to [`register_widget`][register_widget ref].  
If supplied and the widget was added as an app, it will be called after [`create`][create ref] to setup the app's attributes: title and icon.  
- title (str) - Display name, if not supplied the widget name is used.  
- icon (bytes or [PIL.Image][pil image ref]) - app icon, if not supplied the default appy icon is used. The icon should be a square and relatively small (At most 128x128).  

[`on_app`][on_app ref] can return either:  
- a title (str)  
- an icon (bytes or [PIL.Image][pil image ref])  
- a tuple (title, icon)  
- a dict {'title': title, 'icon': icon}  

#### Shortcuts  
Apps can also have homescreen shortcuts for easier access.  
Shortcuts are created in the Apps screen when the app is selected (Maximized).  
The shortcut is created using the title and icon of the app (see above).  

[Widget-Control#on_app]  
[register_widget ref]: Widget-Control#register_widget  
[create ref]: Widget-Control#create  
[on_app ref]: Widget-Control#on_app  
[pil image ref]: https://pillow.readthedocs.io/en/latest/reference/Image.html#PIL.Image.Image  
