The application was designed using a series of front end components/pages along with one back end server. The components on the front end are divided into two categories, those that deal with user reviews of destinations and those that deal with upcoming travel plans that the user has entered. Each of these two types contains three components that handle all user interactions with the application. The back end server is used to handles requests and responses from the aforementioned components and from the online database it is connected to. All pages present on the application have been given a consistent theme stylized using css.

## Initial Page

The initial page is essentially used as a container for the other pages of the application. It's primary use is to produce a toolbar that contains tabbed links for four different pages, the ReviewList page, the ReviewAdd page, the UpcomingList page and the UpcomingAdd page. Navigation using these toolbar options is done via imported angular routing materials. The toolbar from this page is present in all other pages and has been heavily stylized using css.

## Review List Page

The review list page is used by the application to display all items currently contained within the collection of reviews held in the online database. This page is accessed either via the toolbar option or by appending `/review` to the origin url. When initiated the page contains all items in a 'collapsed' view, with only the name of the Country in the item available for the user to see.
*******
1 . pic - collapsed country review
*******
If the user selects the item in question then the view will no longer be collapsed. 

*******
2 . pic - how to un
*******

All information pertaining to the selected item will be displayed to the user.

*******
3 . pic - uncollapsed
*******

When no longer in the collapsed view, each item will also have a `Delete` button and an `Update` button. 

*******
4 . pic - update and delete button
*******

If the user selects the delete button then the item for which the button has been selected will be deleted. This is done by acquiring the unique id that each item has and matching it to the id in the database and removing the item from there, no longer presenting it to the user. If the user selects the `Update` button then they will be navigated to the ReviewUpdate page. 

## Review Add Page

The review add page is used by the application to push new instances of items, as created by the user, to the relevant and correct collection contained within the online database. The review add page can be accessed by either navigating to it via the toolbar or by appending `/addreview` to the origin url. On initiation the page contains an empty form which contains four individual input areas.

*******
5 . pic - add review page
*******

These input areas are used as the basis for construction for a single review item, the structure of which had been predetermined in both the reviewservice and the reviewmodel. If the user has left any of the input areas blank then a warning is presented to the user. 

*******
6 . pic - warnings
*******

When all areas have been entered and the user is satisfied then the `Save Post` button is to be selected.

*******
7 . pic - Save button
*******

This will add the details of the item the user has entered as the parameters for a new review item which is then added to the relevant collection on the online database. To view the newly added item the user has to simply navigate to the reviewList page.

*******
8 . pic - new data shown
*******

## Review Update Page

The review update page is used by the application to edit already existing items found within the collection on the online database. The review update page can only accessed by selecting the `Edit` button available on an item on the reviewList page. 

*******
9 . pic - Edit button
*******

When this action is completed the user is brought to the review update page. The outlay of the review update page is similar to the review add page, with the key difference being that on initiation of the review add page the fields for entry are blank whereas on the review update field the fields are pre-filled with the information of the item for which the `Edit` button has been selected.

*******
10 . pic - data shown
*******

This is done by using a similar method to when deleting an item from the review list page, wherein the unique ID of the item in question is used to draw said information to the update page. The user now has the option to change any information that they wish to change. After all necessary changes have been made the user is to select the `Update Post` button which will then find the corresponding item in the online database via the unique ID of said items and then change the information stored within.

*******
11 . pic - update post button
*******

After this the page is refreshed and the user is returned to the reviewList page where on they can see their newly updated item among the other listed items.

*******
12 . pic - shown new data
*******

## Upcoming List Page

The upcoming list page is used by the application to display all items currently contained within the collection of upcoming destinations held in the online database. This page is accessed either via the toolbar option or by appending `/upcoming` to the origin url. When initiated the page contains all items in a 'collapsed' view, with only the name of the Country in the item available for the user to see.

*******
13 . pic - collapsed
*******

If the user selects the item in question then the view will no longer be collapsed and all information pertaining to the selected item will be displayed to the user.

*******
14 . pic - not collapsed
*******

When no longer in the collapsed view, each item will also have a `Delete` button and an `Update` button.

*******
15 . pic - delete and update buttons
*******

If the user selects the `Delete` button then the item for which the button has been selected will be deleted. This is done by acquiring the unique id that each item has and matching it to the id in the database and removing the item from there, no longer presenting it to the user. If the user selects the `Update` button then they will be navigated to the UpcomingUpdate page. 

## Upcoming Add Page

The upcoming add page is used by the application to push new instances of items, as created by the user, to the relevant and correct collection contained within the online database. The review add page can be accessed by either navigating to it via the toolbar or by appending `/addUpcoming` to the origin url. On initiation the page contains an empty form which contains three individual input areas.

*******
16 . pic - input areas
*******

These input areas are used as the basis for construction for a single upcoming item, the structure of which had been predetermined in both the upcomingservice and the upcomingmodel. If the user has left any of the input areas blank then a warning is presented to the user.

*******
17 . pic - show warning
*******

When all areas have been entered and the user is satisfied then the `Save Post` button is to be selected. 

*******
18 . pic - new info + save button
*******

This will add the details of the item the user has entered as the parameters for a new upcoming item which is then added to the relevant collection on the online database. To view the newly added item the user has to simply navigate to the upcomingList page.

*******
19 . pic - show new info
*******

## Upcoming Update Page

The upcoming update page is used by the application to edit already existing upcoming items found within the collection on the online database. The upcoming update page can only accessed by selecting the `Edit` button available on an item on the upcomingList page.

*******
20 . pic - edit button
*******

When this action is completed the user is brought to the upcoming update page. The outlay of the upcoming update page is very similar to the upcoming add page, with the key difference being that on initiation of the upcoming add page the fields for entry are blank whereas on the upcoming update field the fields are pre-filled with the information of the item for which the `Edit` button has been selected.

*******
21 . pic - show update page
*******

This is done by using a similar method to when deleting an item from the upcoming list page, wherein the unique id of the item in question is used to draw said information to the update page. The user now has the option to change any information that they wish to change. After all necessary changes have been made the user is to select the `Update Post` button which will then find the corresponding item in the online database via the unique id of said items and then change the information stored within.

*******
22 . pic - update post button
*******

After this the page is refreshed and the user is returned to the upcomingList page where on they can see their newly updated item among the other listed items.

*******
23 . pic - show new info
*******

## 404 Page

This is a page that the user will encounter if an incorrect url has been attempted to be navigated to. 

*******
24 . pic - wrong url
*******

If this has occurred then the user is presented with an error page which reads 'Error 404 - Page could not be found'.

*******
25 . pic - error 404
*******

## Server

The server used within the application serves the purpose of retrieving and sending information to the online database being used as storage for the application, via a series of requests and responses. The server is first set up by establishing a series of requirements such as 'express' and 'path'. The most important requirement however is the inclusion of mongoose technologies. This is done because mongoose technologies are what allow for the easy connection of the database in use, mlabs, to the application in question. A variable MongoDB is established that creates a direct connection to the database to be used by passing a username, password and database name. After this the server sets schema to be used for adding reviews and for adding upcoming items, which have been drawn from the imported mongoose technologies and are based on the constructors outlined in the reviewmodel and the upcomingmodel. The server is then given the set of methods it is allowed to used in conjunction with the data it posts and extracts (GET, POST, DELETE, PUT, OPTIONS). The server then uses these methods when called by the front end application to deal with the information as it has been instructed.