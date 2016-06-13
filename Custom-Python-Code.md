Theas envisions that most requests can be handled without the need for custom Python code.

In general, Theas expects that responses will be based on a Jinja template (stored in the database), that data required by the template will be returned by a SQL stored procedure, and that form posts will be processed by this same stored procedure.

Especially when used in conjunction with OpsStream, it is easy and efficient to meet the requirements most any kind of transactional request:  requests that require retrieving updating of data and calculations can be handled natively in SQL.  When using OpsStream, processes can be launched and process steps can be completed either explicitly (by calling a stored procedure) or implicitly (by updating a view and letting an OpsStream action launch the process).

OpsStream actions can be triggered by data events (insert, update, delete, etc), by process steps (on before complete, on after complete, on past-due), and by status changes. Each action can call a stored procedure, or can place a message in a Service Broker queue for handling by an external application.  OpsStream provides a number of stored procedures and functions that are useful for things like:  sending an email, initiating an HTTP request (such as to a web service), sending a text message, generating a PDF document, and more.  Process-driven activities should usually be handled by in OpsStream in this (i.e. in SQL, or by an external application that monitors a Service Broker queue).

In some cases, required processing may be better suited for Python.  To handle these cases, Theas does support configuration of OnBefore and OnAfter handlers for each resource.  If configured for a particular resource, the OnBefore function will be called immediately before processing the request, and the OnAfter immediately after processing a request (but before returning the response).

Functions to be called by OnBefore and OnAfter are to be defined in TheasCustom.py  When called, the function will be passed a singe positional argument containing the ThHandler object (descended from the Tornado Handler), as well as *args and **kwargs to pass in all arguments that were passed into the handler's get() or post() method.

In this way, these functions have full access to the request, the response, the handler, the session...and anything else that would be useful for such a function.

OnBefore or OnAfter functions are to return a boolean indicating whether the request has been handled by the function.  If false, Theas will process the request and send the response as normal.  If true, Theas will perform no further processing on the request--including sending the response and unlocking the session.  If true, it is the developer's responsibility to send the response and unlock the session.
