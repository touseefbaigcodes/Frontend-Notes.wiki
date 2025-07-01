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

| Pseudo-Class          | Description                                                                     | MDN Documentation                                                                                  |
|-----------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `:active`             | Targets elements currently being activated by the user (e.g., clicked links).   | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:active)                               |
| `:focus`              | Highlights the currently focused element, commonly used with form fields.       | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus)                                |
| `:hover`              | Styles an element when a user hovers over it with their cursor.                 | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)                                |
| `:link`               | Targets hyperlinks that haven't been visited by the user.                       | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:link)                                 |
| `:visited`            | Selects links that have been visited by the user.                               | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:visited)                              |
| `:checked`            | Targets checked elements like radio buttons or checkboxes.                      | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:checked)                              |
| `:first-child`        | Targets the first child element inside a parent element.                        | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:first-child)                          |
| `:last-child`         | Selects the last child element within a parent.                                 | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:last-child)                           |
| `:nth-child(n)`       | Styles elements based on their position within a parent element.                | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child)                            |
| `:disabled`           | Targets disabled form controls.                                                | [MDN Docs for `:disabled`](https://developer.mozilla.org/en-US/docs/Web/CSS/:disabled)             |
| `:enabled`            | Targets enabled form controls.                                                 | [MDN Docs for `:enabled`](https://developer.mozilla.org/en-US/docs/Web/CSS/:enabled)               |
| `:not(selector)`      | Selects elements that do not match a specified selector.                        | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:not)                                  |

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
| Pseudo-Element      | Description                                                                        | MDN Documentation                                                                                   |
|---------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `::before`          | Inserts virtual content before an element's actual content. Typically used with the `content` property. | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/::before)                               |
| `::after`           | Inserts virtual content after an element's content. Often used with the `content` property. | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/::after)                                |
| `::first-letter`    | Targets the first letter of block-level elements, useful for drop cap styling.     | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/::first-letter)                         |
| `::first-line`      | Applies styles to the first line of text within block-level elements.              | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/::first-line)                           |

>### Box Model
Describes the structure of the element on the webpage. It consists 4 components including
1. Content : it is actual content of a element.
2. Padding : It creates space between content and border of the element.
3. Border: it is boundary of the element.
4. Margin: Margin is the space outside an element’s border. It is used to create space between elements on a web page.

Margin is the space outside an element’s border. It is used to create space between elements on a web page.

>### Felxbox
Technique used to create flexible and responsive designs by aligning and distributing space among elements without using floats or positioning.

How: It uses a flex container lets us control the layout of its child elements using properties like justify-content, align-items, and flex-direction

1. **Container Properties**: These are set on the flex container.

| Property           | Description                                                                                              | Values                                                                            |
|--------------------|----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| `display`          | Initiates the flex context, allowing use of Flexbox properties.                                          | `flex`, `inline-flex`                                                             |
| `flex-direction`   | Defines the direction of the main axis, controlling the flow of flex items.                              | `row`, `row-reverse`, `column`, `column-reverse`                                  |
| `flex-wrap`        | Determines whether flex items should wrap onto multiple lines when there isn’t enough space.             | `nowrap`, `wrap`, `wrap-reverse`                                                  |
| `justify-content`  | Aligns items along the main axis within the container.                                                   | `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly` |
| `align-items`      | Aligns items along the cross axis within the container.                                                  | `flex-start`, `flex-end`, `center`, `baseline`, `stretch`                         |
| `align-content`    | Aligns lines of flex items when there is extra space on the cross axis.   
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

| Property         | Description                                                                                     | Values                                                    |
|------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| `flex`           | Shorthand for setting `flex-grow`, `flex-shrink`, and `flex-basis`.                             | `none`, `auto`, `<flex-grow> <flex-shrink> <flex-basis>`  |
| `align-self`     | Allows an individual flex item to override the container’s `align-items` property.              | `auto`, `flex-start`, `flex-end`, `center`, `baseline`, `stretch` |
| `order`          | Specifies the order of the flex item within the container.                                      | Integer values, e.g., `0` (default), `1`, `-1`, etc.      |
| `flex-basis`     | Sets the initial main size of a flex item before any space distribution by `flex-grow` and `flex-shrink`. | `auto`, `length`, `percentage`                            |
| `flex-grow`      | Specifies how much a flex item will grow relative to the rest of the flex items.                | Integer values, e.g., `0` (default), `1`, `2`, etc.       |
| `flex-shrink`    | Specifies how much a flex item will shrink relative to the rest of the flex items.              | Integer values, e.g., `1` (default), `0`, etc.            |



**Opacity** 

| Property   | Description                                                      | Values                                   |
| `opacity `  | Determines the transparency level of an element. | Range from 0.0 (fully transparent) to 1.0 (fully opaque)
-- | -- | --

| `line-height`      | Determines the height of a line box.                                         | `normal`, Number values, Units like `px`, `em`                                          |
| `text-align`       | Aligns the inline content, such as text.                                     | `start`, `end`, `left`, `right`, `center`, `justify`                                    |                                   
| `text-decoration`  | Adds decorative lines to text.                                               | `none`, `underline`, `overline`, `line-through`                                         | 
| `text-transform`   | Controls the capitalization of text.                                         | `capitalize`, `uppercase`, `lowercase`, `none`                                          |
| `word-spacing`     | Adjusts the space between words.                                             | Units like `px`, `em`, `rem`                                                            |
| `text-shadow`      | Adds shadow effects to the text.                                             | `color`, `offset-x`, `offset-y`, `blur-radius`                                          | 
| `text-wrap`        | *(Non-standard)* Specifies line breaking rules.                              | `normal`, `none`, `break-word`                                                          |

| Property            | Description                                                   | Values                                                   | MDN Documentation                                                                                             |
|---------------------|---------------------------------------------------------------|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| `background-color`  | Defines the solid background color of an element.             | Any valid color value (HEX, RGB, HSL, color names)       | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/background-color)                                 |
| `background-image`  | Sets an image or gradient as the element's background.        | `none`, `url(path_to_image)`                             | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image)                                 |
| `background-position` | Specifies the starting position of the background image.    | `top left`, `center center`, `10px 20px`                 | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/background-position)                              |
| `background-repeat` | Determines if/how the background image will repeat.           | `repeat`, `repeat-x`, `repeat-y`, `no-repeat`            | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/background-repeat)                                |
| `background-attachment` | Specifies if the background image scrolls with content or remains fixed. | `scroll`, `fixed`, `local`              | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/background-attachment)                            |
| `background-size`   | Indicates the size of the background images.                  | `cover`, `contain`, `50% 50%`                            | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size)                                  |


| Property      | Description                                                      | Values                                                                                 | MDN Documentation                                                                                     |
|---------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| `position`    | Determines the positioning method used for an element.           | `static`, `relative`, `absolute`, `fixed`, `sticky`                                    | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/position)                                  |
| `float`       | Specifies how an element should float.                           | `none`, `left`, `right`                                                                | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/float)                                     |
| `clear`       | Sets which sides of an element will not be adjacent to floating elements. | `none`, `left`, `right`, `both`                                                | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/clear)                                     |
| `display`     | Dictates the display box type of an element.                     | `inline`, `block`, `inline-block`, `table`, `table-row`, `table-cell`, `none`          | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/display)                                   |
| `visibility`  | Defines if an element is visible.                                | `visible`, `hidden`, `collapse`                                                       | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/visibility)                                |
| `overflow`    | Controls what happens to content that overflows its box.         | `visible`, `hidden`, `scroll`, `auto`                                                 | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)                                  |

- Gradients allow for **smooth transitions** between multiple colors, enhancing visual appeal. CSS provides options for both linear gradients, where colors shift side-by-side, and radial gradients, where colors transition in a circular pattern, enabling diverse styling possibilities.

Position Property:

| Position Value | Description                                                                                                                   |
|----------------|-------------------------------------------------------------------------------------------------------------------------------|
| `Static`       | The default position. Elements are ordered as they appear in the HTML document.                                               |
| `Relative`     | Elements are positioned relative to their normal position but do not affect the position of adjacent elements.                |
| `Absolute`     | Elements are positioned relative to their closest positioned ancestor. If none exists, it is relative to the initial container. |
| `Fixed`        | Positioned relative to the viewport, so the element stays fixed even during scrolling.                                        |
| `Sticky`       | A hybrid of relative and fixed. The element behaves as relative until a given scroll point, after which it acts as fixed.     |

Display Property:

| Display Value   | Description                                                                                                                                                           |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Inline`        | Elements are in line with adjacent elements. Respects left/right margins and padding, but not top/bottom. Width and height cannot be set.                             |
| `Block`         | Elements form a block, breaking onto a new line. They respect all margins and padding and occupy the full width by default.                                           |
| `Inline-block`  | Elements are inline but can have properties like block elements, such as width and height. Useful for buttons or items in a horizontal navigation.                    |

#### Animations

CSS animations allow elements to transition between styles over a set duration and through specified keyframes. This means an element can smoothly shift from one style to another over a given time period.

Core Animation Properties

| Property                  | Description                                                             | Values                                                                                               | MDN Documentation                                                                                             |
|---------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| `animation`               | Shorthand to set multiple animation properties at once.                | `animation-name`, `animation-duration`, `animation-timing-function`, `animation-delay`, `animation-iteration-count`, `animation-direction`, `animation-fill-mode`, `animation-play-state` | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation)                                         |
| `animation-name`          | Names the animation for reference.                                      | `string` (name of the keyframes)                                                                     | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-name)                                   |
| `animation-duration`      | Specifies how long the animation takes for a single cycle.              | `time` (e.g., `2s`, `200ms`)                                                                         | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-duration)                               |
| `animation-timing-function` | Describes the pacing of the animation.                                | `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`                                               | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function)                        |
| `animation-delay`         | Sets a delay before the animation starts.                               | `time`                                                                                               | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-delay)                                  |
| `animation-iteration-count` | Dictates how many times the animation plays.                          | `number` or `infinite`                                                                               | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-iteration-count)                        |
| `animation-direction`     | Determines the direction of the animation.                              | `normal`, `reverse`, `alternate`, `alternate-reverse`                                                | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-direction)                              |
| `animation-fill-mode`     | Defines what values are applied before/after the animation.             | `none`, `forwards`, `backwards`, `both`                                                              | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-fill-mode)                              |
| `animation-play-state`    | Determines whether the animation is running or paused.                  | `running`, `paused`                                                                                  | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-play-state)                             |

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

| Property              | Description                                                                          | Values                                                                                       | MDN Documentation                                                                                               |
|-----------------------|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `transform`           | Applies a 2D or 3D transformation to an element.                                     | `none`, `matrix`, `translate`, `translateX`, `translateY`, `scale`, `rotate`, `skew`, `perspective`, and 3D variants such as `translate3d`, `rotate3d`, etc.  | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)                                          |
| `transform-origin`    | Defines the point around which a transformation is applied.                          | `origin-x origin-y origin-z` (e.g., `50% 50%` or `center center`)                             | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-origin)                                   |
| `transform-style`     | Specifies how nested elements are rendered in 3D space.                              | `flat`, `preserve-3d`                                                                        | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-style)                                    |
| `perspective`         | Determines the distance between the viewer and the z=0 plane, affecting 3D transformations. | `length` (e.g., `1000px`)                                                                     | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/perspective)                                        |
| `perspective-origin`  | Establishes the origin for the perspective property.                                 | `length` or percentage (e.g., `50% 50%`)                                                     | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/perspective-origin)                                 |
| `backface-visibility` | Defines whether the back face of an element is visible when turned towards the viewer.| `visible`, `hidden`                                                                          | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/backface-visibility)                               |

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

| Property                | Description                                                                        | Values                                                                                                    | MDN Documentation                                                                                             |
|-------------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| `transition`            | Shorthand for setting multiple transition properties at once.                      | `[ transition-property, transition-duration, transition-timing-function, transition-delay ]`              | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transition)                                        |
| `transition-property`   | Specifies the CSS property to which the transition is applied.                     | `none`, `all`, Specific property names (e.g., `opacity`, `transform`)                                     | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-property)                               |
| `transition-duration`   | Defines the duration of the transition effect.                                     | `time` (e.g., `0.5s`, `300ms`)                                                                            | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-duration)                              |
| `transition-timing-function` | Describes how intermediate values are calculated during a transition.         | `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, cubic-bezier values                               | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function)                       |
| `transition-delay`      | Specifies a delay before the transition starts.                                    | `time` (e.g., `0.2s`)                                                                                     | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-delay)                                 |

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

#### Responsive Grid vs. Fluid Grid

- A responsive grid uses a **fixed** grid system, commonly based on a 12-column layout, with specific breakpoints in pixels to accommodate different screen sizes. At these breakpoints, the design may shift to a new column arrangement or selectively hide or show certain elements for optimal display.
- Fluid grids offer **greater flexibility** than responsive grids by using percentages to define element widths. This approach allows elements to continuously adjust in size relative to their parent container, enabling them to expand and contract smoothly as the viewport changes.

Recommended Number of Columns:

| Device Type | Number of Columns |
|-------------|--------------------|
| Desktop     | 12 columns         |
| Tablet      | 8 columns          |
| Mobile      | 4 columns          |

#### Mobile First Design

Adopting a **Mobile First** design strategy means building the initial design for the smallest screens (mobile devices) and then progressively enhancing the design for larger screens. This methodology ensures that mobile users receive only the essential features and content, helping improve performance and user experience on slower networks.

#### Media Queries

Media queries are the backbone of responsive design. They allow developers to apply styles based on the device characteristics. For instance, different styles can be applied depending on the device's screen width, height, orientation, and more.

Let's say we want to create a button that changes its color depending on the screen size.

HTML:

```html
<button id="button">Click me!</button>
```

CSS:

```css
#button {
  background-color: #3D9970;
  width: 100px;
  height: 100px;
  text-align: center;
}

@media screen and (max-width: 600px) {
  #button {
	background-color: #FF4136;
  }
}
```

<p align="center">
  <img src="https://user-images.githubusercontent.com/37275728/185173675-ced1fce4-8ab2-4b11-8672-e75ec79f0663.gif" width=400 />
</p>


| Rule       | Description                                   | Usage Examples                                                                                         | MDN Documentation                                                                                     |
|------------|-----------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| `@media`   | The heart of media queries in CSS. It allows for styles to be applied based on specific conditions, such as screen size or orientation. | `screen`, `print`, `all`, `min-width`, `max-width`, `orientation: portrait`, `orientation: landscape` | [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/@media)                                    |






















