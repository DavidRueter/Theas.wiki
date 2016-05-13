In a normal multi-page application a user's interaction with a page will determine what page is shown next.  For example, if the user clicks on a navigation link the corresponding page must be displayed.

Sometimes posting a form should stay on the same page (i.e. re-display the same page with the updated form), and sometimes it should navigate to a new page.

In Theas, links are treated as normal.  That is, the HREF attribute of the link specifies a Theas URL that is fetched with an HTTP GET.  In this way definition of application navigation is established through normal HTML.

On form posts, Theas needs to know what page to navigate to next.

