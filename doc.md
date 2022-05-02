Welcome to the canvas3d wiki!

# obj class:
display a obj file in canvas
#### new obj(canvas, data = null, d = 10, x = 0, y = 0, z = 0, s = 50)
create a new obj lector
- canvas: the canvas element
- data: the obj file
- d: the distance from the camera
- x: the x position
- y: the y position
- z: the z position
- s: the scale
```js
var myobj = new obj(document.querySelector("canvas"));
```

#### build(data)
build the obj file
- data: the obj file
```js
var data = "o cube\n"+
"v 1 1 -1\n"+
"v 1 -1 -1\n"+
"v 1 1 1\n"+
"v 1 -1 1\n"+
"v -1 1 -1\n"+
"v -1 -1 -1\n"+
"v -1 1 1\n"+
"v -1 -1 1\n"+
"f 1 5 7 3\n"+
"f 4 3 7 8\n"+
"f 8 7 5 6\n"+
"f 6 2 4 8\n"+
"f 2 1 3 4\n"+
"f 6 5 1 2\n";
myobj.build(data);
```

#### draw()
draw the obj file
```js
myobj.draw();
```

### clear()
clear the canvas
```js
myobj.clear();
```