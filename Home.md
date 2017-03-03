Welcome to the ApriLib.js wiki!
# # # How to use the ApriLib.js library
## ## ## Shapes
### ### ### Square
Use:  Square(x, y, width, height);

### ### ### RadiusSquare
Explanatory Info: This function is technically the Square function, but this function lets you make your square have curved edges.
Use: RadiusSquare(x, y, width, height, radius);

### ### ### Circle
Use: Circle(x, y, width, height);

### ### ### Line
Use: Line(x1, y1, x2, y2);

## ## ## Text
### ### ### Text(function)
Use: Text(message, x, y);

### ### ### TextWidthHeight
Explanatory Info: This function is almost like the Text function, except this function will allow you to change the width and height of your text.
Use: TextWidthHeight(message, x, y, width, height);

## ## ## Other Functions
### ### ### LibVersion
Explanatory Info: This function just tells you what the JS library version is.
Use: LibVersion();

### ### ### IsTapped
Explanatory Info: This function will let you tap a specific area in the canvas, and make the code do something. To make the code do something, type the following: 

draw = function() {
if (aprVar.IsTappedVar.IsTapped === true){

//Insert code below this

aprVar.IsTappedVar.IsTapped = false;
}
};

Use: IsTapped(objectX, objectY, objectWidth, objectHeight);