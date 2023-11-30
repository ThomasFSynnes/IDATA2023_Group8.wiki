# Idea overview for the start of the project
A list is a list of different ideas we brainstormed at the beginning of the project. 

Some have changed over time but this was our starting point.

## High priority
* Search by Title or Tags
* Sort search by date or name
* Users can download user manuals.
* List view and thumbnails under “see more” 
* Users can choose the language for user manuals (eng, jp, nor, etc…) 
* Categories: Manufacture, product type 
* Accessibility: Text size, image alt text. Color blindness
* Color theme, light, dark, 
* Firebase Authentication?
* Database at Azure?
* Database get all 
* User page, page Edit password, email, basic stats?

## Low priority
* Manufacturers can upload manuals and manage their own product category.
* Manufacturers can manage all products under their brand
* Manuals can be verified by a Manufacturer so users know it is the right one?
* App admins can manage Categories
* Users can request new categories
* Can add A product without a user manual and get a notification when someone adds it to the database. 
* Add a link for youtube instructions? 
* Driver database? Or link to drivers homepage? 
* Link to the webstore of the product? Amazon, prisjakt etc? 
* Can flag products for copyright.
* Database get page nr. (10 at a time)
* Img upload size limit
* Img file type check 


# Ideas for future implementations at the end of the project
A list of different ideas for future implementations we didn't have time to implement before the deadline.

* Different user types: User, Manufacturer and App Admin
* App Admin management of manuals.
* Search by Title or Tags
* Sort search by date or name
* Multiple manuals per product
* Let user make categories and manufacturers themself if they are missing
* Contact us page
* Manufacturers can manage manuals under their brand
* Can flag products for copyright
* Can add A product without a user manual and get a notification when someone adds it to the database. 
* Database get page of products (10 at a time) to reduce queries instead of querying all at the same time.
* Support for more languages 
* Improved accessibility for screen readers, colorblindness and such
* Improve live updates of favorites and products 
* Improve file names for PDF/Images, it's currently using DateTime.now() so in super rare cases where users upload on the exact same moment there might be issues and makes it hard to see which file belongs to what in the file database.