The application was designed using a series of front end components/pages along with one back end server. The components on the front end are divided into two categories, those that deal with user reviews of destinations and those that deal with upcoming travel plans that the user has entered. Each of these two types contains three components that handle all user interactions with the application. The back end server is used to handles requests and responses from the aforementioned components and from the online database it is connected to. All pages present on the application have been given a consistent theme stylized using css.

## Initial Page

The initial page is essentially used as a container for the other pages of the application. It's primary use is to produce a toolbar that contains tabbed links for four different pages, the ReviewList page, the ReviewAdd page, the UpcomingList page and the UpcomingAdd page. Navigation using these toolbar options is done via imported angular routing materials. The toolbar from this page is present in all other pages and has been heavily stylized using css.

## Review List Page

The review list page is used by the application to display all items currently contained within the collection of reviews held in the online database. This page is accessed either via the toolbar option or by appending '/review' to the origin url. When initiated the page contains all items in a 'collapsed' view, with only the name of the Country in the item available for the user to see. If the user selects the item in question then the view will no longer be collapsed and all information pertaining to the selected item will be displayed to the user. When no longer in the collapsed view, each item will also have a 'Delete' button and an 'Update' button. If the user selects the delete button then the item for which the button has been selected will be deleted. This is done by acquiring the unique id that each item has and matching it to the id in the database and removing the item from there, no longer presenting it to the user. If the user selects the 'Update' button then they will be navigated to the ReviewUpdate page. 

## Review Add Page

The review add page is used by the application to push new instances of items, as created by the user, to the relevant and correct collection contained within the online database. The review add page can be accessed by either navigating to it via the toolbar or by appending '/addreview' to the origin url. On initiation the page contains an empty form which contains four individual input areas. These input areas are used as the basis for construction for a single review item, the structure of which had been predetermined in both the reviewservice and the reviewmodel. If the user has left any of the input areas blank then a warning is presented to the user. When all areas have been entered and the user is satisfied then the 'Save Post' button is to be selected. This will add the details of the item the user has entered as the parameters for a new review item which is then added to the relevant collection on the online database. To view the newly added item the user has to simply navigate to the reviewList page.

## Review Update Page

The review update page is used by the application to edit already existing items found within the collection on the online database. The review update page can only accessed by selecting the 'Update' button available on an item on the reviewList page, when this action is completed the user is brought to the review update page. The outlay of the review update page is similar to the review add page, with the key difference being that on initiation of the review add page the fields for entry are blank whereas on the review update field the fields are pre-filled with the information of the item for which the 'Update' button has been selected. This is done by using a similar method to when deleting an item from the review list page, wherein the unique id of the item in question is used to draw said information to the update page. The user now has the option to change any information that they wish to change. After all necessary changes have been made the user is to select the 'Update Post' button which will then find the corresponding item in the online database via the unique id of said items and then change the information stored within. After this the page is refreshed and the user is returned to the reviewList page where on they can see their newly updated item among the other listed items.

## Upcoming List Page

## Upcoming Add Page

## Upcoming Update Page

## 404 Page

This is a page that the user will encounter if an incorrect url has been attempted to be navigated to. If this has occurred then the user is presented with an error page which reads 'Error 404 - Page could not be found'.

## Server

