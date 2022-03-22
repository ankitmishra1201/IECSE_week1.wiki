Button in Flutter are very much used to do any functionality or direct to other page with just a press.There are Different Types of button Available


**1) Elevated Button **
```
Container(
 child: ElevatedButton(
   onPressed: (){}
   child: Container(
    color: Colors.blue,
    child: Text(
      "Click Me"
   ), // Text
  ), // Container
 ), //ElevatedButton
), // Container

```

**2) TextButton **

```
Container(
 child: TextButton(
   onPressed: (){}
    child: Text(
      "Click Me"
   ), // Text
 ), //TextButton
), // Container

```

**3) FloatingActionButton **

```
floatingActionButton: FloatingActionButton(
   onPressed: (){},
   backgroundColor: Colors.green,
   child: const Icon(Icons.navigation),
 ), //FloatingActionButton


```


