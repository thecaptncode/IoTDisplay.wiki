##Render Commands
The following commands accept a JSON document for their parameters.  They each perform a render function 
and are executed using an HTTP Post.  They return one of the following HTTP responses upon completion:
Accepted (202), BadRequest (400) or InternalServerError (500).

###Image
URL: /api/IoTDisplay/Image  
Loads an image from a file on the screen.  

**Sample:**  
```
POST /api/IoTDisplay/Image
{
    "x": 10,
    "y": 100,
    "filename": "/home/pi/welcome.png",
    "delay: true"
}
```

**Parameters:**
* x (integer) _Required_  
  X coordinate to place the image.  
  example: 10


* y (integer) _Required_  
  Y coordinate to place the image.  
  example: 100


* filename (string) _Required_  
  Filename of the image to place on the screen.  
  example: /home/pi/welcome.png


* delay (boolean) _Optional_  
  Delay screen update.  
  default: false  
  example: false

###Draw
URL: /api/IoTDisplay/Draw  
Draws an SVG object(s) on the screen.  

**Sample:**
```
POST /api/IoTDisplay/Draw
{
    "x": 10,
    "y": 100,
    "width": 300,
    "height": 200,
    "svgCommands": '<circle cx="150" cy="100" r="80" fill="green" /><text x="150" y="120" font-size="60" text-anchor="middle" fill="white">SVG</text>',
    "delay: true"
}
```

**Parameters:**
* x (integer) _Required_  
  X coordinate to place the drawing.  
  example: 10


* y (integer) _Required_  
  Y coordinate to place the drawing.  
  example: 100


* width (integer) _Required_  
  Drawing area width.  
  example: 300


* height (integer) _Required_  
  Drawing area height.  
  example: 200


* svgCommands (string) _Optional_  
  SVG command(s) used to draw the image or hexColor of square. You can supply one or more SVG drawing commands.
  Within the SVG, sizes must be actual and not percentage based and the X, Y coordinates are relative to the 
  drawing area.  
  &nbsp;  
  Alternatively, a hexadecimal color string can be used for a solid fill of the rectangle, with or without a 
  preceding '#' character formatted like: AARRGGB, RRGGBB, ARGB or RGB.  
  &nbsp;  
  example: `<circle cx="150" cy="100" r="80" fill="green" />
  <text x="150" y="120" font-size="60" text-anchor="middle" fill="white">SVG</text>`  
  default: _Foreground Color_


* delay (boolean) _Optional_  
  Delay screen update.    
  default: false  
  example: false

###Text
URL: /api/IoTDisplay/Text  
Places text on the screen.  

**Sample:**
```
POST /api/IoTDisplay/Text
{
    "x": 10,
    "y": 100,
    "value": "Welcome Home",
    "horizAlign": 0,
    "vertAlign": 0,
    "font": "/home/pi/NotoSans-Black.ttf",
    "fontSize": 60,
    "fontWeight": 400,
    "fontWidth": 5,
    "hexColor": "#000000",
    "delay: true"
}
```

**Parameters:**
* x (integer) _Required_  
  X coordinate to place the text.  
  example: 10


* y integer _Required_  
  Y coordinate to place the text.  
  example: 100


* value (string) _Required_  
  Text value to place.  
  example: Welcome Home


* horizAlign (integer) _Optional_  
  Text horizontal alignment.  
  values:  
  * -1 = Left  
  * 0 = Center (default)  
  * 1 = Right

  example: 0
    

* vertAlign (integer) _Optional_  
  Text vertical alignment.  
  values:  
  * -1 = Top  
  * 0 = Middle (default)  
  * 1 = Bottom  

  example: 0


* font (string) _Optional_  
  Filename or font family of the font to use.  
  example: /home/pi/NotoSans-Black.ttf


* fontSize (number) _Optional_  
  Font size of the text.  
  default: 32  
  example: 60


*  fontWeight (integer) _Optional_  
  Font weight of the text.   
  values: 100 - 900  
  default: 400  
  example: 400


* fontWidth (integer) _Optional_  
  Font width of the text.  
  values: 1 - 9  
  default: 5  
  example: 5


* hexColor (string) _Optional_  
  Hex color string representing the color of the text.  
  default: #000000  
  example: #000000


* delay (boolean) _Optional_  
  Delay screen update.  
  default: false  
  example: false
  