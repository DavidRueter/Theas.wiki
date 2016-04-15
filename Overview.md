**Overview**

Theas (Greek word for goddess) is a server-side web application framework for building database-driven web applications to be used by authenticated users.  Theas is not designed for public facing websites.

Theas is written in Python, but you don’t need to write Python code to use Theas.  You need only write standard HTML / CSS / JavaScript, incorporate the Jinja2 templating syntax in your HTML, and write stored procedures that return data to the HTM templates and process data submitted by HTML pages.

With Theas, no file-system based content is used.  All content served up by Theas comes from a database.  This includes HTML templates, and any other resources such as CSS and JS files, images, and the like that you choose to allow Theas to manage.

Theas provides its own self-contained web server (built on top of Tornado, a popular Python package).  Theas does not require (or support) use of Apache, Nginx, IIS, or any such general-purpose web server.

Theas is cross-platform:  It can be run from Windows, Linux or OS X, but it was written primarily to run on Windows.

Theas can be extended to use any database engine, but it was written to use Microsoft’s MS SQL.  At present this is the only database engine supported natively without modifying Theas code.

Though Theas is a valuable framework for web application development on its own, it was developed as a front end for the commercially-available OpsStream business execution platform.  When paired with OpsStream, Theas can provide a great deal of functionality including dynamic database schema modification (configured from a browser), robust business process execution / workflow capabilities, and comprehensive role-based security.
