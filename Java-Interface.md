The appy.java module allows full interaction with the android java frameworks.  
the only limitation is the inability to create a new class. However, you can implement an interface.  

## new and clazz  
The appy.java module exports two objects, [`new`][new ref] and [`clazz`][clazz ref]:  
    [`new`][new ref] is used to create instances (like the new keyword in java).  
    [`clazz`][clazz ref] is used to get the classes themselves, in order to access static methods and fields.  

Creating an instance:  
```py  
from appy.java import new  
instance = new.java.lang.StringBuilder()  
# or with constructor arguments  
instance = new.java.lang.StringBuilder('hello world')  
```  

Calling a static function in java:  
```java  
import android.util.Log;  

public class Test {  
    public static void main(String[] args) {  
        Log.i("tag", "main is running");  
    }  
}  
```  
is translated to:  
```py  
from appy.java import clazz  

clazz.android.util.Log().i('tag', 'main is running')  
```  

> [!IMPORTANT]  
> To avoid ambiguities when using [`clazz`][clazz ref], `()` must be supplied after the fully qualified class name.  
> The problem arises when a java class has both a static member and a static nested class with the same name:  
> ```java  
> package a.b;  
> public class A {  
>     public static int Inner;  
>     static class Inner {  
>     }  
> }  
> ```  
> ```py  
> from appy.java import clazz  
> # this will return the inner class Inner  
> clazz.a.b.A.Inner()  
> # this will return the value of the static int member Inner in A  
> clazz.a.b.A().Inner  
> ```  

The [`clazz`][clazz ref] operator returns an instance of `Class`  
the [`new`][new ref] operator returns an instance of the newly constructed object  
note that a `Class` object is callable:  
```py  
from appy.java import clazz, new  
StringBuilder = clazz.java.lang.StringBuilder()  
str1 = new.java.lang.StringBuilder('hello world')  
str2 = StringBuilder('goodbye world')  
```  

## Fields and Methods  
### Java class a.b.B  
```java  
package a.b;  
public class B {  
    # to demonstrate static field access  
    public static int a = 10;  
    # and non-static field access  
    public int b = 20;  
      
    # calling a static method  
    public static int getA() {  
        return a;  
    }  
      
    # calling a non-static method  
    public int getB() {  
        return b;  
    }  
      
    public void setB(int value) {  
        b = value;  
        a = 1;  
    }  
      
    public void setB(long value) {  
        b = (int)value;  
        a = 2;  
    }  
      
    public void setB(Long value) {  
        b = (int)value;  
        a = 3;  
    }  
}  
```  
And assuming [a.b.B class][a.b.B class ref] exists:  
```py  
from appy.java import new, clazz  
B = clazz.a.b.B()  
print(B.a) # prints 10  
B.a = 13  
print(B.a) # prints 13  

# construct an instance of B, could also be done using new  
b = B()  
print(b.b) # prints 20  
b.b = 23  
print(b.b) # prints 23  
# instances can access static fields  
print(b.a) # prints 13  

print(B.getA()) # prints 13  
print(b.getB()) # prints 23  
# instances can call static methods  
print(b.getA()) # prints 13  

# you can also call dir on java objects to retrieve their fields and methods  
print(dir(b)) # prints ['a', 'b', 'getA', 'getB', 'setB']  
```  

> [!IMPORTANT]  
> Java allows a class to have fields and methods with the same name. Python does not.  
> In such a case you'll need to explicitly specify `field` or `method` using the middle dot character `·` (U+00B7):  
> ```java  
> package a.b;  
> public class C { 
>     public int b = 20;  
>       
>     // This is bad practice, but allowed.  
>     public int b() {  
>         return 10;  
>     }  
> }  
> ```  
> ```py  
> from appy.java import new, clazz  
> C = clazz.a.b.C() 
> 
> print(C.b) # ambiguous, will raise an exception  
> print(C.b·field) # prints 20  
> print(C.b·method()) # prints 10  
> ```  

## Value conversions  
#### Python to Java  
* `bool` will be converted to java `boolean`.  
* `str` and `bytes` will be converted to `String`.  
* small `int` (signed 32 bit) will be converted to java `int` and larger ints to java `long`.  
* `float` will be converted to java `double`.  

#### Java to Python  
* `String` will be converted to `str`.  
* `boolean` will be converted to `bool`.  
* `char`, `byte`, `short`, `int` and `long` will be converted to python `int`.  
* `float` and `double` will be converted to python `float`.  
* Auto upcasting and unpacking for objects: a method returning `Object` which happens to be a `Long` (packed long) will be converted to python `int`.  

## Class of object  
you can get the object's class instance by using the invert operator (`~`):  
```py  
from appy.java import new  
b = new.a.b.B()  
B = ~b  
b2 = B()  
```  

> [!CAUTION]  
> Because of auto unpacking, calling a java method returning an `Object` might eventually return a python `int` and the expression `~1` will actually do bitwise inversion.  
> This can be solved with `isinstance`:  
> ```py  
> from appy.java import Object  
> obj = java_arraylist.get(0)  
> if isinstance(obj, Object):  
>     print(~obj)  
> else:  
>     print(type(obj))  
> ```  

## Method Overloading and Explicit Casting  
Java allows for multiple methods to have the same name as long as they different number of arguments or different argument types.  
Java also allows for auto type conversions when calling methods:  
  * downcasting  
    * `int` -> `long`  
    * `float` -> `double`  
  * auto packing/unpacking  
    * `Integer` -> `int`  
    * `long` -> `Long`  

And since python has much less primitive types, some overloading are inaccessible unless explicit casting is used:  
#### Primitive Casting:  
Assuming [a.b.B class][a.b.B class ref] exists,  
```py  
from appy.java import new, jint, jlong  
b = new.a.b.B()  
# small ints (32 bit signed) will be converted to int  
b.setB(14) # will set a to 1  
# large ints will be converted to long  
b.setB(2 ** 35) # will set a to 2  
# specifically choosing the int overload  
b.setB(jint(14)) # will set a to 1  
# choosing the long overload  
b.setB(jlong(14)) # will set a to 2  
```  

#### Object Casting:  
Object casting is done similar to java casting by using the left-shift (`<<`) operator:  
```py  
from appy.java import new, clazz  
b = new.a.b.B()  
# casting int to Long (packed long) to choose the Long overload  
b.setB(clazz.java.lang.Long() << 14) # will set a to 3  
# Long happens to have a long constructor  
b.setB(new.java.lang.Long(14)) # will set a to 3  
```  

## Arrays  
An array of class can be thought of as an instance of an array class, built from the element's class.  
That way, an array of arrays is just an instance of the array class built from the inner array class.  
Array classes are created from classes by adding `[()]` (`[]` is not a valid syntax in python).  
Primitive arrays are created from the primitive classes (`jbool`, `jint`, ...).  
The array constructor accepts the array length or an `iterable`.  

Using the [a.b.B class][a.b.B class ref] from earlier:  
```py  
from appy.java import new, clazz, jlong  
# long array of 3 elements  
arr = jlong[()](3)  
# long array of 3 elements, initialized with 1,2,3  
arr2 = jlong[()]([1,2,3])  

# array of B (length 4), uninitialized (null)  
b_arr = new.a.b.B[()](4)  
# array of B (length 4) initialized with values  
b_arr2 = new.a.b.B[()]([new.a.b.B(),  
                        new.a.b.B(),   
                        new.a.b.B(),   
                        new.a.b.B()])  
# get the array class and construct an array later  
B_arr = clazz.a.b.B[()]()  
# array of B (length 3), uninitialized  
b_arr3 = B_arr(3)  

# make an array of b (length 1) given an existing instance of b  
b = new.a.b.B()  
# get it's class  
B = ~b  
# get the array class of that class  
B_arr = B[()]  
# construct an array with the instance  
b_arr4 = B_arr([b])  

# multidimensional  
matrix = jlong[()][()]([jlong[()]([1,2,3]),  
                        jlong[()]([4,5,6]),  
                        jlong[()]([7,8,9])]  
# get the B matrix class to build a B matrix later  
B_matrix = clazz.a.b.B[()][()]()  
```  

Getting and setting elements is done using index or slices:  
```py  
from appy.java import new, jint  

arr = jint[()]([1,2,3,4,5,6])  

print(arr[2]) # prints 3  
arr[2] = 4  
print(arr[2]) # prints 4  

print(arr[1:4]) # prints [2, 3, 4]  
arr[1:4] = [8, 8, 8]  
# print(arr) will not print the elements  
print(list(arr[:])) # prints [1, 8, 8, 8, 5, 6]  
print(list(arr)) # prints [1, 8, 8, 8, 5, 6]  
arr[1:4] = [2, 3] # error, sizes do not match  
```  

> [!NOTE]  
> Because java arrays are fixed size, there are some limitations when setting elements with slice.  

### Special Arrays  
An array of `jbyte`, `jchar`, `java.lang.Byte` and `java.lang.Character` can be initialized with length 1 `str` or `bytes` elements as well:  
```py  
from appy.java import jbyte, jchar  

byte_array = jbyte[()](b'\x00\x01\x02\x03\x04\x05') # same as jbyte[()]([jbyte(i) for i in range(6)])  
char_array = jchar[()]('12345') # same as jchar[()]([c for c in '12345'])  
```  

These arrays also have the method `value()` that converts them into a suitable python object if possible (when they do not contain any `Null`s):  
```py  
from appy.java import new, jbyte, jchar, Null  

byte_array = jbyte[()](b'12345')  
char_array = jbyte[()]('12345')  
print(byte_array.value()) # prints b'12345'  
print(char_array.value()) # prints 12345  

Character_array = new.java.lang.Character[()]('12345')  
Byte_array = new.java.lang.Byte[()](jbyte(i) if i % 2 == 0 else Null for i in range(6))  
print(Character_array.value()) # prints 12345  
Character_array[2] = Null  
print(Character_array.value()) # throws TypeError because of Null entries  
print(Byte_array.value()) # throws TypeError because of Null entries  
```  

## Null  
None passed to java will be converted to Null.  
However, in java a method can return null or nothing at all (void), while in python there is no difference between a function returning None (null) and a function not returning a value.  
Therefore, appy.java exports the [`Null`][Null ref] class.  
A java method returning null will return [`Null`][Null ref] object to python, a void java method will return None  
[`Null`][Null ref] instances can be checked using `isinstance` or `==`:  
```py  
from appy.java import Null  
obj = java_arraylist.get(0)  
if obj == Null: # can also be obj == Null(), isinstance(obj, Null)  
    print('not initialized')  
else:  
    print(f'initialized: {obj}')  
```  

## Generics  
Generics in java exists only in compile time.  
At runtime, all is considered an `Object` instance.  
For example, `ArrayList<Integer>` is `ArrayList<Object>` at runtime, and casting is performed when fetching elements.  
Casting can throw an exception (`ClassCastException`).  
```py  
from appy.java import new  
# there's no need to specify the type  
java_arraylist = new.java.util.ArrayList()  
# adds an Integer  
java_arraylist.add(1)  
# the method will interpret our arraylist correctly  
java_obj.methodExpectingArrayListOfIntegers(java_arraylist)  
# this will work. from our perspective this is an arraylist of Object  
java_arraylist.add('string')  
# calling the method now will raise an exception  
# more specifically, if the method tries to fetch the String element, the casting to an Integer will throw ClassCastException  
java_obj.methodExpectingArrayListOfIntegers(java_arraylist)  

int_arraylist = java_obj.getArrayListOfIntegers()  
# unpacking is done automatically per element (each element of int_arraylist is interpreted by its type and not by the returned arraylist generic type)  
print(type(int_arraylist.get(0))) # prints <class 'int'>  
```  

## Interfaces  
Implementing an interface is very similar to java:  
```py  
from appy.java import implements, override, clazz, new  

class MyRunnable(implements(clazz.java.lang.Runnable())):  
    @override  
    def run(self):  
        print('running')  
          
new.java.lang.Thread(MyRunnable()).start()  
```  

> [!NOTE]  
> All methods implementing the interface's methods must be decorated with `@override`.  

> [!NOTE]  
> In order to make the garbage collection of interfaces work, constructing an interface returns a wrapper object rather than the actual class defined.  
> The wrapper object forwards all accesses to the underlying class. It can also be directly accessed using `.__pythonobj__`.  

## Android  
Many android methods require a valid Context instance. the [`widgets.java_context`][widgets.java_context ref] method will retrieve the appy Service (which is a valid android `Context`).  

Since extending a class is not supported, registering a broadcast receiver is done using `appy.BroadcastInterfaceBridge` which extends `BroadcastReceiver` and calls a supplied `appy.BroadcastInterface` which can be implemented:  
```py  
import time  
from appy.java import implements, override, clazz, new  
from appy.widgets import java_context  

class Receiver(implements(clazz.appy.BroadcastInterface())):     
    @java.override  
    def onReceive(*args, **kwargs):  
        print('got intent!')  
         
intentFilter = java.new.android.content.IntentFilter(java.clazz.android.content.Intent().ACTION_USER_PRESENT)  
bridge = new.appy.BroadcastInterfaceBridge(Receiver())  
java_context().registerReceiver(bridge, intentFilter)  

def __del__():  
    # remember to always clean-up when you're done!  
    java_context().unregisterReceiver(bridge)  
```  

See [user present example][user present example ref]  
> [!NOTE]  
> When a python file gets unloaded (from the files screen), a module can define [`__del__`][__del__ ref] which will be called when the module gets unloaded  
> This should be used only for java clean-ups, such as unregistering broadcast receivers  

> [!CAUTION]  
> **There is no guarantee that [`__del__`][__del__ ref] will be called (only when the user explicitly deletes the python file)**  

[clazz ref]: #new-and-clazz  
[new ref]: #new-and-clazz  
[Null ref]: #null  
[a.b.B class ref]: #java-class-abb  
[__del__ ref]: Widget-Control#unloading  
[widgets.java_context ref]: Widgets-Module#java_context  
[user present example ref]: Examples#user-present  
