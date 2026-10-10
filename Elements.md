Every widget is composed of elements.  

## Available Elements  
Available non-collection elements are:  
* [ImageView][ImageView ref]  
* [ImageButton][ImageButton ref]  
* [TextView][TextView ref]  
* [Button][Button ref]  
* [CheckBox][CheckBox ref]  
* [Switch][Switch ref]  
* [Chronometer][Chronometer ref]  
* [TextClock][TextClock ref]  
* [ProgressBar][ProgressBar ref]  
* [AnalogClock][AnalogClock ref]  
* [RelativeLayout][RelativeLayout ref]  

Collections are elements which display their children in various ways.  
Available collections are:  
* [GridView][GridView ref]  
* [AdapterViewFlipper][AdapterViewFlipper ref]  
* [StackView][StackView ref]  
* [ListView][ListView ref]  

## Attributes  
### Basic Attributes  
All elements have these basic attributes:  
* `id` - (read-only) used to differentiate elements. Use [`elist.find_id`][elist find_id ref] to search for elements by `id`. An element's `id` is always unique.  
* `name` - optional attribute given to elements. Use [`elist.find_name`][elist find_name ref] and [`elist.__getitem__`][elist getitem ref] to search by name.  
* `tag` - general purpose `AttrDict`. Must be picklable.  
* `type` - (read-only) the element's type as a string.  
* `click` - set [callback (callable or tuple)][callback ref] accepting `(widget, views, view)` to be called when the element is clicked.  
* `update(**kwargs)` - set multiple attributes at the same time.  

And [layout attributes][layout attributes ref]  

```py  
from appy.widgets import register_widget, Button  

def onclick(widget, views):  
    # searching views by name (__getitem__)  
    btn = views['btn']  
    # using tag dict to store click count  
    btn.tag.counter += 1  
    # update text to the current click count  
    btn.text = str(btn.tag.counter)  
  
def create(widget):  
    btn = Button()  
    btn.name = 'btn'  
    btn.tag.counter = 0  
    btn.text = '0'  
    # setting click callback  
    btn.click = onclick  
    return [btn]  
  
register_widget('click counter', create)  
```  

Additionally, each element has [specific attributes][methods ref].  

### Collection Attributes  
All collection elements have these attributes:  
* `children` - a list of elists. Each elist is a child.  
* `itemclick` - set [callback (callable or tuple)][callback ref] accepting `(widget, views, collection, position, view)` to be called when a child is clicked. Note that button children will not always trigger an itemclick event.  

The `itemclick` callback can return True to indicate the event has been handled. Otherwise, a `click` event will be generated for the specific element clicked.  

> [!TIP]  
> `itemclick` can usually be replaced with click with captures (tuple).  

```py  
from appy.widgets import register_widget, TextView, ListView  

# we don't have to accept all arguments (collection, view)  
def itemclick(widget, views, position):  
    print(f'{position} was clicked')  
    # returning None will cause click callbacks to be called. (there aren't any here)  
  
def create(widget):  
    lst = ListView(top=30, children=[TextView() for i in range(5)])  
    lst.itemclick = itemclick  
    return [lst]  

register_widget('collections', create)  
```  

Or alternatively, without using `itemclick`:  

```py  
from appy.widgets import register_widget, TextView, ListView  

# we don't have to accept all arguments (view)  
def click(widget, views, position):  
    print(f'{position} was clicked')  
  
def create(widget):  
    lst = ListView(top=30)  
    lst.children = [TextView(name='txt', click=(click, dict(position=i))) for i in range(5)]  
    return [lst]  

register_widget('collections2', create)  
```  

> [!NOTE]  
> Collection `children` attribute is a list of lists, to allow for multiple elements per child.  
> Therefore, one dimensional lists are automatically adapted, and accessing a child by index will return an [`elist`][elist ref]:  
> ```py  
> # Using lst from the previous code box  
> # child is a list of elements  
> child = lst.children[3]  
> # using the name attribute we set in the example above  
> txt = child['txt']  
> ```  

> [!NOTE]  
> Collection children can reference their parent [layout attributes][layout attributes ref] using [widget attributes][widget attributes ref].  


> [!IMPORTANT]  
> All attributes are saved only upon successful return from the current callback (without raising an exception).  
> If you want to save data immediately, use [`state`][state ref].  

## Callbacks  
All callbacks are called using [`call_general_function`][call_general_function ref] which accepts a callable object or a tuple (pair).  
If a tuple is passed, the first element is the callable object and the second element is a `dict` of captures which will be passed to the callable when it is called (if it chooses to accept them).  
The tuple must be picklable.  

### Async callbacks  
If the callable object is a [coroutine][async def ref], it is automatically handled depending on whether the caller is a coroutine itself or not.  
This allows passing of async functions to every function with callbacks such as [`register_widget`][register_widget ref], [`post`][post ref] and [timer functions][timers ref].  
If you need to disable this behaviour, use [`call_general_function_no_async_run`][call_general_function_no_async_run ref].  

```py  
from appy.widgets import register_widget  

# only b is passed to create  
def create(widget, b):  
    print(b) # prints 2  
    return [] # empty widget  
  
# all captures are passed  
def update(widget, views, **kwargs):  
    print(kwargs) # prints {'c': 3, 'd': 4}  

register_widget('callbacks', (create, dict(a=1, b=2)), (update, dict(c=3, d=4)))  
```  

## Position and size  
Each element's position and size are determined using its layout attributes.  
Each layout attribute is some function of other layout attributes (any element's layout attribute).  
Available layout attributes are:  
* `width`  
* `height`  
* `top`  
* `bottom`  
* `left`  
* `right`  
* `vcenter` (vertical)  
* `hcenter` (horizontal)  
* `center` (getting and setting as a pair: (horizontal, vertical))  

#### Widget attributes  
The [`Widget`][widget class ref] class (`widget` callback parameter) also has layout attributes representing the entire widget or the parent container if used by a collection child.  
If no `widget` is available a global equivalent [parentattributes][parentattributes ref] can be used.  

For example:  
```py  
from appy.widgets import Button, register_widget  

def create(widget):  
    btn1 = Button(text='1')  
    btn2 = Button(text='2')  
    # two buttons centered horizontally  
    btn1.hcenter = widget.hcenter  
    btn2.hcenter = widget.hcenter  
    btn1.top = 30  
    # btn2 is 30px below btn1 (top + height)  
    btn2.top = btn1.top + btn1.height + 30  
    return [btn1, btn2]  

register_widget('layout attributes', create)  
```  

![layout attributes][layout attributes 1 example image]  

Arbitrary attribute computation is allowed (see [attribute functions][attribute functions ref] below):  
```py  
btn1 = Button(text='1')  
btn2 = Button(text='2')  
btn3 = Button(text='3')  
  
btn1.top = widget.height / 5  
btn2.top = 30 - btn1.height * 3 + widget.width / 4 + 15  
btn3.top = (btn1.width + 5).if_(widget.width / btn2.width > 5).else_(btn1.width.ceil() + btn1.width % 16)
```  

### Inverted Attributes  
Because `element.top + element.height` is long and ugly, we might be tempted to do the following:  
```py  
...  

btn1 = Button(text='1')  
btn2 = Button(text='2')  

btn1.top = 30  
btn2.top = btn1.bottom + 30  

...  
```  

Which results in:  
![inverted attributes wrong][inverted attributes wrong image]  

The problem here is that `btn1.bottom` is the distance from the bottom of `btn1` to the bottom of the widget and `btn2.top` is the distance from the top of btn2 from the top of the widget.  
To solve this every layout attribute has an inverted counterpart prefixed with 'i'.  
For example: `btn1.ibottom` is the distance from the top of the widget to the bottom of `btn1` (as opposed to `btn1.bottom`, which is the distance from the bottom of the widget to the bottom of `btn1`).  
Referencing this in `btn2.top` gives us exactly what we wanted above.  
```py  
...  

btn1 = Button(text='1')  
btn2 = Button(text='2')  

btn1.top = 30  
btn2.top = btn1.ibottom + 30  

...  
```  

![inverted attributes][inverted attributes right marked image]  
#### ͏
> [!IMPORTANT]  
> Inverted attributes should be used only when referencing opposite attributes (left-right, top-bottom),  
> i.e.  
>  ```py  
>   btn2.bottom = btn1.itop  
>   btn2.top = btn1.ibottom  
>   btn2.bottom = btn1.bottom  
>  ```  
> are probably 'what you meant to do'.  

`vcenter` and `hcenter` are defined from the top and left sides respectively:  
```py  
from appy.widgets import Button, register_widget  

def create(widget):  
    btn1 = Button(text='1')  
    btn2 = Button(text='2')  
    # two buttons centered horizontally  
    btn1.hcenter = widget.hcenter  
    btn2.hcenter = widget.hcenter  
    # center around the vertical center without overlapping  
    btn1.bottom = widget.vcenter  
    btn2.top = widget.vcenter  
    return [btn1, btn2]  

register_widget('inverted layout attributes', create)  
```  
![layout attributes example 2][layout attributes 2 example image]  

### Units  
All layout attribute values and various others (such as textSize and lineHeight) can include units:  
```py  
Button(text='1', textSize='10pt', top='5dp')  
```  

Supported units are:  
* `dp` or 'dip' - Density independent pixels  
* `sp` - Scale independent pixels  
* `in` - Inches  
* `mm` - Millimeters  
* `px` - Pixels  

If no unit is provided, `px` is used.  

#### Widget scaled units  
All units can be prepended with `w` to get scaled according to the widget's dimensions.  
This is useful in widgets that can also be apps.  

```py  
Button(text='2', textSize='10wpt', top='5wdp')  
```  

### Attribute functions  
Multiple attribute functions are available:  
* `AttributeValue.min(attributes...)`  
* `AttributeValue.max(attributes...)`  
* `attr.floor()`  
* `attr.ceil()`  
* `true_value.if_(cond).else_(false_value)`  

```py  
from appy.widgets import ImageView, register_widget, AttributeValue  

def create(widget):  
    image = ImageView()  
    # maintain aspect ratio  
    image.adjustViewBounds = True  
    # image width will be half the width of the widget but not wider than 400 pixels.  
    image.width = AttributeValue.min(400, widget.width / 2)  
    return [image]  
  
register_widget('attribute functions example', create)  
```  

### Attribute Variables  
By default, attribute calculations are done from scratch for every element attribute, which could be slow.  
Attribute variables (`Var`) are invisible layout elements that save intermediate results that can be referenced:  

```py  
from appy.widgets import Button, register_widget, AttributeValue, Var  

# This will work, but will recalculate num_visible for every button  
def create_novar(widget):  
    btns = [Button(text=f'btn{i}', vcenter=widget.vcenter) for i in range(10)]  
    
    # calculate how many fit on screen  
    num_visible = widget.width / btns[0].width  
    
    for i, btn in enumerate(btns):  
        # arrange them side by side moving invisible ones out of range  
        btn.left = (i * btns[0].width).if_(i < num_visible).else_(widget.width)  
    
    return btns  
    
# num_visible will be calculated once.  
def create_withvar(widget):  
    btns = [Button(text=f'btn{i}', vcenter=widget.vcenter) for i in range(10)]  
    
    # calculate how many fit on screen  
    num_visible = Var(widget.width / btns[0].width)  
    
    for i, btn in enumerate(btns):  
        # arrange them side by side moving invisible ones out of range  
        btn.left = (i * btns[0].width).if_(i < num_visible).else_(widget.width)  
    
    # Remember to include variables in the element list so they can be referenced.  
    return [*btns, num_visible]  

register_widget('attribute variables example', create_withvar)  
```  

> [!IMPORTANT]  
> Variables are layout elements, so they need to be included in the element list in order to be referenced.  

### Debugging attribute calculation  
Attributes computation trees can get very complicated.  
Adding `.debug(name)` to the attribute will cause its calculated value to be printed to logcat during computation.  
```py  
...  
  
image.width = AttributeValue.min(400, widget.width / 2).debug('image width')  
  
...  
```  
Will print `Debug attribute (name: null, id: ..., attr: WIDTH): image width = 400.0` to logcat.  

#### ͏
> [!WARNING]  
> `debug` only works on the final element attribute, so calling it on an intermediate attribute will do nothing:  
> ```py  
>  # this will not print anything  
>  image.width = AttributeValue.min(400, widget.width.debug('widget width') / 2) + 15  
> ```

> [!NOTE]  
> `hcenter`, `vcenter` and `center` are composite attributes and therefore `debug`ing them would print them as `LEFT` and `TOP`.  
> Using an indicative name is recommended.  

### Style  
Styling of `Button` and `ImageButton` is available using the `style` attribute.  
The button styles were inspired by [bootstrap][bootstrap ref].  
Available button styles are:  
* `{name}`  
* `outline_{name}`  
* `{name}_sml`  
* `outline_{name}_sml`  
* `{name}_lg`  
* `outline_{name}_lg`  


* `{name}_oval`  
* `outline_{name}_oval`  
* `{name}_oval_sml`  
* `outline_{name}_oval_sml`  
* `{name}_oval_lg`  
* `outline_{name}_oval_lg`  
  
Where `{name}` can be:  
* `primary`  
* `secondary`  
* `success`  
* `danger`  
* `warning`  
* `info`  
* `light`  
* `dark`  

Available styles:  
[![](styles.png)](styles.png)  

### Alignment  
The `alignment` attribute controls the text alignment (see [gravity][gravity ref]).  
Available alignments are:  
* `top`, `top_left`, `top_center`, `top_right`, `top_start`, `top_end`  
* `left`, `start`, `right`, `end`  
* `center`, `center_horizontal`, `center_vertical`, `center_left`, `center_start`, `center_right`, `center_end`  
* `bottom`, `bottom_left`, `bottom_center`, `bottom_right`, `bottom_start`, `bottom_end`  

### Auto Text Size  
`autoTextSize=True` or `textSize='auto'` can be used to auto change the text size to fill its dimensions.  
> [!IMPORTANT]  
> In order to properly use this option both width and height must be properly defined explicitly or implicitly (using left+right/top+bottom respectively).  

### Tint and background  
* `tint(int)` - 0xAARRGGBB (you can use [widgets.color][widgets.color ref])  
* `backgroundTint(int)` - 0xAARRGGBB (you can use [widgets.color][widgets.color ref])  

### Shadow  
Adds a limited shadow effect to text (see [shadow attributes][shadow ref]).  
* `shadowPosition('center'|'left'|'right')`  
* `shadowColor('black'|'white')`  
* `shadowRadius('small'|'medium'|'large')`  

Background can be any [saved image][download_resource ref] or resource.  
For convenience, the following shapes are available:  
* `rounded_rect`  
* `rect`  
* `oval`  

Color can be added using `backgroundTint`.  
Use [RelativeLayout][RelativeLayout ref] with background to create shape elements.  

```py  
    image = ImageView()  
    # refresh icon in a rounded rect background  
    image.imageResource = java.clazz.appy.R.drawable().ic_action_refresh  
    image.backgroundResource = java.clazz.appy.R.drawable().rounded_rect  
  
    # since tint uses a color filter, a tint color with alpha is not the same as setting the alpha.  
    image.tint = widgets.color(r=255, a=128)  
    # the image itself is half visible  
    image.alpha = 128  
  
    # faint yellow background  
    image.backgroundTint = widgets.color(r=255, g=255, a=50)  
```  
  
[elist ref]: Widgets-Module#elist-class  
[elist find_id ref]: Widgets-Module#elist-class  
[elist find_name ref]: Widgets-Module#elist-class  
[elist getitem ref]: Widgets-Module#elist-class  
[callback ref]: #callbacks  
[call_general_function ref]: Widgets-Module#call_general_functionfunc-kwargs  
[async def ref]: https://docs.python.org/3/library/asyncio-task.html  
[register_widget ref]: Widget-Control#register_widget  
[timers ref]: Widget-Control#timers  
[post ref]: Widget-Control#post  
[call_general_function_no_async_run ref]: Widgets-Module#call_general_function_no_async_runfunc-kwargs  
[widget class ref]: Widgets-Module#widget-class  
[layout attributes 1 example image]: layout_attributes1.png  
[inverted attributes right marked image]: inverted_right_marked.png  
[inverted attributes wrong image]: inverted_wrong.png  
[layout attributes 2 example image]: layout_attributes2.png  
[state ref]: State-and-Configuration#state  
[bootstrap ref]: https://getbootstrap.com/docs/4.0/components/buttons/  
[download_resource ref]: Widgets-Module#download_resourceurl  
[widgets.color ref]: Widgets-Module#colorr0-g0-b0-a255-or-colorname-a255  
[ImageView ref]: Element-Types-and-Methods#imageview-extends-view  
[ImageButton ref]: Element-Types-and-Methods#imagebutton-extends-imageview  
[TextView ref]: Element-Types-and-Methods#textview-extends-view  
[Button ref]: Element-Types-and-Methods#button-extends-textview  
[CheckBox ref]: Element-Types-and-Methods#checkbox-extends-textview  
[Switch ref]: Element-Types-and-Methods#switch-extends-textview  
[Chronometer ref]: Element-Types-and-Methods#chronometer-extends-textview  
[TextClock ref]: Element-Types-and-Methods#textclock-extends-textview  
[ProgressBar ref]: Element-Types-and-Methods#progressbar-extends-view  
[AnalogClock ref]: Element-Types-and-Methods#analogclock-extends-view  
[RelativeLayout ref]: Element-Types-and-Methods#relativelayout-extends-view  
[GridView ref]: Element-Types-and-Methods#gridview-extends-view  
[AdapterViewFlipper ref]: Element-Types-and-Methods#adapterviewflipper-extends-view  
[StackView ref]: Element-Types-and-Methods#stackview-extends-view  
[ListView ref]: Element-Types-and-Methods#listview-extends-view  
[layout attributes ref]: #position-and-size  
[widget attributes ref]: #widget-attributes  
[parentattributes ref]: Widgets-Module#layout-attributes  
[methods ref]: Element-Types-and-Methods  
[attribute functions ref]: #attribute-functions  
[gravity ref]: https://developer.android.com/reference/android/view/Gravity  
[shadow ref]: https://developer.android.com/reference/android/widget/TextView#attr_android:shadowColor  
