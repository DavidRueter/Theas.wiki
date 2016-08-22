1. HTML page, possibly with form fields and input values, rendered by Jinja template
1. At render time, a "control" for each field is added to the server-side theasPage object in memory at the Python server application
1. At the browser, Javascript maintains a dictionary of Theas controls and values
1. Optionally, user interacts with page that results in Javascript Theas control values being updated and async requests being issued
1. TheasServer receives async requests, automatically updates control values in memory at the server, automatically calls associated stored procedure, and returns Theas control values.
1. Browser receives AJAX reploy, and Theas Javascript automatically updates Javascript copy of Theas controls (i.e. controls are kept in sync at the server and the client)
1. User submits form to URL that served it up (optionally specifying next page to navigate to)
1. TheasServer receives POST request, automatically parses form fields and automatically updates theasPage controls
1. TheasServer then calls the stored procedure associated with the page, passing in Theas control values and HTTP request information
1. Stored procedure performs desired action--updating data, retrieving data, updating Theas control (parameter) values, etc.
1. TheasServer updates theasPage controls with values from the stored procedure
1. TheasServer passes resultsets returned by the stored procedure into the Jinja template
1. Response page is rendered, and returned to the browser