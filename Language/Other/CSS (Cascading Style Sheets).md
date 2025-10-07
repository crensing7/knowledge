## Generic
- More specific selectors ALWAYS OVERRIDE
- Elements can have multiple classes
```
/* comment */
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}

selector {
	position:
	display:
	height:
	width:
	
	background-color:
	color:

	margin:
	border:
	padding:

	font:
	text:	
}
```
## Flexbox
```
display: flex
gap: [#]px                  // space in between blocks
order: [#]                  // index for manual positioning

flex-direction: column 
flex-direction: column-reverse 
flex-wrap: wrap             // wrap on resize window 
flex-wrap: wrap-reverse     // reverse wrap
flex-flow: [column/row] [wrap/nowrap]

flex-basis: [#]px           // min-size for scaling
flex-grow: [#]              // scaling vector
flex-shrink: [#]            // scaling vector
flex: [grow] [shrink] [basis]
```
- Horizontal Align
```
justify-content: flex-start 
justify-content: center
justify-content: flex-end 

space-around: [#]px         // margin outside block > container
space-between: [#]px        // margin inside blocks
space-evenly;               // space blocks evenly in container
```
- Vertical Align
```
align-items: flex-start 
align-items: center
align-items: flex-end 

align-self: flex-start 
align-self: center
align-self: flex-end 
```
- Content Align
```
align-content: space-around 
align-content: space-between 
align-content: space-evenly 
```
## Grid
- Init
```
display: grid
```
- Template
```
grid-template-columns
grid-template-rows
```
## Properties
- Size
```
height
width
overflow: hidden
transform: translate(-50%, -50%)
```
- Position
```
position: static
position: relative
position: absolute
position: fixed
position: sticky
position: initial
position: inherit
z-index: [#]               // move to front; move to back
```
- Display
```
display: none;             // remove completely
display: block;
display: inline;
display: inline-block;
display: flex;
visibility: none;          // hide only
```
- Padding, Margin
```
padding: [##px]
padding-top: [##]px
padding-bottom: [##]px
padding-right: [##]px
padding-left: [##]px
padding-inline:            // left and right
padding-block:             // top and bottom

margin: [##px]
margin-top: [##]px
margin-bottom: [##]px
margin-right: [##]px
margin-left: [##]px
margin-inline:            // left and right
margin-block:             // top and bottom
```
- Border
```
border: [width] [color] [style]
border-radius: [##]px
border-[side]: [width] [color] [style]
border-[side]-[property]: [value] 

width
color
style: solid, dotted, dashed, double
```
- Colors
```
background-color: #hex
color: #hex
background-image: url('[path]')
background-position: 10px 20px
background-repeat: none
```
- Fonts	
```
font-family: first, second, [family]
font-size: [##]px
font-weight: [##], bold
font-style: italic
```
- Text
```
text-decoration: underline
text-transform: uppercase
text-align: center

letter-spacing: [#]em
word-spacing: [#]em
line-height: [#]em

list-style: circle, square, none
list-style-image: url('[path]')
```
- Links
```
a {}
a:hover {}
a:active {}
a:visited {}
```
- Columns + Rows
```
columns: [#] [#]px
column-count: [#]
column-width: [#]px
column-rule: [#]px [type] [color]
column-gap: [#]px
break-inside: avoid                   // prevents elements splitting on column
column-span: all                      // span div across columns
```
## Box Model
```
                         margin                      
                         border                      
                         padding                     
		                                                         	
margin  border  padding  Content  padding  border  margin
		                                                         
                         padding
                         border
                         margin
```
## Units
- px
- %
- rem (root element size)
- em (element size)
- ch (character line wrap)
- vw (view width (DONT USE THIS))
- vh (view height)
## Transition
```
element {
	transition: [property] [duration] [easing] [delay]
}
transition-property
transition-duration
transition-timing-functions
```
## Pseudo-class
```
.class object:first-child {}
.class object:last-child {}
.class object:nth-child(# | even/odd) {}
```
# Style
- Filter
```
blur
brightness
contrast
grayscale
invert
opacity
saturate
sepia
hue-rotate
drop-shadow
```
- Effects
```
box-shadow: [x] [y] [blur-radius] [spread-radius] [color]
text-shadow: [x] [y] [blur-radius] [color]
```





