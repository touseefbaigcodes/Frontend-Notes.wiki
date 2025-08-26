>### CSS:
It defines how the html elements should be displayed on the screens. It controls the color, fonts, hight, width ect. It decides the appearance of the webpage.

1. Inline Styles: This method involves adding CSS directly within the HTML tags.
2. Internal (or Embedded) Styles: You can define styles for a particular page within the <style> tags in the <head> section. 
3. External Styles: Styles are defined in a separate .css file and then linked to the HTML document.
```html
<head>
     <link rel="stylesheet" href="style.css" />
</head>
```
>### Different Types of CSS Selectors
1. Universal Selector: It targets every element on the page. 
```html 
<head> * {
    font-family: Arial, sans-serif;
}
</head>
```
#Css Variables: reusable values defined with a --name that can be used throughout CSS using var(--name), making styles easier to manage, update, and maintain.
```css
:root {
  --main-color: blue;   /* variable definition */
}

p {
  color: var(--main-color); /* variable usage */
}

```

2. Element (or Type) Selector: Targets all instances of a specific element type.
3. ID Selector: Targets a specific element based on its id attribute. 
4. Class Selector: Targets elements based on their class attribute. 
5. Child Selector: Targets direct children of a specified element.
```html
#gallery > p {
    font-weight: bold;
} 
```
6. Descendant Selector: Targets all nested elements (or descendants) that match the specified selector, not just direct children.
```html
#container div {
border: 1px solid black;
}
```
7. Pseudo-selectors/pseudo-classes:  allow us to style elements based on their certain state.
```html
<div>
| Pseudo-Class          | Description                                                                    
|-----------------------|---------------------------------------------------------------------------------|
| `:active`             | Targets elements currently being activated by the user (e.g., clicked links).   | 
| `:focus`              | Highlights the currently focused element, commonly used with form fields.       |
| `:hover`              | Styles an element when a user hovers over it with their cursor.                 | 
| `:link`               | Targets hyperlinks that haven't been visited by the user.                       | 
| `:visited`            | Selects links that have been visited by the user.                               | 
| `:checked`            | Targets checked elements like radio buttons or checkboxes.                      |
| `:first-child`        | Targets the first child element inside a parent element.                        | 
| `:last-child`         | Selects the last child element within a parent.                                 |
| `:nth-child(n)`       | Styles elements based on their position within a parent element.                | 
| `:disabled`           | Targets disabled form controls.                                                 |
| `:enabled`            | Targets enabled form controls.                                                  | 
| `:not(selector)`      | Selects elements that do not match a specified selector.                        | 
<div>
```
>### Pseudo-elements in CSS
Allows to style certain parts of a document, or to virtually insert content into the document, without altering the actual HTML structure.

```html
<div id="gallery">
    <p>
        <a href="https://www.google.com">Google</a>
    </p>
    <p>
        <a href="https://www.yahoo.com">Yahoo</a>
    </p>
</div>

#gallery {
    color: black;
}

#gallery p::first-letter {
    font-size: 20px;
    color: red;
}

#gallery a:hover::before {
    content: "→ ";
    color: green;
}

```
```html
<div>
| Pseudo-Element      | Description                                                                                             |
|---------------------|------------------------------------------------------------------------------------                     |
| `::before`          | Inserts virtual content before an element's actual content. Typically used with the `content` property. | 
| `::after`           | Inserts virtual content after an element's content. Often used with the `content` property.             | 
| `::first-letter`    | Targets the first letter of block-level elements, useful for drop cap styling.                          | 
| `::first-line`      | Applies styles to the first line of text within block-level elements.                                   | 
<div>
```
>### Box Model
Describes the structure of the element on the webpage. It consists 4 components including
1. Content : it is actual content of a element.
2. Padding : It creates space between content and border of the element.
3. Border: it is boundary of the element.
4. Margin: Margin is the space outside an element’s border. It is used to create space between elements on a web page.

Margin is the space outside an element’s border. It is used to create space between elements on a web page.

>### Flexbox
Technique used to create flexible and responsive designs by aligning and distributing space among elements without using floats or positioning.

How: It uses a flex container lets us control the layout of its child elements using properties like justify-content, align-items, and flex-direction

It is 1D because at a time we can align items either in rows or columns.

1. **Container Properties**: These are set on the flex container.
```html
<div>
| Property      | Description                                                                                | Values                                  |
|---------------|--------------------------------------------------------------------------------------------|-----------------------------------------|
|display        |Initiates the flex context, allowing use of Flexbox properties.                             |flex, inline-flex|
|flex-direction |Defines the direction of the main axis, controlling the flow of flex items.                 |row, row-reverse, column, column-reverse |
|flex-wrap      |Determines whether flex items should wrap onto multiple lines when there isn’t enough space.|nowrap, wrap, wrap-reverse|
|justify-content|Aligns items along the main axis within the container.                                      |flex-start/end, center, space-between/around/evenly|
|align-items    |Aligns items along the cross axis within the container.                                     |flex-start/end, center, baseline, stretch|
|align-content  |Aligns lines of flex items when there is extra space on the cross axis.                     |flex-start/end, center, space-between/around/evenly|

</div>
```

```html
<div>
.container {
  display: flex;
  ...
  gap: 10px;
  gap: 10px 20px; /* row-gap column gap */
  row-gap: 10px;
  column-gap: 20px;
}
</div>
```

![Image](https://github.com/user-attachments/assets/592ada0a-f762-4236-8c21-de6c16da19ed) ![Image](https://github.com/user-attachments/assets/d6aa24f1-880e-44e0-922a-49b37e12d56d)

2. **Item Properties**: These are set on the flex items.
```html
<div>
| Property         | Description                                                                      | Values                                         |
|------------------|----------------------------------------------------------------------------------|------------------------------------------------|
| |
| `align-self`     | Allows an individual flex item align within the flex container.                  |auto,flex-start,flex-end,center,baseline,stretch|
| `order`          | Specifies the order of the flex item within the container.                       |Integer values, e.g., `0` (default), 1,2,3..... |
| `flex-basis`     | Sets the initial main size of a flex item before any space distribution          | `auto`, `length`, `percentage`                 |
| `flex-grow`      | Specifies how much a flex item will grow relative to the rest of the flex items  | Integer values, e.g., `0` (default), 1,2,3.....|
| `flex-shrink`    | Specifies how much a flex item will shrink relative to the rest of the flex items| Integer values, e.g., `0` (default), 1,2,3.....|
</div>
```

**Opacity** 
```html
<div>
| Property           | Description                                    | Values                                                   |
|--------------------|------------------------------------------------|----------------------------------------------------------|
| `opacity `         |Determines the transparency level of an element | Range from 0.0 (fully transparent) to 1.0 (fully opaque) | 
| `line-height`      | Determines the height of a line box.           | `normal`, Number values, Units like `px`, `em`           |
| `text-align`       | Aligns the inline content, such as text.       | `start`, `end`, `left`, `right`, `center`, `justify`     |
| `text-decoration`  | Adds decorative lines to text.                 | `none`, `underline`, `overline`, `line-through`          |
| `text-transform`   | Controls the capitalization of text.           | `capitalize`, `uppercase`, `lowercase`, `none`           |
| `word-spacing`     | Adjusts the space between words.               | Units like `px`, `em`, `rem`                             |
| `text-shadow`      | Adds shadow effects to the text.               | `color`, `offset-x`, `offset-y`, `blur-radius`           |
| `text-wrap`        | *(Non-standard)* Specifies line breaking rules.| `normal`, `none`, `break-word`                           |
</div>
```
```html
<div>
| Property            | Description                                                   | Values                                                   |
|---------------------|---------------------------------------------------------------|----------------------------------------------------------|
| `background-color`  | Defines the solid background color of an element.             | Any valid color value (HEX, RGB, HSL, color names)       | 
| `background-image`  | Sets an image or gradient as the element's background.        | `none`, `url(path_to_image)`                             | 
| `background-position` | Specifies the starting position of the background image.    | `top left`, `center center`, `10px 20px`                 | 
| `background-repeat` | Determines if/how the background image will repeat.           | `repeat`, `repeat-x`, `repeat-y`, `no-repeat`            |
| `background-attachment` | Specifies if the background image scrolls with content or remains fixed. | `scroll`, `fixed`, `local`                |
| `background-size`   | Indicates the size of the background images.                  | `cover`, `contain`, `50% 50%`                            |
</div>
```

```html
<div>
| Property      | Description                                                      | Values                                                          |
|---------------|------------------------------------------------------------------|-----------------------------------------------------------------|
| `position`    | Determines the positioning method used for an element.           | `static`, `relative`, `absolute`, `fixed`, `sticky`             |
| `float`       | Specifies how an element should float.                           | `none`, `left`, `right`                                         |
| `clear`       | Decides whether to float a element on its both sides.            | `none`, `left`, `right`, `both`                        |
| `display`     | Dictates the display box type of an element.                     | `inline`, `block`, `inline-block`, `table`, `table-row`, `table-|
| `visibility`  | Defines if an element is visible.                                | `visible`, `hidden`, `collapse`                                 |
| `overflow`    | Controls what happens to content that overflows its box.         | `visible`, `hidden`, `scroll`, `auto`                           |
</div>
```

- Gradients allow for **smooth transitions** between multiple colors, enhancing visual appeal. CSS provides options for both linear gradients, where colors shift side-by-side, and radial gradients, where colors transition in a circular pattern, enabling diverse styling possibilities.

Position Property:
```html
<div>
| Position Value | Description                                                                                                                           |
|----------------|-------------------------------------------------------------------------------------------------------------------------------        |
| `Static`       | The default position. Elements are ordered as they appear in the HTML document.                                                       |
| `Relative`     | Elements are positioned relative to their normal position, original position reserved.                                                |
| `Absolute`     | Elements are positioned relative to their closest positioned ancestor. Original position is not reserved                              |
| `Fixed`        | Stick to the screen (viewport), even when scrolling.                                                                                  |
| `Sticky`       | The element scrolls like normal at first, but when it reaches a certain position it sticks and stays fixed in place until its parent ends.|
</div>
```
An absolutely positioned element is placed relative to its nearest positioned ancestor (an element with position: relative, absolute, fixed, or sticky). But if no such ancestor exists, and an ancestor has transform, filter, or perspective, then it will be positioned relative to that ancestor, even if it doesn't have any position set.

Display Property:
```html
<div>
| Display Value      | Description                                                                                                                              |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `Inline`           |Inline elements take up only as much width as their content needs. Cannot set width or height on them — those properties are ignored      |
| `Block`            |Block elements always start on a new line and takes up the full width of their parent by default.                                         |
| `Inline-block`     |Element behaves like both inline and block elements — it does not start on a new line, but you can set its width and height.              | 

|box-sizing:border-box  |Width = content + padding + border (all included in the specified width). if w=100px, p=10px, b=10px then 'w' of the                   |
|                       |content will be 60px and p and b remains same                                                                                               |
| content-box (default) |Width = content only. Padding and border are added on top.                                                                             | 
</div>
```

#### Animations

CSS animations allows you to smoothly change CSS properties over time — like movement, color change ect.
@keyframes : defines what changes and when.

Core Animation Properties
```html
<div>
| Property                    | Description                                               | Values                                                |
|-----------------------------|-----------------------------------------------------------|-------------------------------------------------      |
| `animation`                 | Shorthand to set multiple animation properties at once.   | animation-name/duration/timing-function/delay/        | 
|                                                                                         |iteration-count/direction/fill-mode/play-state         |

| `animation-name`            | Names the animation for reference.                        | `string` (name of the keyframes)                      |
| `animation-duration`        | Specifies how long the animation takes for a single cycle.| `time` (e.g., `2s`, `200ms`)                          |
| `animation-timing-function` | Describes the pacing of the animation.                    | `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`|
| `animation-delay`           | Sets a delay before the animation starts.                 | `time`                                                |
| `animation-iteration-count` | Dictates how many times the animation plays.              | `number` or `infinite`                                |
| `animation-direction`       | Determines the direction of the animation.                | `normal`, `reverse`, `alternate`, `alternate-reverse` |
| `animation-fill-mode`       | Defines what values are applied before/after the animation| `none`, `forwards`, `backwards`, `both`               |
| `animation-play-state`      | Determines whether the animation is running or paused.    | `running`, `paused`                                   |
</div>
```
HTML:

```html
<div id="box">
  <p>I'm the box.</p>
</div>
```

CSS:

```css
@keyframes change_background {
  0% {
	background-color: #3D9970;
  }
  50% {
	background-color: #85144b;
  }
  100% {
	background-color: #3D9970;
  }
}

#box {
  background-color: #3D9970;
  width: 100px;
  height: 100px;
  text-align: center;
  animation: change_background 3s infinite;
}
```

<p align="center">
  <img src="https://user-images.githubusercontent.com/37275728/185173016-a44f199e-1595-40f5-9f27-3a12c9302bec.gif" width=400 />
</p>

The animation changes the background color of the box from <code>#3D9970</code> to <code>#85144b</code> and back again. It repeats every 3 seconds and runs forever.

To create CSS animations, you'll define `@keyframes` that set the styling for different stages or "frames" of the animation. These `@keyframes` can be referenced using the `animation-name` property.

```css
@keyframes slideIn {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0);
  }
}
```

In the example above, an animation named slideIn moves an element from off the screen (-100%) to its natural position (0). Using the animation property, you can then apply this animation to an element:

```css
element {
  animation: slideIn 2s ease-in-out;
}
```

This CSS rule applies the slideIn animation to the element over a 2-second duration with an ease-in-out timing function. The possibilities are vast—allowing for rich, interactive, and engaging web designs.

#### 2D/3D Transform

In modern web design, the ability to animate and transform elements has become a staple. CSS offers a powerful suite of properties to apply 2D and 3D transformations to elements, granting designers and developers the capacity to change an element's position, size, and orientation in creative ways.
```html
<div>
| Property      | Description                                          | Example Values                                             |
|---------------|------------------------------------------------------|------------------------------------------------------------|
| translate     | Moves an element along the X and/or Y axis           | translate(50px, 100px), translateX(10%), translateY(-20px) |
| scale         | Resizes the element (width and height)               | scale(1.2), scaleX(2), scaleY(0.5)                         |
| rotate        | Rotates the element around a point (default center)  | rotate(45deg), rotate(-90deg)                              |
| skew          | Skews the element along X and/or Y axis              | skew(30deg, 10deg), skewX(20deg)                           |
| matrix        | Applies a 2D transformation matrix                   | matrix(a, b, c, d, e, f)                                   |
| perspective   | Adds perspective depth to a 3D transform             | perspective(500px)                                         |
| rotate3d      | Rotates around a given 3D vector                     | rotate3d(1, 1, 0, 45deg)                                   |
| scale3d       | Scales in 3D along X, Y, and Z                       | scale3d(1, 2, 1)                                           |
| translate3d   | Translates in 3D space                               | translate3d(100px, 50px, 200px)                            |
| skewX / skewY | Skews element on X or Y axis individually            | skewX(15deg), skewY(10deg)                                 |                  
</div>
```
HTML:

```html
<div id="box">
  <p>I'm the box.</p>
</div>
```

CSS:

```css
#box {
  background-color: #3D9970;
  width: 100px;
  height: 100px;
  text-align: center;
  transform: rotate(45deg) translate(100px, 0);
}
```

<p align="center">
  <img src="https://user-images.githubusercontent.com/37275728/185172969-8d99490a-e757-416d-8f3e-254594462cdd.PNG" width=400 />
</p>

The box element is rotated by 45 degrees first, then translated to the right by 100 pixels. 

Additional Insights:

- Transformations in CSS encompass various **operations** such as moving (`translate`), scaling (`scale`), rotating (`rotate`), and skewing (`skew`). These can be implemented in both 2D and 3D spaces, allowing for versatile adjustments like revolving an element around its X-axis with `rotateX` in 3D.
- By default, transformations are based around the **center** of an element. The `transform-origin` property, however, lets you change this pivot point, enabling transformations around specific points such as a corner, which can be especially useful for precise rotation effects.
- In 3D transformations, both `transform-style` and `perspective` play important roles by introducing **depth**. The `transform-style` property allows child elements to be placed in 3D space, while `perspective` adds a realistic depth effect, making the 3D transformations more visually engaging.
- The `backface-visibility` property controls the **visibility** of an element’s reverse side in 3D space. This feature is useful when, for example, you want to hide the back side of a card during a flip animation, keeping only the front view visible to the user.

#### Transition

Transitions in CSS provide a way to control animation speed when changing CSS properties. Instead of having property changes take effect instantly, you can cause the changes to take place over a period of time. This makes for a smoother visual experience and can add a touch of dynamism to web designs.
```html
<div>
| Property                | Description                                                                        | Values                                    |
|-------------------------|------------------------------------------------------------------------------------|--------------------------------------     |
| `transition`            | Shorthand                                  |transition-property,transition-duration,transition-timing-function,transition-delay| 
| `transition-property`   | Specifies the CSS property to which the transition is applied.  |none, all, Specific property names(e.g.,`opacity`,`transform`)| 
| `transition-duration`   | Defines the duration of the transition effect.                            | `time` (e.g., `0.5s`, `300ms`)                     |
| `transition-timing-function` | Describes how intermediate values are calculated during a transition.| `linear`, `ease`, `ease-in`, `ease-out`            |
                                                                                                      |, `ease-in-out`, cubic-bezier values                |
| `transition-delay`      | Specifies a delay before the transition starts.                           | `time` (e.g., `0.2s`)                              |
</div>
```
HTML:

```html
<div id="box">
  <p>I'm the box.</p>
</div>
```

CSS:

```css
#box {
  background-color: #3D9970;
  width: 100px;
  height: 100px;
  text-align: center;
  transition: width 5s, height 5s, background-color 10s;
}

#box:hover {
  width: 200px;
  height: 200px;
  background-color: #FF4136;
}
```

<p align="center">
  <img src="https://user-images.githubusercontent.com/37275728/185173067-7bbce7ec-c113-4649-bd22-cd6d5d5e37b2.gif" width=400 />
</p>

Additional Insights:

- Transition properties default to applying to **all** properties, but you can specify particular ones for animation, such as `opacity` or `background-color`. Specifying individual properties can help focus the transition effect on just the intended elements.
- The **duration** of a transition defines its length, with longer durations making the effect more noticeable and shorter durations providing a quick, snappy response, which can enhance the feel of user interactions.
- A transition’s **timing function** dictates its acceleration curve, determining how it speeds up or slows down over time. Custom values like `cubic-bezier` allow you to create unique timing curves that suit specific design needs.
- If you need a transition to start after a **delay**, the `transition-delay` property allows you to set a waiting period before the transition begins. This can be particularly useful when animating sequences where multiple elements transition one after another for a cascading effect.

### Responsive Design

Responsive design ensures that websites adapt and render optimally across a variety of devices. It aims to offer a consistent user experience from the smallest mobile device to the largest desktop monitor.

#### CSS Grid System : A 2D layout system, more powerful than Flexbox, that creates layouts with rows and columns.

```css

        .container{
            display: grid;
    
            grid-template-rows: 100px 150px 200px;
           grid-template-columns: 100px 150px 200px;

            grid-template-rows: 100px auto 200px;
             grid-template-columns: 100px 150px auto;
    
               grid-template-rows: 100px 3fr 2fr;
              grid-template-columns: 1fr 200px 3fr;

              /* minmax function works only works "grid-template-columns" property with fr units. it won't work on normal units like px, em, pc ect. */
              grid-template-columns: 1fr minmax(100px, 200px) 1fr;
    
            grid-template-rows: repeat(3, 100px); 
            grid-template-columns: repeat(2, 100px);

            grid-template-columns: repeat(auto-fit, 300px);
            
             grid-template-areas: 
            'navbar navbar navbar'
            'section section section'
            'footer footer footer';


            /* grid-gap: (row) (column); to give row and column gap  */
            grid-gap: 2rem 1rem;
            height: 1000px;
            border: 2px solid red;
        }
    
        .item{
            border: solid black;
            background-color: #643838;
        }
```

#### Media Queries

Media queries are the backbone of responsive design. They allow developers to apply styles based on the device characteristics. For instance, different styles can be applied depending on the device's screen width, height, orientation, and more.

Let's say we want to create a button that changes its color depending on the screen size.

HTML:

```html
<button id="button">Click me!</button>
```

CSS:

```css
1. #button {
  background-color: #3D9970;
  width: 100px;
  height: 100px;
  text-align: center;
}

@media(max-width: 600px) {
  #button {
	background-color: #FF4136;
  }
}

2. /* Extra small phones (portrait) */
@media (max-width: 480px) {
  /* Styles for very small phones */
}

/* Small phones */
@media (max-width: 600px) {
  /* Styles for small to medium phones */
}
/* Tablets (portrait) */
@media (min-width: 601px) and (max-width: 768px) {
  /* Styles for portrait tablets */
}
/* Small laptops */
@media (min-width: 1025px) and (max-width: 1280px) {
  /* Styles for small laptops */
}
/* Desktops */
@media (min-width: 1281px) {
  /* Styles for large desktops */
}

```

<p align="center">
  <img src="https://user-images.githubusercontent.com/37275728/185173675-ced1fce4-8ab2-4b11-8672-e75ec79f0663.gif" width=400 />
</p>