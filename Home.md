Welcome to the IECSE_week1 wiki!
**Text Widget**

***

The Text widget displays a string of text inside the App.


Here is the Basic use of Text Widget 

```flutter
Container(
   child: Text(
   "Welcome to IECSE App dev Bootcamp"
   ), //Text
), //Container

```
In Text we can also even add font size, color , font weight etc. It can be done using `TextStyle` Widget.

```
Container(
 child: Text(
  "Hello World",
   style: TextStyle(
     color: Colors.red,
     fontweight:Fontweight.w800,
     fontstyle: sans-serif,
     fontsize: 24,

  ), //TextStyle
 ), //Text
), //Container

```





