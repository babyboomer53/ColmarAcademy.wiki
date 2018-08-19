## Wireframes

Codecademy encouraged the use of wireframe mock-ups as a tool for visualizing the layout of elements on a web page. In this context, a wireframe illustration depicts the boundaries of and the interactions between the elements. We were shown how to use the CSS `border` property to generate wireframe schematics.

The first step is to define a CSS rule so that all elements will be displayed with a visible border around their perimeters. The following code snippet uses the universal selector (*) to define a default border for all elements:

`* {`
    `border: 1px solid black;`
`}`

The following is an example of the result when the CSS `border` property is used to simulate a wireframe overlay:

![Wireframe overlay example](./Assets/wireframe-1.png)

A wireframe representation of an HTML document can reveal aspects of a design that are otherwise obscured. For example, in the diagram above, notice that the text adjoining each of the three small images begins at the right edge of those images. However, in the diagram below, where the content has been removed, it's apparent that the image elements and the paragraph elements actually overlap! This is because the CSS `float` property was applied to the image element. When the `float` property is applied with a value of left (`float: left;`), the corresponding element moves to the left side of its container, and any adjacent text flows around it.

![Wireframe overlay example II](./Assets/wireframe-2.png)

It was enlightening to see how those elements affected by the `float` property were interacting. The "CSS wireframe" gives me a perspective I might not otherwise have.

While using this technique, I *did* encounter one problem. The "reset" stylesheet (typically, reset.css) is an artifice used to neutralize the effects of the "user agent" stylesheet. The user agent stylesheet is a set of CSS rules that are built into the browser. The purpose of the user agent stylesheet is to provide default properties for many of the HTML elements. The purpose of the *reset* stylesheet is to neutralize the user agent stylesheet by overriding those defaults. I couldn't help but notice that when the reset stylesheet was in effect, the universal  `border` property did not work. The universal selector (*) has the lowest priority in the hierarchy. I surmised that rules defined in the reset stylesheet were being given precedence. This was rectified by disabling the reset stylesheet. By toggling the reset stylesheet, I could enable or disable the wireframe as needed.