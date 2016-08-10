### Routing of HTTP Requests
As the Tornado HTTP server is started, mappings between regular expressions for matching URLs and the corresponding handler are established for URL patterns.

The following URL patterns have special meaning for Theas, and are handled by specific handlers:  /login, /logout, /back, /purgecache, /async, /attach

Requests for all other URLs are routed to the general ThHandler class.  ThHandler provides a method for get() and for post(), to handle HTTP GET and POST requests respectively.

### Lifecycle of an HTTP GET:

1. If applicable, call [OnBefore](Custom Python Code) to execute custom Python code.  (rarely used)
1. Look for requested resource in cached (without getting a session), and serve it up if possible
1. If request was not handled by a cached resource, obtain a session See: wait_for_session()
  1. If a session token was provided (in a cookie or other), retrieve the specified session from the global list of sessions
  1. Else create a new session:
    1. Generate a new session_token GUID
    1. Store session_token in Theas parameter theas:th:ST
  1. Lock the session for exclusive use
  1. Store session_token in cookie if needed
  1. See if a User Token exists in a cookie--if so, authenticate with that

1. See if specific page (i.e. resource code) was provided:
  1.  If resource code is provided, use what was provided.  (If resource code is invalid, return 404 error.)
  1.  If resource code not provided and user is not logged in, use the DEFAULT_RESOURCE_CODE
  1.  If resource code is not provided and user is logged in, use None and let the GetSysWebResources stored procedure select an appropriate resource code

1. Retrieve the requested resource  See: G_cached_resources.get_resource (which in turn calls GetSysWebResources stored procedure)
 
1. If a database connection does not exist, create a new database connection (dedicated to the user's session)
  1. If LOGIN_AUTO_USER_TOKEN is set, authenticate as that default user
  1. If LOGIN_AUTO_USER_TOKEN is not set, the session will be established, but the user is not yet logged in
  1. Note that creation of the database connection is deferred until needed by a stored procedure call or to process an uploaded file

1. If resource requires authentication and the user is not logged in, return the login screen in lieu of the resource using LOGIN_RESOURCE_CODE as the login screen template

1. Else, if authentication is not needed (either resource does not require, or session is already logged in): Render the template if applicable, or, if not a template, return the resource

1. If applicable, call [OnAfter](Custom Python Code) (rarely used)

1. Return the result

### Lifecycle of an HTTP POST

1. Get a session  See: wait_for_session()
1. Process form and query string parameters to store in Theas parameters as appropriate
1. Handle doHistoryGoBack as needed
1. Look for Theas parameter th:CurrentPage to determine what page served up the form that is being posted
up what the current page (prior to receiving the POST request).  This resource will be used to determine what APIStoredProc will be used for processing the submitted form.  (This may be different than the resource being requested.)
1. Look for special Theas parameter th:PerformUpdate
  1. If set, call the APIStoredProc of the resource specified by th:CurrentPage
  1. Perform redirect to desired NewPage (i.e. Post-Redirect-Get / PRG pattern)
1. If applicable, call [OnBefore](Custom Python Code) (rarely used)
1. Call APIStoredProc of the new page's resource to get data
1. Render the new page from template and data
1. If applicable, call [OnAfter](Custom Python Code) (rarely used)

