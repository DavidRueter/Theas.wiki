In a normal multi-page application a user's interaction with a page will determine what page is shown next.  For example, if the user clicks on a navigation link the corresponding page must be displayed.

Sometimes posting a form should stay on the same page (i.e. re-display the same page with the updated form), and sometimes it should navigate to a new page.

In Theas, links are treated as normal.  That is, the HREF attribute of the link specifies a Theas URL that is fetched with an HTTP GET.  In this way definition of application navigation is established through normal HTML.

On form posts, things are slightly more complex.

Theas wants to respect the form's action property as per normal HTML (i.e. post to the specified URL if provided, else post to the current URL).  But Theas also wants to be sure that any Theas controls on the form are properly processed, and wants to give Theas + SQL the the opportunity to decide where to navigate to based on the contents of the post.

Normally this sort of server-side determination of "what to do next" would be communicated via an HTTP 303 redirect:  the server would send the 303 redirect to the browser, and then the browser would need to initiate a separate GET request for the new resource.

The stored procedure associated with a web resource is responsible both for delivering the data to be served up, AND for processing posts FROM THAT FORM.

Consider this example:  an application has two forms, FormA and FormB.  The desired flow is that when FormA is submitted, FormB will be served up.

It is tempting to think that the action of FormA should be FormB.  That is, that the submit of FormA would be handled by FormB.  But this doesn't work well (or at least gets complicated) in Theas, because it is the stored procedure for FormA that should be processing the fields submitted.

Instead, in Theas pages it is strongly recommended that the form's action attribute always be left empty, to allow all posts to go back to the same page that served up the form. Then, if needed, the stored procedure of the same form can indicate that a redirect is needed.

In this example, this means that FormA would submit back to FormA, but the stored procedure associated with FormA could indicate that a redirect to FormB should be issued.

The only downside to this is that form-post navigation is defined in the SQL stored procedure, whereas link-click navigation is defined in HTML.  This is less than ideal.

To address this concern, in a simple case like the above example, FormA can contain a special Theas control:  th:redirect.  The value of this control indicates that upon processing of the submitted data the server is to issue a redirect to this URL.





Theas could instead directly serve up the appropriate content without needed a redirect.  This seems 


Theas needs to know what page to navigate to next.  But Theas also wants to process the form posts 

  Theas evaluates several values to determine this:

  1. Theas will respect the form's action property, as 

