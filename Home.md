Welcome to the Frontend-Notes wiki!
>### HTML:
Hypertext Markup Language, is a standard markup language used to create and structure/skeleton of the web pages on the internet. HTML is composed of elements and tags, where each element is represented by a tag, such as `<p>` for paragraphs, `<a>` for links, and `<img>` for images.
In the context of web development, HTML forms the backbone of web pages, providing essential structure, while CSS adds styling, and JavaScript enables interactivity.

>### Tags:
Defines the structure and content of a web page.

>### Attributes: 
provide additional information about elements. For example, an <img> tag uses the src attribute to specify the image source.

font-family: "Arial", "Helvetica", sans-serif;
font-weight: 20px : Controls thickness
font-style: italic 
font-size:20px
font-spacing: 2px (letter spacing)

>### Iframes: It allows us to present a web page within the same web page.
```html
<iframe src=”www.tutorialbrain.com” width=”200″ height=”150″></iframe>
```

>### Semantic element:
`<header>`, `<footer>`, `<article>`, `<section>`, `<aside>` and `<nav>` provides the additional information about the structure and content of the web page enhancing both accessibility and SEO.

**How:** When a user searches for something that is present on my website, semantic elements help search engines rank my website and make it accessible to the user.

>### `<!DOCTYPE html> `: 
it is declaration which describes the version of the HTML that is HTML5 and ensures the browser interprets the page based on the HTML5 standards.

>### `<html lang="en">`: 
is the root element of an HTML document and it has a lang attribute that sets language.

>### `<head>`:
 section of an HTML document contains meta, link and title tags.

>### `<meta charset="UTF-8" />`:
specify the character encoding of the document. Character encoding is a system that maps characters (letters, numbers, symbols, emojis, etc.) to binary values (0s and 1s) so that computers can store and transmit text. Using UTF-8 supports almost all characters and symbols from different languages. This ensures that your webpage text (including special symbols, emojis, and non-English characters) is displayed correctly. 
 
>### `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: 
1. name="viewport" → Tells the browser how to control the page’s dimensions and scaling.
2. content="..." → The actual rules for the viewport. width=device-width: Sets the page width equal to the screen/device width (phone, tablet, laptop, etc.). initial-scale=1.0 : Sets the zoom level when the page first loads.
	
The `<title>` tag specifies the name of the document.

The `<body>` tag is the main container for all visible content on the page. 

**Open Tag:** Tag consist of element name and enclosed in angle brackets such as `<a>`, `<p>`.. defines beginning of the element

**Close Tag:** specifies the end of the element `</a>`, `</div>`..

**Void/Self-closing Tag:** Does not have closing tag and content such as `<img>`, `<br>`, `<input>`, `<hr>`, `<link>`, `<meta>`.

>### Div tag:
The div stands for "division," is a block-level container that groups other HTML elements together to keep things organized on a webpage.
It is not semantic because it doesn't specify the type of context in it.

>### Inline vs Block Elements Comparison

1. Inline Elements that take width equal to their content and do not start on a new line.
2. Block elements take the full width available and always start on a new line.

![Image](https://github.com/user-attachments/assets/e3d320f6-ddd5-4847-98d2-b305c49d96da)

>### HTML List Types Comparison

![Image](https://github.com/user-attachments/assets/24348a6c-4f56-4142-9217-efaf0e3f419e)

Tables are used to display data in a tabular format.

1. Buttons are used to trigger actions.	 
2. Input is used to collect data from the user.

```html
<table>
    <tr>
        <th>Header 1</th>
        <th>Header 2</th>
        <th>Header 3</th>
    </tr>
    <tr>
        <td>Cell 1</td>
        <td>Cell 2</td>
        <td>Cell 3</td>
    </tr>
    <tr>
        <td>Cell 4</td>
        <td>Cell 5</td>
        <td>Cell 6</td>
    </tr>
</table>
```


The `<fieldset>` tag is used to group related form elements and add a border around them.
```html
<fieldset>
      <legend>Enquery</legend>
      <form action="backent.php">
        <!-- label tag is used once we click on label what we have given for a specific id (ex id="name" as we click on Name)it will directs towards our inpur -->
        <label for="name">Name:</label>
        <div>
          <input
            type="text"
            value="read only bcs we have used readonly"
<!--We use the "name" attribute in inputs to identify the form data when it is submitted to the server.-->
            name="myname"
            id="name"
            required=""
            autofocus=""
            readonly=""
            disabled=""
          />

        </div>
        <br />
        
        <!-- maxlenght => that the max lengh(number of letters that can be used) of the a text -->
        <div>Role: <input type="text" name="myrole" maxlength="90" /></div>
        <br />
        <div>Email: <input type="email" name="myemail" /></div>
        <br />
        <div>color: <input type="color" name="color" /></div>
        <br />
        <div>password: <input type="password" name="password" /></div>
        <br />
        <!-- we can give min and max number also we can use min and max in range -->
        <div>Age: <input type="number" min="10" max="55" /></div>
        <br />

        <div>Date: <input type="date" /></div>
        <br />
        <div>time: <input type="time" /></div>
        <br />
        <div>month: <input type="month" /></div>
        <br />
        <div>week: <input type="week" /></div>
        <br />
        <div>range: <input type="range" value="80" /></div>
        <br />
        <div>Datetime: <input type="datetime-local" /></div>
        <br />
        <div>CheckBox<input type="checkbox" name="tt"/>dancing</div>
        <br />
        <div><input type="checkbox" name="tt" />singing</div>
        <br />
        <div><input type="checkbox"  name="tt"/>reading</div>
        <br />
        <div>upload img:<input type="file" /></div>
        <br />
        <div>Are you eligible?: <input type="checkbox" /></div>
        <br />
        <div>Date: <input type="date" name="mydate" /></div>
        <br />
        <div>Mob number: <input type="number" name="mobno" /></div>
        <br />
        <div>
          Gender: <input type="radio" name="mygender" />Male<input
            type="radio"
            name="mygender"
            checked=""
          />Female<input type="radio" name="mygender" />Others
        </div>
        <br />
        <!-- we have to give name( mygender) same for provided items so that we can select only one item else we can select all item  -->
        <strong> Write about yourself <br /></strong
        ><textarea name="mytext" cols="50" rows="10"></textarea> <br />
        <br />
        <label for="Country">Country</label>
        <select name="" id="">
          <option value="">Please select a option</option>
          <optgroup label="Asia">
<option value="India">India</option>
<option value="Shrilanka">Shrilanka</option>
<option value="Pakistan">Pakistan</option>
          </optgroup>
          <optgroup label="Europe">
<option value="">USA</option>
<option value="">France</option>
<option value="">Germany</option>
          </optgroup>
        </select>
        <br />
        <br />
        <input type="submit" value="Submit Now" /><input
          type="reset"
          value="Reset Now"
        /><br />
        <div><br /></div>
      </form>
    </fieldset>
    <p>This is a <i>highlighted</i> text.</p>
    <p>This is an <em>important</em> word.</p>
    <p>This is a normal sentence. <small>This is smaller text.</small></p>
    <p>This is a <span style=" font-weight: bold;">highlighted</span> word.</p>

```
  >### Whitespace: 
Any sequence of whitespace characters (space, line break, tab) is treated as a single space in HTML.

>###Audio and Video tags:
```html
<video src="small.mp4.mp4" width="300px" height="300px" controls autoplay muted loop ></video>
<audio src="Dil_Keh_Raha_Hai_Dil_Se_(Meri_Yaad)_Video_Song__Adnan_Sami__Tera_Chehra(128k).m4a"></audio>
```































