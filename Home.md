Tassel is a jQuery plugin to turn your `<hr>` tag into something like this :

![Tasselled hr tag](http://s6.postimg.org/3v6rmm98h/tassel.gif)

## Dependency

jQuery 1.x or 2.x depending on how you want to handle error events.

## Bits

* tassel_left : Required | Path to your image file for left tassel
* tassel_right : Required | Path to your image file for right tassel
* tassel_middle : Optional | Path to your image file for middle part
* repetition : Optional | Number of repetitions if your hr has fancy middle part and it has to match the end parts

## Usage

There are 2 modes. One is the basic left-middle-right setup and the other one is with defining the number of repetitions for the middle section but essentially both modes are pretty much the same. Let's assume the following is our HTML and CSS :

```
<body>
    <hr>
    <hr id="hr_0"/>
    <hr id="hr_1"/>
    <hr id="hr_2"/>
    <hr id="hr_3"/>
    <hr id="hr_4"/>
</body>
```
```
body{
  text-align:center;
}
hr{
  margin:20px auto;
  padding:0;
}
#hr_2{
  width:300px;
}
```
----------
Tassel your `<hr>` here!

```
  $('#hr_0').tassel({
    "tassel_left": "http://s6.postimg.org/wo98awxml/33_left.png",
    "tassel_right": "http://s6.postimg.org/vbrj91071/33_right.png"
  });
``` 
so you get ![](http://s6.postimg.org/76toamyip/hr_0.gif)

----------
If you want a middle section that goes between the end tassels and the hr to be as wide as its parent's width then
```
  $('#hr_1').tassel({
    "tassel_left": "http://s6.postimg.org/wo98awxml/33_left.png",
    "tassel_right": "http://s6.postimg.org/vbrj91071/33_right.png",
    "tassel_middle": "http://s6.postimg.org/yu3j5f131/line.png"
  });
```
to get ![](http://s6.postimg.org/ozf8iifr5/hr_1.gif)

----------
How about some diagonal image as hr? Do this
```
  $('#hr_2').tassel({
    "tassel_left": "http://s6.postimg.org/5avteymnx/diagonal_left.png",
    "tassel_middle": "http://s6.postimg.org/vh0e3cqbh/diagonal_middle.png",
    "tassel_right": "http://s6.postimg.org/3x8rxecsd/diagonal_right.png",
    "repetition": 10
  });
```
to achieve this : ![](http://s6.postimg.org/csg3eoz7l/hr_2.gif)

----------
What if you want only the end parts but no middle?
```
  $('#hr_3').tassel({
    "tassel_left": "http://s6.postimg.org/5avteymnx/diagonal_left.png",
    "tassel_right": "http://s6.postimg.org/3x8rxecsd/diagonal_right.png",
    "tassel_middle": "http://s6.postimg.org/vh0e3cqbh/diagonal_middle.png",
    "repetition": 0
  });
```
will result in  ![](http://s6.postimg.org/vytahvfp9/hr_3.gif)

----------
Finally, 
```
  $('#hr_4').tassel({
    "tassel_left": "http://s6.postimg.org/5avteymnx/diagonal_left.png",
    "tassel_right": "http://s6.postimg.org/3x8rxecsd/diagonal_right.png",
    "tassel_middle": "http://s6.postimg.org/vh0e3cqbh/diagonal_middle.png",
    "repetition": -1
  });
```
will let your hr occupy as much space as possible taking into account a number of middle part so the diagonal pattern can match both ends. See :

![](http://s6.postimg.org/eo2vpuo1t/hr_4.gif)


## Handling Errors

Set up for errors if configuration is wrong or images are not available
```
$(document).on('tasselImageLoadError', 'hr', function(event){
	console.log(event);
}).on('tasselConfigurationError', 'hr', function(event){
	console.log('tasselConfigurationError');
});
``` 

During tasseling :

* if you are missing "tassel_left" or "tassel_right" then you'll have a "tasselConfigurationError"
* if one of the tassel images is not loaded then you'll have a "tasselImageLoadError" with the following properties in the event :
	* tassel : "left" | "middle" | "right" depending on which one has failed
	* path : indicating the path you provided

## Browser Support

* Microsoft Internet Explorer 9 + 
* Google Chrome 
* Mozilla FireFox
* Apple Safari
* Opera
* iOS
* Android

## Why?

Because using `<hr>` is more semantic than using

```
<div>
	  <img src="http://s6.postimage.org/wo98awxml/33_left.png" width="134" height="30"/>
	  <img src="http://s6.postimage.org/yu3j5f131/line.png" width="500" height="30"/>
	  <img src="http://s6.postimage.org/vbrj91071/33_right.png" width="134" height="30"/>
</div>
```