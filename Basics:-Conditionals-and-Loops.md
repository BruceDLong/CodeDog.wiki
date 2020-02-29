Conditional syntax:
```
if() {
    // conditional block
} else if {
    // conditional block
} else {
    // conditional block
}
```

White space is largely optional, allowing for condensed code if desired:

```
if(flag==True){print("Yes, this feature is on!")}
else{print("Nope, the feature is off.")}
```

A switch/case statement is written as follows:

```
switch (anInt){
    case 1:{
        print("anInt is 1.")
    }
    case 2:{
        print("anInt is 2.")
    }
    case 3:{
        print("anInt is 3.")
    }
}
```

Repeat a code block for each item in an iterable:
```
withEach item in iterable {
    // do something with the item
}
```
Repeat a code block while a condition is met:
```
while (counter <= cap) {
    counter <+- 1
}
```