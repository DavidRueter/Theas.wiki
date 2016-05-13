The Jinja templating engine uses an "environment" that is often instantiated as a global environment used for rendering all templates in an application.

Theas instantiates a separate Jinja environment for each _session_.  The reasons for this are:

Theas implements certain Jinja custom filters that need to have access to the Theas session.  This means that the Jinja templating engine needs to pass the Theas session to the custom filter somehow.

This could be done through two different means:  Have each filter look in the template context's data for a session token, and then look up the session in the global list of Theas sessions, or to directly store the Theas session in the Jinja environment.

The former approach is ugly, as it requires several lines of code to retrieve the session in each filter, requires that an environment global be set pointing to the global list of sessions (i.e. environment.globals['TheasSessionList']=xxx), puts more load on the global session list and provides more opportunity for locking problems, and has to trust data in the template rather than python code for the execution of filters.

The later approach (of storing the session in the environment) eliminates all these problems.  Furthermore, the cost of instantiating a new environment for each session is relatively small, and also provides the additional benefit of allowing custom functions to be added while the server is running.

So in Theas, the Jinja environment is handled kind of like the SQL connection:  there is one environment per session, and it is used for the duration of the session.
