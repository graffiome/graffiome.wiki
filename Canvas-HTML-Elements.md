
The vector of the graffiti functionality were HTML5 canvas elements.  Basic info regarding canvas elements can be found at:

https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API    
http://diveintohtml5.info/canvas.html    
http://en.wikipedia.org/wiki/Canvas_element    

For our purpose, the key functionality that the canvas element provides is serialization.

    var data = canvas.toDataURL();

This saves the visual content of the content to a png format which can be saved to local storage or a database or even rendered again on the same page with the local variable.

For functionally rendering to the page, all relevant manipulations are done through the context of the canvas, which is accessed with the "getContext" function call as follows:

    var context = canvas.getContext('2d')

('2d' is a required parameter.)  From there, there are a variety of methods and functionality available to manipulate the content of the canvase, such as fill, lineTo, moveTo, stroke, lineWidth, etc., as you might imagine.
