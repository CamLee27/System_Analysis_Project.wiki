<!-- this is a comment: anything between a "not arrow" and "end arrow" don't show up but exist" -->
<!-- Show how to build a heading and add the headers for the design -->
<!-- the *** = add a horizontal line to split these up -->
# This is an example of a design artifact for wireframes, class diagrams, and to be used for other artifacts.

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch

![CamScanner 08-30-2023 15 16_1](https://github.com/CamLee27/System_Analysis_Project/assets/143143185/50c7f3d1-ecde-47e2-b74b-18f07390cd3d)

<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
A review of the existing website with feedback from the student body, provided the following 4 essential functions of the homepage.
1. Home
2. About
3. Contact Us
4. Apply

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Changes made to convert functions
Add a (quick, few sentences) paragraph explaining the problems converting some parts of the page to a mobile app. This is an important section for your resume because its showing you can both identify and solve an problems.

If the conversion is shown in the wireframe, make sure to reference it (_in the wireframe you can see that we converted the hamburger menu to a hotdog_).

One big problem with Millikin's homepage from the website being on mobile is that the mobile version can't have the same resolution as the website version. Because of this, we will have to make the buttons on the website fit on a phone by removing some buttons while keeping the most important functions on the homepage. Keeping all of the buttons will make it too hard for the user to navigate through them all without getting confused/frustrated while attempting to find the specific button they're looking for. The size of the images will also have to be reduced to fit the phone's resolution. 

In the wireframe, you can see that we converted the buttons to the top left side so it is easier for the user to find the most important functions of the website. The search bar is in the top middle so the user can easily make a search for other functions. The contact us button is at the bottom of the page because most websites place their contact information at the bottom of the website. 

<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Items removed from the homepage
Here we list any items removed due to space restrictions and why they were ("not an essential function")

<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. 4 of the 5 "apply now" buttons
    * Due to the small screen size we only kept the essentials so it doesn't seem like we're just shouting at people
2. The "request info" button  
    * Removed because this could easily be added to the "Admission" dropdown menu

No other items were removed from the initial mockup.

***

<!-- now you'll add your (draft) class diagram here with the sections referenced in class -->

# Class Diagram

![Class_Diagram](https://github.com/CamLee27/System_Analysis_Project/assets/143143185/da965496-1ffc-4444-a076-66e719c00baf)

## Diagram Reasoning
The classes that were chosen are department, course, and address. The connection between the people and address is because everyone at Millikin will need an address. The people class is connected to the student and faculty because the faculty will have different positions and students will have different advisors and courses. Students have their own courses and departments while the faculty depends on the position which is why it is not connected to a department or course. Each department has courses which is why the department is also connected to the course class.

## Diagram Advantages & Disadvantages
The way that this part of OODA helps with planning is because it gives you an organized idea of what will be used. It lays out what you plan to be working on so you are able to see what classes are connected to each other and allows you to determine what will likely be needed and what is not. The way that this might not be a good planning method is when there needs to be maintenance. There can be changes to how things are run and other classes that might need to be added later on.
