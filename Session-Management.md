One essential aspect of a web application is “session state management”.  HTTP is sessionless:  the browser makes a request, the web server sends a response, end of story.  There is nothing in HTTP that ties a subsequent request together with the first, and nothing that manages a “session” of interactions with the same user within a period of time.
Sessions often involve authentication (logging in with a username and password, for example).  Sessions always involve preserving some data between multiple requests.

Theas does a number of things to take care of session state management for your applications.

1.  ### **Establishment of a session**
     When a browser makes a request to Theas, the Theas server first checks for the presence of a SessionToken sent by the browser.  Theas looks for the session token in a request argument named theas:th:ST (either POST or GET).  If it doesn’t find a session token there, Theas then looks in a cookie named theas:th:ST.

    If Theas cannot find a SessionToken and a corresponding valid session in memory at the Theas server to go along with it, Theas automatically creates a new session and sends the new SessionToken to the browser along with the rest of the response.

    If Theas does find a valid session in memory at the Theas server corresponding to the SessionToken from the browser, Theas retrieves that session and locks it for the duration of the processing of the request.  During this time the server can access built-in Theas information and functionality, the values of Theas controls created by the web application, and a persistent SQL connection dedicated to this session.

1.	### **Authentication**
    There are several ways the developer can use authentication.  It might be that some pages should be viewable by public, non-authenticated users, while some pages might require authentication to view.

    Each Theas Web Resource (a definition of a page, including HTML template, SQL stored procedure references, and various other settings) may indicate that a page RequiresAuthentication.

    If a resource is flagged as RequiresAuthentication = true, and the session of the requestor has not been authenticated, the Theas server will serve up the login screen in lieu of the requested resource.  Once the login screen is submitted with a valid username and password, the Theas server will automatically serve up the originally-requested resource.

    The user will remain logged in at least for the duration of the session.  The timeout value for the session can be configured in the settings.cfg file.

        session_max_idle_minutes = 60
        # help="Maximum idle time (in minutes) that user sessions will remain active", type=int`

    But Theas also supports a “remember me” capability, in which a user token gets stored in a browser cookie in addition to the session token.  In this way, if a browser makes a request and there is not a valid session (such as the original session has timed out and purged), Theas will establish a new session…and will immediately log the stored user into the session without requiring credentials to be provided.

    Obviously the “remember me” capability does increase the risk of authenticated resources being served by individuals other than the authorized users.  But this flag does increase convenience, and is helpful in some cases.

    The “remember me” capability is turned off by default, but can be enabled by editing the settings.cfg file:

        remember_user_token = True
        #help="Save the user token in a cookie, and automatically log user in on future visits.", type=bool

    Separately, there are really two types of resources.  A resource flagged as IsPublic means that the resource data stored in Theas can be directly served up to anyone who requests it, without Theas performing any processing or authentication.  These “public” resources are generally things like javascript libraries, logos, CSS files, and other such things that can be served up directly without processing any templates or performing other processing.  

    Public resources are cached in-memory in the Theas web server.  This allows them to be served up very quickly.  But this also means that you should use common sense when having Theas serve up public resources:  serving up huge files or large numbers of files can use more than a reasonable amount of memory in the server.

    Usually resources that are not flagged as IsPublic are flagged as RenderJinjaTemplate.  In this this case Theas loads the resource template (and caches it in-memory in the Theas web server), but for each request from the browser will pass the template and data to Jinja for processing of the response.

    Note that other combinations of these flags is possible.  IsPublic = false and RenderJinjaTemplate = false means that the resource stored procedure WILL be called, but the value returned by the stored procedure in the Content field of the General resultset (data.General.Content) will be returned as the response to the browser’s request (with no processing by Theas).

    If IsPublic = true and RenderJinjaTemplate = true, the IsPublic = true flag would take priority, and the resource would be served up directly without template processing occurring.  This combination has no useful purpose.  To avoid confusion, RenderJinjaTemplate never be set to true if IsPublic is set to true.  There is no way to render a jinja template for a public resource.  (But you can render a Jinja template for a non-authenticated user.)
 

1. ### **SQL Connection management**
    Theas works with Microsoft SQL Server.  Resources are stored in the database, and many resource records contain references to stored procedures that are executed when processing requests for these resources.

    Most web servers that interact with a SQL database will establish a SQL connection when a request is received from the browser.  When the response is sent, the SQL connection is either closed, or is returned to a pool of idle connections that can be used for a future request.

    Theas takes a different approach.  Each session will establish a SQL connection.  (The actual establishment of the connection is deferred until Theas actually needs the database.)  when a request is received from the browser, Theas retrieves the existing session (if present) along with the SQL connection.  That SQL connection is used for all requests in that session.

    This approach of session-centric SQL connection management provides the benefits of connection pooling (i.e. reusing a SQL connection for multiple requests), but additionally provides the benefit of being able to easily manage session state in SQL:  information stored in the SQL connection (such as CONTEXT_INFO) is available to each SQL call made.  This provides a way for SQL to securely know the authenticated user on each call, without having to have the web server pass in this information with each call.

1. ### **Theas Controls (aka Theas Params)**
    Theas provides a simple way to set server-side session-scoped variables.  This can be done from  a SQL stored procedure, a tag in an HTML template, a JavaScript call, or an HTTP form post.

    When defined using a template tag, these session-scoped variables are called Theas Controls, because the tag instructs the templating engine to actually render HTML elements that retrieve and/or update these variables.  Internally within the Theas server source code itself and within stored procedures called by Theas, these variables are called Theas Params.  (In other words Theas Controls and Theas Params really refer to the same thing:  a set of session-scoped variables.  This documentation will refer to these as Theas Params.)

    The neat thing about Theas Params is that they are automatically kept in sync across the whole application stack:  Whether in HTML, JavaScript, SQL, or internally in the Theas server, values stored in Theas Params can be retrieved and updated.

    For example, an HTML form could define a Theas Param (via naming convention).  When the form is submitted, Theas will store the value of that Theas Param.  If the Theas server then calls a stored procedure for this session, all Theas Params for the session will automatically be passed into the stored procedure.  The net effect is that the stored procedure can access the values that were stored by the HTTP form post…with zero coding involved.

    Conversely, a stored procedure could update a Theas Param, and JavaScript code could read that updated value, again with zero coding involved.

    Theas Params can be created in any of the following ways:

    *	Using a special filter command inside an HTML template processed by Theas
        {{ "__th"|theasInput(name="theas:Test1", class="form-control", placeholder="just a test field", id="test1", size="10", maxlength="25") }}
    *	Make a javascript call to th.get()
    *	Manually create an HTML form field where the name starts with ‘theas:’
    *	Set the parameter value from a SQL stored procedure and return as part of TheasParams
    *	Have JavaScript make an async call to a Theas resource...in which the SQL stored proc can update the parameter value as above, and in which the async response can automatically have a payload that will automatically update the JavaScript / HTML copies of these parameters.

1. ### **Files / Binary data**
    The Theas server can receive HTTP form posts containing files.  When received, the Theas server automatically inserts the data received into an internal temporary SQL table.  In this way, the Theas resource stored procedures have direct access to both metadata about the file and the actual binary data itself.
