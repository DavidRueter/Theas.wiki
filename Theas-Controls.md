One of the major benefits of Theas is that it seamlessly synchronizes data between javascript, HTML, web server in-memory session state, Jinja scripting environment, and SQL stored procedures.

1.  Declare an HTML hidden field (or other HTML input type) by using a custom Theas filter in Jinja.
  1.  This will do the following when the template is rendered:
    1.  Create a Theas "control" in memory at the web server
    1.  Populate the Theas control with the specified value in memory at the web server
    1.  Render an HTML hidden field (or other HTML input type) with the specified value embedded in the HTML
1.  Create a SQL Stored Procedure that returns values to a template-based page
  1.  The stored procedure is passed a string containing all Theas controls name-value pairs (see:  @TheasParams)
  1.  The stored procedure can return datasets that can be accessed in the template using Jinja {{ data.MyRecordset.MyField }} syntax
  1.  The stored procedure can return a string containing some or all Theas control values.  The web server in-memory copy of those controls will be updated with these values automatically upon execution of the stored procedure.
1.  Javascript can be used to access and update Theas control values:
  1.  th.get('MyControl').val() to get the value
  1.  th.get('MyControl', 'NewValue').val() to update the value to 'NewValue', and then return that new value
  1.  th.get('MyControl') to return a reference to the DOM node
1. When the template is rendered, a special data element is available
  1. {{ data._Theas.theasParams['MyControl'] }}
1. On submit, any new Theas control values are automatically updated in-memory at the web server
1. Async requests can be submitted
  1.  These can update Theas control values in-memory at the web server
  1.  Async responses can contain updated values that are automatically updated locally in the DOM
  1.  Example:

```
th.sendAsync('doSomething', e, '', function (dataReceived) {
  if (dataReceived) {
      th.updateAll(dataReceived);
  }
});
```

## URL-Encoding (aka Escaping)
* Note that in-memory at the web server, values are stored natively (are not URL-encoded or escaped).

* When Theas control values are retrieved to be passed to a SQL stored procedure, they are automatically URL-encoded.  It is up to the stored procedure to decode these as appropriate.

* When a SQL stored procedure returns a string containing updated Theas control values, these should be URL-encoded.  Theas will attempt to decode any such values prior to updating in-memory at the web server.

* When a Theas custom Jinja filter is used to retrieve control values, the values are automatically URL-encoded.

* When Theas control values are directly accessed in a template using the `{{ data._Theas.theasParams['MyControl'] }}` syntax, the values are NOT automatically URL-encoded.  It is up to the HTML template author to handle these properly.
