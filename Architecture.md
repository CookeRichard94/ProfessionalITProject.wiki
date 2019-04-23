The application was designed using a series of front end components/pages along with one back end server. The components on the front end are divided into two categories, those that deal with user reviews of destinations and those that deal with upcoming travel plans that the user has entered. Each of these two types contains three components that handle all user interactions with the application. The back end server is used to handles requests and responses from the aforementioned components and from the online database it is connected to. All pages present on the application have been given a consistent theme stylized using css.

## Initial Page

The initial page is essentially used as a container for the other pages of the application. It's primary use is to produce a toolbar that contains tabbed links for four different pages, the ReviewList page, the ReviewAdd page, the UpcomingList page and the UpcomingAdd page. Navigation using these toolbar options is done via imported angular routing materials. The toolbar from this page is present in all other pages and has been heavily stylized using css.

## Review List Page

The review list page is used by the application to display all items currently contained within the collection of reviews held in the online database. This page is accessed either via the toolbar option or by adding '/review' to the origin url. When initiated the page contains all items in a 'collapsed' view, with only the name of the Country in the item available for the user to see. If the user selects the item in question then the view will no longer be collapsed and all information pertaining to the selected item will be displayed to the user. When no longer in the collapsed view, each item will also have a 'Delete' button and an 'Update' button. If the user selects the delete button then the item for which the button has been selected will be deleted. This is done by acquiring the unique id that each item has and matching it to the id in the database and removing the item from there, no longer presenting it to the user. If the user selects the 'Update' button then they will be navigated to the ReviewUpdate page. 

## Review Add Page

## Review Update Page

## Upcoming List Page

## Upcoming Add Page

## Upcoming Update Page

## 404 Page

This is a page that the user will encounter if an incorrect url has been attempted to be navigated to. If this has occurred then the user is presented with an error page which reads 'Error 404 - Page could not be found'.