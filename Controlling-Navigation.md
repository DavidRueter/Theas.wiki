System Web Resources can be added to the database as desired.  (When Theas is used in conjunction with OpsStream, the quest SysWebResources is used).

Each resource has a unique ResourceCode, as well as the ResourceText (or ResourceData) and various other metadata.

Requests to the Theas server for http://myserver/xxx will result in the resource with a ResourceCode of "xxx" being retrieved and returned to the browser.  In this way, navigation can be accomplished by simply specifying resources as hrefs. such as `<a href="xxx">Click Me</a>`

Sometimes navigation must be controlled programatically.  In these cases, the next page can be set either in client-side javascript code, or in the server-side stored procedure.

The next page can be indicated in client-side code by setting th:NextPage to the desired ResourceCode.  For example, in javascript:
    th.get('th:NextPage', 'yyy')
would request http://myserver/yyy

The SQL stored procedure may also update th:NextPage (by returning a column Theas params in a resultest named "general" in the resource record.

The latest value of th:NextPage will be used.  For example, if BOTH client-side javascript and server-side stored procedure try to set the next page, the server-side stored procedure will "win" / will override what the client-side javascript requested, because the stored procedure is executed after the javascript.

In addition to th:NextPage, the stored procedure may also return RedirURL. Doing so would cause a 302 redirect to this URL to be issued (ignoring any value in th:NextPage).

The basic sequence of execution affecting th:NextPage is:

1. Browser may set th:NextPage via Javascript, such as by including the following in the template: {{ "__th"|theasHidden(name="th:NextPage") }}
1. If the page is performing an update, the stored procedure processing the update will be executed (i.e. the stored procedure associated with the resource that served the page).  That stored procedure may return RedirURL...which would cause an immediate redirect.  That stored procedure may set the value of th:NextPage.
1. After processing the update request (if applicable), assuming RedirURL is not set, the resource specified by th:NextPage will be served.

Note that Theas supports the PRG (Post-Redirect-Get) pattern: any time an HTTP post is made (with th:PerformUpdate=1), a redirect will take place to the appropriate URL so that the response can be retrieved with a GET.

For example, if there is a resource named "myform", when this resource is sent to the browser the form that is displayed will always post back to the same URL (to http://myserver/myform in this case).  If th:PerformUpdate=1 is set, TheasServer will process the form post (by passing all the form fields and Theas parameters to the stored procedure).  Then, TheasServer will do one of the following:

  1. Perform redirect to @RedirURL specified in the stored procedure (if not NULL)
  1. Perform redirect to th:NextPage specified in the Theas control, from any source (from the client-side post, or set in @TheasParams in the stored procedure)...as long as a value is specified for th:NextPage
  1. Perform a redirect back to the current page (http://myserver/myform in this example)

A single application--and even a single page--can use a mix of both th:NextPage and @RedirURL for programatic naviation.  It is up to the developer to decide how best to use these capabilities.