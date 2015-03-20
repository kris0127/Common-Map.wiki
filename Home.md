# Welcome to the CommonMap wiki!
This is a Javascript map of the United States, helps you to show the us map by using this as a jQuery plugin. You can configure styles of each state and use JQuery event to bind your own action.<br>
This plugin can also support other country just need to provide the related svg.
![](https://raw.githubusercontent.com/kris0127/Common-map/master/common-map/Effect%20Img.jpg)
## Using
* First, you must inculde the CommonMap script.<br>
<pre>`<script src="js/common-map.js"></script>`</pre>
* Then create a element to set map on your page.Setting width and height you needed.<br>
<pre>`<div id="canvas_container" style="width: 300px; height: 300px;"></div>`</pre>
* After document ready, you can put map into the element.<br>
<pre>`$(document).ready(function() {
          var map = $('#canvas_container').usmap(options);
    });`</pre>
This plugin default to create us map.You can change to other map after including related svg paths script and configure 'paths' property.
<pre>`<script src="js/cn_paths.js"></script>
    $(document).ready(function() {
          var map = $('#canvas_container').usmap({
                paths: cn_paths
          });
    });`</pre>
We will describe options,methods and events by using US Map as example below.
## Options
* **stateStyles**<br>
The styles for the state shapes. It has the default styles if no setting.
<pre>
var map = $('#canvas_container').usmap({
       stateStyles: {fill: 'gray'}
})</pre>
_style attributes:_<br>
**fill**  The fill color of the shape or text.<br>
**stroke** The stroke color of the shape or text.<br>
**stroke-width** The width of the stroke.<br>
**opacity** The opacity of the shape and stroke.<br>
**font-size** The size of the text.<br>
**text-anchor** The alignment of text.<br>
_Look over API about SVG to read more attributes._

* **stateTextStyles**<br>
The styles for the text on state shapes.
<pre>
var map = $('#canvas_container').usmap({
       stateTextStyles: {fill: 'black'}
})</pre>
_style attributes:_ The same as stateStyles.

* **stateSpecificStyles**<br>
The styles for the specified state.<br>
This is an object. Keys are the state abbrivation, and values are styles object.
<pre>
var map = $('#canvas_container').usmap({
       stateSpecificStyles: {
             HI:{fill: 'green'},
             TX:{fill: 'yellow'}
       }
})</pre>

* **stateHoverStyles**<br>
The hover styles for the state shapes.
<pre>
var map = $('#canvas_container').usmap({
       stateHoverStyles: {
             fill: 'gray',
             opacity: 0.8
       }
})</pre>

* **stateTextHoverStyles**<br>
The hover styles for the text on state shapes.
<pre>
var map = $('#canvas_container').usmap({
       stateTextHoverStyles: {
             fill: 'black',
             font-size: 20px
       }
})</pre>

* **stateSpecificHoverStyles**<br>
The hover styles for the specified state.<br>
This is an object. Keys are the state abbrivation, and values are styles object.
<pre>
var map = $('#canvas_container').usmap({
       stateSpecificHoverStyles: {
             HI:{fill: 'white'},
             TX:{fill: 'white'}
       }
})</pre>

* **showStateText**<br>
True to show text(default text is state name) on state shapes,false to hide.Default to true.
<pre>
var map = $('#canvas_container').usmap({
       showStateText: false
})</pre>

* **stateExtraText**<br>
Except for state name,text showing on the specified state.
This is an object.Keys are the state abbrivation, and values are text string array.
<pre>
var map = $('#canvas_container').usmap({
       stateExtraText: {
             TX:['9000','state'],
             MT:['write some sentences']
       }
})</pre>

* **textDoNotShow**<br>
An array of states without any text on.The values are the state abbrivation.
<pre>
var map = $('#canvas_container').usmap({
       textDoNotShow: ['DE','MD','NJ','RT']
})</pre>

* **tooltip**<br>
A string or a function for tooltip text.Default to no tooltip.
<pre>
var map = $('#canvas_container').usmap({
       tooltip: 'This is a tooltip'
})</pre>
<pre>
var map = $('#canvas_container').usmap({
       tooltip: function(id){
             return id;
       }
})</pre>

* **tooltipStyles**<br>
The styles for tooltip.<br>
<pre>
var map = $('#canvas_container').usmap({
       tooltipStyles: {
             border: 'solid 1px gray',
             background: 'black',
             opacity: 0.9
       }
})</pre>

* **stateHoverAnimation**<br>
The time in milliseconds for the animation between styles when hovering over a state shape.Default to 0.
<pre>
var map = $('#canvas_container').usmap({
       stateHoverAnimation: 500
})</pre>

## Methods
* **changeSpecificStateStyle**(stateName,style)<br>
Change styles of the the specified state shape.
<pre>
var map = $('#canvas_container').usmap(options);
map.changeSpecificStateStyle('HI',{fill:'green'});
</pre>

* **setText**(stateName,text)<br>
Set text on the specified state shape.
<pre>
var map = $('#canvas_container').usmap(options);
map.setText('HI','Set new text.');
</pre>

* **setTooltip**(tooltip)<br>
Set tooltip for the map.Param 'tooltip' is a function or a string.
<pre>
var map = $('#canvas_container').usmap(options);
map.setTooltip('This is a new tooltip');
</pre>

## Event
* click(event)<br>
When the user clicks on a shape.
<pre>
var map = $('#canvas_container').usmap({
        click:function(event){}
});</pre>

* mouseover(event)<br>
When the user moves mouse over a shape.

* mouseout(event)<br>
When the user moves mouse out of a shape.