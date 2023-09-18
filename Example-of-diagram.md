<!-- the *** = add a horizontal line to split these up -->

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch

![CamScanner 08-30-2023 15 16_1](https://github.com/CamLee27/System_Analysis_Project/assets/143143185/50c7f3d1-ecde-47e2-b74b-18f07390cd3d)
![InClass_Cards](https://github.com/CamLee27/System_Analysis_Project/assets/143143185/162595a9-6b08-4e80-9fe5-e8b3fc8df6ea)


<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions

1. Home - The "Home" button to redirect the user back to the homepage easily
2. Search - The "Search" button for the user to easily search for functions they are looking for
3. Contact Us - The "Contact Us" button to direct the user to contact Millikin
4. Apply - The "Apply" button for the user to be directed to instructions for applying at Millikin

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Changes made to convert functions

One big problem with Millikin's homepage from the website being on mobile is that the mobile version can't have the same resolution as the website version. Because of this, we will have to make the buttons on the website fit on a phone by removing some buttons while keeping the most important functions on the homepage. Keeping all of the buttons will make it too hard for the user to navigate through them all without getting confused/frustrated while attempting to find the specific button they're looking for. The size of the images will also have to be reduced to fit the phone's resolution. 

In the wireframe, you can see that we converted the buttons to the top so it is easier for the user to find the most important functions of the website. The search bar is at the top so the user can easily make a search for other functions. The Contact Us button is at the bottom of the page because most websites place their contact information at the bottom of the website. 

<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Pages with items added or removed
Here we list any items removed due to space restrictions and why they were ("not an essential function")

<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. Some of the "Apply" buttons on the homepage (Card #1)
    * Due to the small screen size we only kept two of the "Apply" buttons for better space and not too much repetition with "Apply" buttons
2. The "request info" button on the homepage (Card #1)
    * Removed because this could easily be added to the "Admission" dropdown menu or somewhere else
3. The horizontal letters for majors on the "Academics" page (Card #2)
    * On a phone this would be hard to see all the letters without scrolling horizontally and/or would be too small for users to see and click their preferred letter for the major. Instead, there are 7 buttons with for a range of letters to choose from. 
4. The large images
    * Since the screen size is a lot smaller large images were removed from the pages and will be replaced with smaller ones to fit the screen


***

<!-- now you'll add your (draft) class diagram here with the sections referenced in class -->

# Class Diagram

![Class_Diagram](https://github.com/CamLee27/System_Analysis_Project/assets/143143185/da965496-1ffc-4444-a076-66e719c00baf)

## Diagram Reasoning
The classes that were chosen are department, course, and address. The connection between the people and address is because everyone at Millikin will need an address. The people class is connected to the student and faculty because the faculty will have different positions and students will have different advisors and courses. Students have their own courses and departments while the faculty depends on the position which is why it is not connected to a department or course. Each department has courses which is why the department is also connected to the course class.

## Diagram Advantages & Disadvantages
The way that this part of OODA helps with planning is because it gives you an organized idea of what will be used. It lays out what you plan to be working on so you are able to see what classes are connected to each other and allows you to determine what will likely be needed and what is not. The way that this might not be a good planning method is when there needs to be maintenance. There can be changes to how things are run and other classes that might need to be added later on.



## Wireframe Storyboard

![Project_Wireframe](https://github.com/CamLee27/System_Analysis_Project/assets/143143185/6c5240df-4549-41a9-af3b-37fa5e2c5760)


## List of essential functions

1. Store - The "Store" button to take the user to the screen with products where they can purchase items
2. About Us - The "About Us" button for the user to easily find and view the mission of KevCam
3. Contact Us - The "Contact Us" button is to direct the user to enter their details to contact KevCam
4. Sign In/Up- The "Sign In/Up" button for the user to be directed to a screen where they can sign up for or sign into an account


## Changes made to convert functions

One big problem with Millikin's homepage from the website being on mobile is that the mobile version can't have the same resolution as the website version. Because of this, we will have to make the buttons on the website fit on a phone by removing some buttons while keeping the most important functions on the homepage. Keeping all of the buttons will make it too hard for the user to navigate through them all without getting confused/frustrated while attempting to find the specific button they're looking for. The size of the images will also have to be reduced to fit the phone's resolution. 

In the wireframe, you can see that we converted the buttons to the top so it is easier for the user to find the most important functions of the website. The search bar is at the top so the user can easily make a search for other functions. The Contact Us button is at the bottom of the page because most websites place their contact information at the bottom of the website. 


## Pages with items added or removed
Here we list any items removed due to space restrictions and why they were ("not an essential function")


1. Some of the "Apply" buttons on the homepage (Card #1)
    * Due to the small screen size we only kept two of the "Apply" buttons for better space and not too much repetition with "Apply" buttons
2. The "request info" button on the homepage (Card #1)
    * Removed because this could easily be added to the "Admission" dropdown menu or somewhere else
3. The horizontal letters for majors on the "Academics" page (Card #2)
    * On a phone this would be hard to see all the letters without scrolling horizontally and/or would be too small for users to see and click their preferred letter for the major. Instead, there are 7 buttons with for a range of letters to choose from. 
4. The large images
    * Since the screen size is a lot smaller large images were removed from the pages and will be replaced with smaller ones to fit the screen