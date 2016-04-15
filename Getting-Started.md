**Getting Started**

Theas requires a handful of configuration settings be set.  These are stored in the file settings.cfg but they can also be passed in as command-line parameters when Theas is launched.  Settings include things like the HTTP port Theas is to use and the database connection information.

Theas can be run as an application (i.e. a console application) or as a Windows service.

No installation is required:  Theas can be launched directly from any folder.

Multiple instances of Theas can be run simultaneously—connected either to different databases, or connected to the same database.  Each Theas instance must run on its own HTTP port.

For simplicity I recommend that each instance of Theas be run in its own folder with its own settings.cfg file.  (In other words, make a copy of the whole Theas folder and edit the settings.cfg file to run a second instance of Theas.)  I also recommend that you rename the Theas.exe file to something specific, such as theas_MyApplication.exe Doing so allows you to see the Theas process clearly in task manager (and service manager, if running as a service).

I typically run multiple Theas instances on the same server, each supporting a different web application and each connected to a different database, and each on its own HTTP port.  I then typically run a reverse proxy in front of the Theas instances to route requests to specific domains and host names on standard HTTP / HTTPS ports to the correct Theas HTTP port.

Theas expects that SSL / HTTPS will be provided by the reverse proxy.  Theas does not natively support or require SSL.

Theas includes a simple MS SQL database.  This can be run on any version of MS SQL (SQL 2005 or later), and can be run on any edition including the free MS SQL Server Express, and including hosted SQL from Microsoft Azure or other provider.

I encourage you to consider running the commercially-available OpsStream business execution platform in lieu of the simple database provided with Theas.  OpsStream provides a turnkey environment for robust, complex, secure, enterprise-class applications.

But Theas can be used as a free, OSS (open-source software) platform without any dependencies on OpsStream when the included Theas database is run on the free edition of Microsoft SQL Server Express.
