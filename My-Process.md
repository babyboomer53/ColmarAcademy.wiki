## My Process ##

My process started with the creation of a wireframe representation of the layout. I began by pasting an image of the mockup into Microsoft Word. I `clicked` on the **INSERT** tab and selected **Shapes**. Using the basic rectangle shape, I drew outlines around the individual elements of the design. I didn't try to capture every element. I needed only enough detail to identify the unique patterns in the layout.

![wireframe overlay](./Assets/wireframe-overlay.png)

Once I'm satisfied that I have a reasonable representation of the layout, I remove the underlying mock-up…

![wireframe conversion](./Assets/desktop-wireframe.png)

Now that I have removed some of the clutter, I look for patterns in the layout. I notice that most of the content is organized around a couple of common themes. Specifically, the fundamental building blocks of the page are characterized by a cluster of elements composed of a single graphical component (i.e., image or video) combined with text. The elements of these clusters are arranged either vertically or horizontally. In other words, the graphic element is either above the text or to the left of the text. Finally, the containers are distinguished by their relative sizes. There are large and small versions of each.

----------

In the next step I assign a different color to each unique pattern. Although not essential, adding color  helps distinguish the patterns in the layout. I have an additional use for the colors, which I'll explain later.

![Color wireframe I](./Assets/desktop-color-wireframe-1.png)

To the wireframe above, I have added color to reveal the unique patterns concealed in the layout. By my count, the diagram contains nine different colors – including black and gray. I used gray to indicate the position of images or videos in the layout. The color black serves primarily as a filler, but also provides a graphical representation of the margins between elements.

In addition to the colors, there are areas in the diagram to which I added labels. For example, the word "*Image*" indicates an area in the layout that would contain an image. The word "*Text*" indicates an area that would contain text. I did not label _every_ area that would contain text. So, the absence of a *Text* label does not necessarily mean the absence of content. On this occasion, I simply got tired of typing.

----------

From the wireframe below, I have removed the gray color used to mark the positions of the graphical elements.

![Color wireframe II](./Assets/desktop-color-wireframe-2.png)

My reason for removing the gray areas is to simplify the diagram and make its patterns easier to see. The remaining colors identify objects in the layout that have similar attributes. In this context, the term "object" refers to a group of individual components combined to form a single element. By identifying the objects with similar attributes, I'll be able to reduce the amount of CSS I'll have to write. That's because elements that are identical can share CSS rules. So, as long as multiple elements are identical, I can style all of them with a single set of rules. According to my diagram, there are two sets of objects with identical attributes. Looking at the list below, there are five elements of the purple type, and six elements of the blue type.

- 1 yellow object
- 1 orange object
- 1 red object
- 5 purple objects
- 6 blue objects
- 1 blue-green object
- 1 green object

 Although there is a total of 16 elements, there are only 7 that are unique. Consequently, it will take only seven sets of rules to define all 16 elements! Anyway you measure it, that's a significant reduction!

----------

This is where everything comes to fruition. This is when I use the information I garnered during the preceding steps to start generating a bit of HTML. The first decision I make is that, as a group, the objects in the layout will be called "tiles." Elements in which the content is arranged horizontally is a "horizontal-tile." Elements in which the content is arranged vertically is a "vertical-tile." In this case, the purple elements are examples of horizontal tiles, and the blue elements are examples of vertical tiles. Additionally, there are large and small versions of each type. So, the orange box is an example of a horizontal-tile-large, and the red box is an example of a vertical-tile-large. The blue and purple elements are small versions of their respective types.

In this final step I've added a second chart to the page. For every element in the chart on the left there is a corresponding box in the column on the right. And this is where the fringe benefit of color coding the layout is revealed.

![Color wireframe II](./Assets/desktop-color-wireframe-3.png)

The HTML describing an element in the chart on the left will be contained in a box of the same color in the chart on the right. The color coding makes it easier to locate an element's corresponding HTML code.

The HTML and CSS code developed during the initial phases of this process are by no means definitive. Quite the contrary. Instead, it is expected to evolve. By the end of a project it's not unusual to find code that is almost unrecognizable compared to its original manifestation.

The following is the code eventually developed for the purple elements:

## The HTML ##

    <div class="small-horizontal-content-container">
    	<img src="./resources/images/image.jpg" alt="Alternative text" />
    	<div style="display: flex; flex-direction: column; justify-content: Center;">
    		<h2>Header</h2>
    		<h2>Another header</h2>
    		<a href="https://somewhere-out-there.com" target="_blank">Read more</a>
    	</div>
    </div>

## The CSS ##

    .small-horizontal-content-container {
    	display: -webkit-box;
    	display: -ms-flexbox;
    	display: flex;
    	-webkit-box-align: center;
    	-ms-flex-align: center;
    	align-items: center;
    	padding: 1rem;
    }
    
    .small-horizontal-content-container:nth-child(Odd) {
    	color: Black;
    	background: -webkit-gradient(linear, left top, left bottom, color-stop(Right, To), color-stop(var(--ColmarGreen)), to(Beige));
    	background: -webkit-linear-gradient(To Right, var(--ColmarGreen), Beige);
    	background: -o-linear-gradient(To Right, var(--ColmarGreen), Beige);
    	background: linear-gradient(To Right, var(--ColmarGreen), Beige);
    }
    
    .small-horizontal-content-container:nth-child(Even) {
    	color: Beige;
    	background: -webkit-gradient(linear, left top, left bottom, color-stop(Left, To), color-stop(var(--BrickRed)), to(Beige));
    	background: -webkit-linear-gradient(To Left, var(--BrickRed), Beige);
    	background: -o-linear-gradient(To Left, var(--BrickRed), Beige);
    	background: linear-gradient(To Left, var(--BrickRed), Beige);
    }
    
    .small-horizontal-content-container img {
    	Width: 35%;
    	Height: auto;
    	float: left;
    	margin-right: 1rem;
    }
    
    .small-horizontal-content-container a {
    	font-size: 1.25rem;
    	font-weight: 700;
    	color: Yellow;
    }
    
    .small-horizontal-content-container a,
    .small-horizontal-content-container p,
    .small-horizontal-content-container h2 {
    	margin: 8px 0;
    }
    
    .small-horizontal-content-container h2:nth-child(1) {
    	font-size: 2rem;
    }
    
    .small-horizontal-content-container h2:nth-child(2) {
    	font-size: 1rem;
    }

Together, the HTML and CSS required to define a single element of the "purple" type approaches 60 lines of code! Adding the remaining four elements of this type increases the total line count by 30 – for a total line count of around 100. To put things into perspective, without eliminating the redundant code, implementing the purple elements would have approached 300 lines.

The code developed during this exercise was only a rough draft. Throughout the project it was constantly refined. But it did provide a foundation. Missing from this article is the CSS produced by this process, which is where the real gains were made.

----------

Despite the title of this chapter of the Wiki, I don't mean to imply that my process is unique or even original. Heck, I'm not even sure how effective it is! Only time will tell. It's a process that's evolving. This is only the first iteration. I suspect that if I'd had time to conduct some research, It's likely I would have found information describing something similar.., or better. 