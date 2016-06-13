As the Tornado HTTP server is started, mappings between regular expressions for matching URLs and the corresponding handler are established for URL patterns.

The following URL patterns have special meaning for Theas, and are handled by specific handlers:  /login, /logout, /back, /purgecache, /async, /attach

Requests for all other URLs are routed to the general ThHandler class.  ThHandler provides a method for get() and for post(), to handle HTTP GET and POST requests respectively.

### Lifecycle of an HTTP GET:

1. If applicable, call [OnBefore](Custom Python Code)
1. Look for requested resource in cached (without getting a session), and serve it up if possible
1. Obtain a session
1. Retrieve requested resource
1. If resource requires authentication and the session is not logged in:  attempt auto-login based on user cookie.  If still not logged in, return the login screen
1. If authentication is not needed (either resource does not require, or session is already logged in): Render the template if applicable, or, if not a template, return the resource
1. If applicable, call [OnAfter](Custom Python Code)
1. Return the result




A request (HTTP GET or HTTP POST) is submitted by the browser, and is received by Theas Server using the Tornado library.
