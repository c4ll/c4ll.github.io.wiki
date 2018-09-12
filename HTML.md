# HTML Hypertext Markup Language

## Table of Content
1. [Introduction](#1-introduction)
2. [Tools](#2-tools)
3. [Syntax and Grammar](#3-syntax-and-grammar)
4. [Typography](#4-typography)
5. [Link](#5-link)
6. [Graphic and Video](#6-graphic-and-video)
7. [Table](#7-table)
8. [Form](#8-form)
9. [Topography](#9-topography)
10. [HTML5](#10-html5)
11. [Accessibility](#11-accessibility)
12. [Project](#12-project)

## 1. Introduction

1. **Definition**

    > Hypertext Markup Language (HTML) is the standard markup language
    > for creating web pages and web applications. 

    > With Cascading Style Sheets (CSS) and JavaScript, 
    > it forms a triad of cornerstone technologies for the World Wide Web.

2. **Real World Examples**
    > [www.facebook.com](www.facebook.com)  
    > [www.google.com](www.google.com)  
    > [www.instagram.com](www.instagram.com)  
    > [www.youtube.com](www.youtube.com)

3. **Map of Technology**
![Image of HTML, CSS and JavaScript](https://raw.githubusercontent.com/c4ll/c4ll.github.io/master/assets/images/html-css-javascript-layer.png)

[^ top](#table-of-content)

## 3. Syntax and Grammar

1. **Structure and Hierarchy**
    ```html
    <!DOCTYPE html>
    <html>
        <head>
            <title>This is a title</title>
        </head>
        <body>
            <h4>Full Stack Developer Road Map</h4>
            <h5>Backend Developer</h5>
            <h5>Frontend Developer</h5>
            <h5>Digital Marketing</h5>
        </body>
    </html>
    ```
    > #### Full Stack Developer Road Map
    > ##### Backend Developer
    > ##### Frontend Developer
    > ##### Digital Marketing

2. **Tags**
     
    ```html
    <!-- These are example of paired tags -->
    <h1>This is a heading 1</h1>
    <p>This is a paragraph</p>
    ```

    ```html
    <!-- These are example of unpaired tags -->
    <img>
    <br>
    <hr>

    <!-- These are example of unpaired tags too -->
    <img />
    <br />
    <hr />
    ```

    ```html
    <!-- These are example of nested tags -->
    <p>
        <img src="doraemon.jpg">
    </p>
    ```

2. **Tag's attributes**

    ```html
    <!-- These are tags with attributes -->
    <p class="blue">...</p>
    <img src="doraemon.jpg" alt="This is image of Doraemon">
    ```

3. **Comment**
    ```html
    <!DOCTYPE html>
    <html>
        <head>
            <title>This is a title</title>
        </head>
        <body>
            <!-- This is one line comment -->
            <p>This is first paragraph.</p>

            <!-- 
            This is multiple line comment 
            This is multiple line comment 
            -->
            <p>This is second paragraph.</p>
         </body>
    </html>
    ```

[^ top](#table-of-content)

## 4. Typography

1. **Heading**
 
    ```html
    <!-- These are headings -->
    <h1>H1 Heading 1</h1>
    <h2>H2 Heading 2</h2>
    <h3>H3 Heading 3</h3>
    <h4>H4 Heading 4</h4>
    <h5>H5 Heading 5</h5>
    <h6>H6 Heading 6</h6>
    ```

    > # H1 Heading 1
    > ## H2 Heading 2
    > ### H3 Heading 3
    > #### H4 Heading 4
    > ##### H5 Heading 5
    > ###### H6 Heading 6

2. **Paragraph**

    ```html
    <!-- This is a paragraph -->
     <p>TML was made by the World Wide Web Consortium (W3C). There are 
        several versions of HTML. As of September 2018,  the current 
        standard of HTML is dubbed HTML 5 and is specifically at version 5.2.</p>
    ```
    > TML was made by the World Wide Web Consortium (W3C). There are several versions of HTML. As of September 2018, the current standard of HTML is dubbed HTML 5 and is specifically at version 5.2.

3. **List**

    ```html
    <!-- This is an example of ordered list -->
    <ol>
        <li>The Solar System</li>
        <li>Sun</li>
        <li>Mercury</li>
        <li>Venus</li>
        <li>Earth</li>
        <li>Mars</li>
        <li>Jupiter</li>
        <li>Saturn</li>
        <li>Uranus</li>
        <li>Neptune</li>
        <li>Pluto</li>
        <li>Comets</li>
    </ol>
    ```
    
    > 1. The Solar System
    > 2. Sun
    > 3. Mercury
    > 4. Venus
    > 5. Earth
    > 6. Mars
    > 7. Jupiter
    > 8. Saturn
    > 9. Uranus
    > 10. Neptune
    > 11. Pluto
    > 12. Comets

    ```html
    <!-- This is an example of un-ordered list -->
    <ul>
        <li>Some of the Programming Languages</li>
        <li>Python</li>
        <li>Ruby</li>
        <li>JavaScript</li>
        <li>PHP</li>
        <li>Go</li>
    </ul>
    ```
  
    > * Some of the Programming Languages
    > * Python
    > * Ruby
    > * JavaScript
    > * PHP
    > * Go

    ```html
    <!-- This is an example of nested list -->
    <ol>
        <li>
            Back-end Programming Language
            <ul>
                <li>JAVA</li>
                <li>PHP</li>
                <li>Python</li>
                <li>Ruby</li>
            </ul>
        </li>
        <li>
            Front-end Programming Language
            <ul>
                <li>HTML/CSS</li>
                <li>JavaScript</li>
            </ul>
        </li>
    </ol>
    ```

    > 1. Back-end Programming Language
    >     * JAVA
    >     * PHP
    >     * Python
    >     * Ruby
    > 2. Front-end Programming Language
    >     * HTML/CSS
    >     * JavaScript

4. **Blockquote**

    ```html
    <!-- This is an example of blockquote -->
    <blockquote>
        Education is the most powerful weapon which you can use to change the world.
        ~Nelson Mandela
    <blockquote>
    ```
    > Education is the most powerful weapon which you can use to change the world.
    > ~Nelson Mandela

5. **Inline Tags**

    ```html
    <!-- This is a link -->
    <a href="https://google.com">This is a link</a>

    <!-- This is an italic text -->
    <em>This is an italic text</em>

    <!-- This is a bold text -->
    <strong>This is a bold text</strong>

    <!-- This is a link -->
    <a href="https://google.com">
        <strong>
            <em>This is a link, italic and bold text</em>
        </strong>
    </a>
    ```

    > [This is a link](https://google.com)
    > _This is an italic text_
    > **This is a bold text**
    > [**__This is a link, italic and bold text__**](https://google.com)

[^ top](#table-of-content)

## 5. Link or Anchor

```html
<!-- These are example of external links -->
This link goes to <a href="https://facebook.com">Facebook</a>
This link goes to <a href="https://google.com">Google</a>
```

> This link goes to [Facebook](https://facebook.com)  
> This link goes to [Google](https://google.com)

```html
<!-- These are example of internal links -->
This is link goes to <a href="about-us.html">About Us</a> page
This is link goes to <a href="contact-us.html">Contact Us</a> page
```

> This link goes to [About Us](about-us.html) page    
> This is link goes to [Contact Us](contact-us.html) page  

[^ top](#table-of-content)

## 6. Graphic and Video

1. **Image Types**
    
    > ###### JPG .jpg or .jpeg
    > ###### PNG .png
    > ###### GIF .gif

2. **Image Tags**

    ```html
    <!-- This is a .jpg image -->
    <img src="doraemon.jpg">

    <!-- This is a .png image -->
    <img src="doraemon.png">

    <!-- This is a .gif image -->
    <img src="doraemon.gif">
    ```

3. **Image Link**

    ```html
    <!-- This is a link with image -->
    <a href="http://google.com">
        <img src="doraemon.jpg">
    </a>
    ```

4. **Video Embedded**

    ```html
    <!-- This is an embedded video from YouTube -->
    <iframe width="560" height="315" src="https://www.youtube.com/embed/EjKuY7ql4Ug" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
   ```

    [![Coding without seeing the screen](http://img.youtube.com/vi/EjKuY7ql4Ug/0.jpg)](http://www.youtube.com/watch?v=EjKuY7ql4Ug "Coding without seeing the screen")

[^ top](#table-of-content)

## 7. Table

1. **Simple Table**

    ```html
    <!-- One row one column -->
    <table>
        <tr>
            <td>1</td>
        </tr>
    </table>
    ```

    ```html
    <!-- Two rows two columns -->
    <table>
        <tr> 
            <td>Harry Potter</td>
            <td>J. K. Rowling</td>
        </tr>
        <tr>
            <td>Da Vinci Code</td>
            <td>Dan Brown</td>
        </tr>
    </table>
    ```

2. **Complex Table**

    ```html
    <table>
        <thead>
            <tr>
                <th>No</th>
                <th>Title</th>
                <th>Author</th>
            </tr>
        <thead>
        <tbody>
            <tr> 
                <td>1</td>
                <td>Harry Potter</td>
                <td>J. K. Rowling</td>
            </tr>
            <tr> 
                <td>2</td>
                <td>Da Vinci Code</td>
                <td>Dan Brown</td>
            </tr>
            <tr> 
                <td>3</td>
                <td>Chicken Soup for the Soul</td>
                <td>Some Authors</td>
            </tr>
        </tbody>
        <tfoot>
            <tr>
                <td></td>
                <td>Total</td>
                <td>3 books</td>
            </tr>
        <tfoot> 
    </table>
    ```

    > | **No** |     **Title**   |  **Author** |
    > |---|-------------|---------|
    > | 1 |  Harry Potter | J. K. Rowling |
    > | 2 |    Da Vinci Code   |   Dan Brown |
    > | 3 | Chicken Soup for the Soul |    Some Authors |
    > |  | Total |    3 books |

[^ top](#table-of-content)

## 8. Form

1. **Form**

    ```html
    <form>
    <!-- Start the form here -->
    ...
    <!-- End the form here -->
    </form>
    ```

2. **Label**
 
    ```html
    <label for="fullname">Full Name</label>   
    ```

3. **Input**

    ```html
    <!-- This is an example of simple input -->
    <input type="text" name="fullname">

    <!-- This is an example of complex input -->
    <input type="text" name="fullname" id="fullname" placeholder="Name" value="">
    ```

4. **Radio**

    ```html
    <input type="radio" name="" value="">
    <input type="radio" name="" value="">
    <input type="radio" name="" value="">
    ```

5. **Checkbox**

    ```html
    <input type="checkbox" name="" value="">
    <input type="checkbox" name="" value="">
    <input type="checkbox" name="" value="">
    ```

6. **Textarea**

    ```html
    <!-- This is an example of simple textarea-->
    <textarea name="fullname"></textarea>

    <!-- This is an example of complex textarea-->
    <textarea name="fullname" id="fullname" placeholder="Name" value=""></textarea>
    ```

7. **Select and Option**

    ```html
    <select name="country">
        <option value="estonia">Estonia</option>
        <option value="finland">Finland</option>
        <option value="iceland">Iceland</option>
        <option value="others">Others</option>
    </select>
    ```

8. **Button**

    ```html
    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
    ```

9. Form Full

   ```html
   <form>
      <label for="first-name">First Name</label>
      <input type="text" name="first-name" id="first-name" placeholder="First name">

      <label for="last-name">Last Name</label>
      <input type="text" name="last-name" id="last-name" placeholder="Last name">
   </form>
   ```

[^ top](#table-of-content)

## 9. Topography

1. **Div**
2. **Grid**

[^ top](#table-of-content)


## 10. HTML5

1. **Header**
2. **Nav**
3. **Main**
4. **Article**
5. **Section**
6. **Aside**
7. **Footer**

[^ top](#table-of-content)

## 11. Accessibility

1. [**The A11y Project**](https://a11yproject.com/)

[^ top](#table-of-content)

## 12. Project

1. **Personal Website**

[^ top](#table-of-content)