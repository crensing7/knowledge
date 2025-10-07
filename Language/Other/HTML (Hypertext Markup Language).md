## General
- picture of wife on carousel lmao
- HTML is whitespace indifferent
## Format
```
<!-- comment -->
<!DOCTYPE html>
<html>
	<head>                           : metadata for page
		<meta>
		<title> site name </title>
		<link>
	</head> 
	<body>                           : actual contents of page
		<div>                        : generic div
			<h1-h6> header </h1-h6>
			<p> paragraph </p>
		</div>
	</body>
</html>
```
## Tags
- Element
```
<open>everything in between</close>
```
- Entity
```
&nbsp : space
&lt   : less than
&copy : copyright
&gt   : greater than
```
- Meta Tags
```
<meta charset="UTF-8">
<meta name="author" content="Kyame Shiren">
<meta name="description" content="we making web pages and shit>
```
- Break Tags
```
<hr>     : horizontal line
<br>     : line break
```
- Semantic Tags
```
<header>   Header Section      </header>         
<footer>   Footer Section      </footer>         
<main>     Main Section        </main>             
<article>  Article Section     </article>       
<nav>      Navigation Section  </nav>               
<section>  Generic Section     </section>       
<caption>  Caption Section     </caption>

<em>       italics             </em>            
<strong>   bold                </strong>    
<code>     monospace           </code>        
<mark>     highlight           </mark>        

<time datetime="17:00">  time  </time>     
<address>                addr  </address> 
<abbr title="full name"> abbr  </abbr> 
```
## Styling
- ID (single use)
```
<title id="id"> 
#id 
```
- Class (multiple use)
```
<title class="class"> 
.class 
```
## Links
- Hyperlink
```
<a href="[URl]"> URL Link </a> 
<a href="[#id]"> Class Link </a> 
target="_blank" : Open in New Tab
download        : Download Link
```
- Resource link
```
<link rel="[type]" href="[path]"> 
```
- Image Link
```
<img src="[path]" alt="Alt Text" width="px" height="px">
loading="lazy" : load only when image can be seen
```
## Lists
- Ordered
```
<ol>
	<li> list item </li> 
	<li> list item </li>
	<li> list item </li>
</ol>
```
- Unordered
```
<ul>
	<li> list item </li>
	<li> list item </li>
	<li> list item </li>
</ul>
```
- Description
```
<dl>
	<dt> term </dt>
	<dd> description </dd>
</dl>
```
## Tables
```
<table>
	<tr>         : Row
		<th>     : Header
		</th>
	</tr>
	<tr>         : Row
		<td>     : Data
		</td>
	</tr>
</table>
colspan="cols"   : Merge columns
rowspan="rows"   : Merge rows
``` 
## Forms
- Basic Input
```
<form action="/submit" method="POST">

	<label for="[id]"> Label </label>
	<input type="[type]" name="[key]">
	<textarea name="[key]" rows="[lines]" cols="[chars]"> </textarea>
	
	<button type="submit"> Button </button>
</form>
```
- Option Forms
```
<form action="/submit" method="POST">
	<fieldset>
		<legend> Form Name </legend>	
		
		<select name="[key]">
			<optgroup label="[category]">
				<option value="[value]"> option 1 </option>
				<option value="[value]"> option 2 </option>
				<option value="[value]"> option 3 </option>
			</optgroup>
		</select>
	
		<input type="text" name="[options]" id="[key]" list="[datalist-id]>
		<datalist id="[datalist-id]">
			<option value="[value]">
			<option value="[value]">
			<option value="[value]">
		</datalist>

	</fieldset>
</form>
```
- Attributes
	- required   : required input
	- autofocus  : place cursor input on page load
	- selected   : default option
	- multiple   : allow multiple selections
	- size       : amount of values displayed at once
	- list       : use datalist for input type "text" 
	- formaction : change POST location for form submit
- Types
	- search
	- text
	- password
	- email
	- tel (pattern="\[regex]")
	- number (min="\[min]" max="\[max]" step="\[increment]" value="\[start]" )
	- url
	- checkbox
	- radio
	- hidden
	- submit (button type)
	- reset (button type)
### Security
- Prevent link in new tab exploit 
```
<a href="[link]" target="_blank" rel="noopener noreferrer">
URL
</a>
```














