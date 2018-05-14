**What is Theas? (for the impatient)**

Theas is a turn-key web application server and development platform for building database-driven web applications.

You can think of Theas being kind of like Wordpress, but for building web applications (not websites), and providing a built-in web server (not requiring Apache or nginx).

Theas is a server-side web application framework that provides:

1. turnkey performance and security-aware embedded web server
1. extensions to Jinja2 templating via custom filters
1. session management
1. session data management and multi-tier data binding
1. database-only content and templates (no filesystem used)
1. mechanism for using template-specific stored procedure to retrieve and update data
1. support for both normal POST / GET requests and async / AJAX request
... and more.

Theas does not impose any restrictions on client-side development:  you are free to use whatever tools and frameworks you like.

Theas is built in Python 3.4, using Tornado for the web server, Jinja2 for templating, and pymssql for MS SQL connectivity.  Theas was built to work with Microsoft SQL, and in particular, the SQL-based OpsStream business execution platform, but can be used with other database platforms as well.