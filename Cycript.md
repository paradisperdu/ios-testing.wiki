# Overview

- Framework for method swizzling

- http://www.cycript.org

- Injects JavaScript core VM into the running process

- The console can be used to manipulate the process with a hybrid objective-c and JavaScript Syntax

  ## Installation

  www.cycript.org/debs

- Copy to the device

  `dpkg -i cycript.deb`

  

## Console

Console will launch by typing `cycript` on iOS command line

### Inject into process

- first find the process ID

`ps -ef | grep app`

- Then launch cycript 

`cycript -p [PID]`

# Examples

Using JavaScript:

```
cycript
var a = 2
Math.pow(a, 7)
```

### Data Structures

| Data Structure | Example                  |
| -------------- | ------------------------ |
| String         | @"hello"                 |
| Array          | @[1,2,3]                 |
| Object         | @{"thing":9, "field":10} |
| Boolean        | @YES                     |
| Number         | @(1+2)                   |

### Hybrid Syntax

Allows you to use JavaScript methods on Objective-C types

`@"hello".substr(1,3)`

`@[2,4,5 "hello"].slice(1.3)`

### UIApplication sharedApplication

The following will find the application instance and store this as variable A. The sharedApplication is needed in order to interact with the UIApplication

`cy# [UIApplication sharedApplication]`

`cy# var a = [UIApplication sharedApplication]`

### Finding Delegate Class

Call `[UIApplication sharedApplication].delegate` to find the app delegate class. 

Or:

`a.delegate`

### Printing Methods

The following shows how can print out all of AppDelegate class methods.  Any class name could be put into the script to return the methods 

```
function printMethods(className, isa) {
  var count = new new Type("I");
  var classObj = (isa != undefined) ? objc_getClass(className).constructor : objc_getClass(className);
  var methods = class_copyMethodList(classObj, count);
  var methodsArray = [];
  for(var i = 0; i < *count; i++) {
    var method = methods[i];
    methodsArray.push({selector:method_getName(method), implementation:method_getImplementation(method)});
  }
  free(methods);
  return methodsArray;
}


Cy# printMethods (“AppDelegate”)
```

### Finding the CurrentViewController

- Find out hte keyWindow property
  - The window which is currently accepting user interaction
- The root view controller for the window is found out by using the rootViewController property of the key window



`UIApp.keyWindow`

`UIApp.keyWindow.rootViewController`

### Hooking the ViewController

What is the view controller and store it as a variable:

`rootVC = UIApp.keyWindow.rootViewController`

What is the current view called:

`rootVC.visibleViewController`

Print out the methods for the current view controller:

`printMethods(ViewController)`

hook the method call you want to modify, this example changes the return to false:

`ViewController.prototype.method = function () {return false;}`

### Dumping Heap

choose scans the heap for the matching class name and returns an array of objects that match the class structure

`choose(class)`

This uses choose with class name as argument, returns the reference as an index and then lists all of the properties.  Once a property name is known, you can access that with the last command. 

```
a=choose(class)
a[0]
a[0] -> isa.messages
a[0].property
```



