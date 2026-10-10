## Overview

With Appy you can create widgets in python. Giving you the power to make small utilities for your homescreen with ease.  

## Installation  

1. Install apk from [releases][releases ref].  
2. Wait for the initialization to complete (See [initialization indicator][indicator ref]) or follow the initialization process in [Logcat][logcat tab ref].  

## Quickstart  
Import some [examples][examples ref] or follow the tutorial below to make your first widget!  

## First Widget  

In this tutorial we will create a simple counter widget.   

First, we import.  
```py  
from appy import widgets  
from appy import register_widget  
```  
  
We create new widgets using [`register_widget`][register_widget ref], which should be called at the end of the script file, in global scope.  
`register_widget` has two required arguments:  
* `name`: `str`. must be unique among imported widgets.  
* `create`: `callable`. called when the widget is created with the `widget` argument. This function should return a list of views that the widget is composed of.  

We also add the keyword argument `debug=True` to [iterate quicker][register_widget debug ref].  


```py
from appy import widgets
from appy import register_widget

def create(widget):
    return []

register_widget('counter', create, debug=True)

```  
    
Next, we'll add a [`TextView`][TextView ref] which would display our count and a [`Button`][Button ref] to increment it.  
  
```py  
from appy import widgets  
from appy import register_widget  
  
def create(widget):  
    text = widgets.TextView(name='counter_text')  
    btn = widgets.Button(name='counter_btn')  
    return [text, btn]  
    
register_widget('counter', create, debug=True)  
  
```  
  
Naming our elements is optional, but will help us later when we'll want to change the text according to the count.  
  
Now, we want to have the text and the button in the center, with the text on top.  
So we set both text.bottom and btn.top to the vertical center with some padding.  
Note that top is measured from the top, so adding a positive constant would make it go **down**.  
Similarly, bottom is measured from the bottom, so adding a positive constant would make it go **up**.  
  
More about layout and positioning [here][layout ref].  
  
We also set the text, text size, color and [button style][button style ref].  
  
```py  
from appy import widgets  
from appy import register_widget  
  
def create(widget):  
    text = widgets.TextView(name='counter_text')  
    btn = widgets.Button(name='counter_btn')  
    
    text.text = 'Text'  
    text.textSize = 40  
    text.textColor = widgets.color(r=255, g=255, b=255)  
   
    text.bottom = widget.vcenter + 5  
    text.hcenter = widget.hcenter  
   
    btn.text = '+'  
    btn.style = 'outline_primary_lg'  
    btn.hcenter = widget.hcenter  
    btn.top = widget.vcenter + 5  
    return [text, btn]  
    
register_widget('counter', create, debug=True)  
  
```  
  
The next thing we're going to add is the [`click`][click ref] callback which is called with the `views` argument.  
Through `views`, we can access our TextView by name and change its text.  
  
```py  
from appy import widgets  
from appy import register_widget  
  
def click(widget, views):  
    pass  
  
def create(widget):  
    text = widgets.TextView(name='counter_text')  
    btn = widgets.Button(name='counter_btn')  
    btn.click = click  
    
    text.text = 'Text'  
    text.textSize = 40  
    text.textColor = widgets.color(r=255, g=255, b=255)  
    
    text.bottom = widget.vcenter + 5  
    text.hcenter = widget.hcenter  
    
    btn.text = '+'  
    btn.style = 'outline_primary_lg'  
    btn.hcenter = widget.hcenter  
    btn.top = widget.vcenter + 5  
    return [text, btn]  
    
register_widget('counter', create, debug=True)  
  
```  
  
Finally, we'll add the actual counting logic using [state][state ref] to remember our count.  
  
```py  
from appy import widgets  
from appy import register_widget  
  
def click(widget, views):  
    widget.state.counter += 1  
    views['counter_text'].text = str(widget.state.counter)  
  
def create(widget):  
    widget.state.counter = 0  
    
    text = widgets.TextView(name='counter_text')  
    text.text = str(widget.state.counter)  
    text.textSize = 40  
    text.textColor = widgets.color(r=255, g=255, b=255)  
    
    btn = widgets.Button(name='counter_btn')  
    btn.click = click  
    
    text.bottom = widget.vcenter + 5  
    text.hcenter = widget.hcenter  
    
    btn.text = '+'  
    btn.style = 'outline_primary_lg'  
    btn.hcenter = widget.hcenter  
    btn.top = widget.vcenter + 5  
    return [text, btn]  
    
register_widget('counter', create, debug=True)  
  
```  
  
We can also collapse all element attribute setting to the constructor if we like. (We can also remove `name` from button as we didn't end up using that)  
Now that we're done, we can drop `debug=True`.  
Here is the full code:  
  
```py  
from appy import widgets  
from appy import register_widget  
  
def click(widget, views):  
    widget.state.counter += 1  
    views['counter_text'].text = str(widget.state.counter)  
  
def create(widget):  
    widget.state.counter = 0  
    
    text = widgets.TextView(name='counter_text',  
                            text=str(widget.state.counter),  
                            textSize=40,  
                            textColor=widgets.color(r=255, g=255, b=255),  
                            bottom=widget.vcenter + 5,  
                            hcenter=widget.hcenter)  
  
    btn = widgets.Button(click=click,  
                         text='+',  
                         style='outline_primary_lg',  
                         hcenter=widget.hcenter,  
                         top=widget.vcenter + 5)  
  
    return [text, btn]  
    
register_widget('counter', create)  
  
```  
  
Save that to a file and put it on your device somehow.  
usb transfer, adb push, browser download would all work provided Appy has access to the file.  
You can also use [widget_develop.py][widget_develop example ref] for continuous development.  

> [!TIP]  
> It would be best to put it on Android/media/com.appy.widgets/ dir to ensure Appy has access to the file.  
  
Go to [Files tab][files tab ref] on the app, select the file, create a new appy widget on your homescreen and select `counter`.  
  
Next, look at the [examples][examples ref] page for more advanced usage.  

[register_widget ref]: Widget-Control#register_widget  
[register_widget debug ref]: Widget-Control#debug  
[TextView ref]: Element-Types-and-Methods#textview-extends-view  
[Button ref]: Element-Types-and-Methods#button-extends-textview  
[layout ref]: Elements#position-and-size  
[button style ref]: Elements#style  
[click ref]: Elements#basic-attributes  
[state ref]: State-and-Configuration#state  
[widget_develop example ref]: Examples#widget-develop  
[files tab ref]: Main-App#files-tab  
[examples ref]: Examples  
[releases ref]: https://github.com/talshahaf/appy/releases  
[indicator ref]: Main-App#indicator  
[logcat tab ref]: Main-App#logcat-tab  
[files tab ref]: Main-App#files-tab  
[settings tab ref]: Main-App#settings-tab  
