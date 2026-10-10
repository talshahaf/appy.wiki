## State  
In order to maintain a persistent state use the [widget.state][widget.state ref].  

There are 3 state scopes:  
* locals - accessible to this widget instance only.  
* nonlocals - accessible to all instances of the same widget type.  
* globals - accessible to all.  

Similar to python (nonlocal and global keywords), local is the default scope when writing, and shadowing occurs when reading (searching locals, then nonlocals and finally globals).  
By using [`widget.locals(*vars)`][widget.locals ref], [`widget.nonlocals(*vars)`][widget.nonlocals ref] and [`widget.globals(*vars)`][widget.globals ref], it's possible to select the scope of specific variables:  
```py  
...  

def create(widget):  
    # sets 'x' var in local scope  
    widget.state.x = 0  
  
    widget.nonlocals('x')  
    # sets 'x' var in nonlocal scope  
    widget.state.x = 1  
  
    widget.globals('x')  
    # sets 'x' var in global scope  
    widget.state.x = 2  
  
    # 'x' is still global  
    print(widget.state.x) # prints 2  
  
    widget.nonlocals('x')  
    # 'x' is now nonlocal  
    print(widget.state.x) # prints 1  
  
    widget.locals('x')  
    # 'x' is now local  
    print(widget.state.x) # prints 0  

...  
```  

Additionally, `get` and `setdefault` methods are available.  
#### ͏
> [!WARNING]  
> `setdefault` is considered a write operation and therefore shadowing does not occur.  
#### ͏
> [!WARNING]  
> Write operations only flush to disk when they are at the top level (similar to `writeback=False` in the [shelve][shelve ref] module).  
> Therefore, calling `widget.state.some_list.append(1)` alone will not flush this change properly.  
> Make sure to add `widget.state.some_list = widget.state.some_list` or some other top-level write operation afterwards to avoid this.  

```py  
...  

def create(widget):  
    widget.nonlocals('x')  
    widget.state.x = 1  
  
def update(widget, views):  
    # searches local scope and falls back to nonlocal  
    print(widget.state.x) # prints 1  

    print(widget.state.get('x')) # prints 1  
    print(widget.state.get('y')) # prints None  
  
    # sets local x to 2 although x is already available in nonlocal scope  
    widget.state.setdefault('x', 2)  
  
    # x remains 2 because x exists in the same scope (locals)  
    widget.state.setdefault('x', 3)  
  
    # local x (2) shadows nonlocal x (1)  
    print(widget.state.get('x')) # prints 2  
  
    # nonlocal x will be used from now on  
    widget.nonlocals('x')  
  
    # x remains 1 because x exists in the same scope (nonlocals)  
    widget.state.setdefault('x', 4)  
  
    # nonlocal x is used  
    print(widget.state.get('x')) # prints 1  
  
...  
```  

> [!NOTE]  
> State is persistent and therefore must be picklable.  

### State Tokens  
Since state is persistent, debugging or changing code can result in undefined behaviour when mixing new code with an old state.  
Tokens provide a way to label the state's version. If the state's token does not match the code's token, the state is wiped.  
The actual token methods are: [`widget.local_token`][widget.local_token ref], [`widget.nonlocal_token`][widget.nonlocal_token ref] and [`widget.global_token`][widget.global_token ref].  

&nbsp;  
For example:  

#### widget version 1.0:  
```py  
...  

CODE_VERSION = '1.0'  

def create(widget):  
    widget.nonlocal_token(CODE_VERSION)  

    widget.nonlocals('x')  
    widget.state.setdefault('x', 'x is a string in version 1')  

...  
```  

#### widget version 2.0:  
```py  
...  

CODE_VERSION = '2.0'  

def update(widget, views):  
    # string x will be wiped when comparing tokens in create  
    print(5 + widget.state.x)  

def create(widget):  
    # nonlocal state will be wiped only when transitioning from version 1.0 to 2.0.  
    # otherwise, state will remain intact.  
    widget.nonlocal_token(CODE_VERSION)  

    widget.nonlocals('x')  
    # without the token, x will remain a string  
    widget.state.setdefault('x', 13)  

...  
```  

### Configurations  
When calling [`register_widget`][register_widget ref], a widget can declare configurations.  
Configurations make the widget customizable by users without requiring them to modify the code.  
Configuration values are read only and can only be changed in the [configurations tab][configuration tab ref].  
Configurations are initially set for all widget instances but can be selectively overridden for every instance.  
Configuration values can be edited in json format or in raw form (by using the `_nojson` suffix).  
Use [`widget.config`][widget.config ref] to read configuration values (`json.loads` is applied, `None` if `loads` fails).  
Use [`widget.raw_config`][widget.config ref] to read raw configuration values (str, no `json.loads` is applied).  
See [bit payoff example][bit payoff example ref].  

```py  
...  

def create(widget):  
    # text can be customized without editing this code  
    return [TextView(text=widget.config.text)]  
  
register_widget('config_example', create, config=dict(text='hello world'))  

...  
```  

#### Global Configurations  
Same as the configurations above but visible to all widgets (and also customizable per widget instance).  
This is useful for common settings like background color or language.  
Declare a global configuration using [`widget.declare_global_config`][widget.declare_global_config ref]
Access via [`widget.global_config`][widget.config ref] and [`widget.raw_global_config`][widget.config ref].  

> [!WARNING]  
> There is no type safety for configurations.  
> Either trust the user to configure the widget correctly or validate the configuration values upon use.  


[widget.state ref]: Widgets-Module#state  
[widget.locals ref]: Widgets-Module#state  
[widget.nonlocals ref]: Widgets-Module#state  
[widget.globals ref]: Widgets-Module#state  
[widget.local_token ref]: Widgets-Module#state  
[widget.nonlocal_token ref]: Widgets-Module#state  
[widget.global_token ref]: Widgets-Module#state  
[register_widget ref]: Widget-Control#register_widget  
[widget.config ref]: Widgets-Module#configurations  
[widget.declare_global_config ref]: Widgets-Module#declare_global_configkey-default_value-descriptionnone  
[configuration tab ref]: Main-App#configurations-tab  
[bit payoff example ref]: Examples#bit-payoff  
[shelve ref]: https://docs.python.org/3/library/shelve.html  
