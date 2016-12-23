Working with HTML forms is an important part of what Theas can do.  Theas can retrieve data, bind it to the form, present the form to the user, and can process the form post back from the user.

Theas forms are normal HTML forms with normal HTML controls, but there are a few naming conventions and patterns to follow.  Also, Theas provides some custom Jinja template filters to make working with forms easy.

1. Have a single form on the HTML page.
  * Working with multiple forms on a single HTML page is possible but as of 8/3/2016 the Theas javascript code assumes only a single HTML form is present on any one page.
1. Set the form's method attribute to be "post", and the id to be "theasForm"
  * Theas actually does support the HTTP method "get" too, but it has been designed primarily with "post" in mind.
  * The id attribute value is primarily for convenience, especially when calling th.submitForm  You may set the ID to any value you desire--but if you use something other than "theasForm" you will need to set th.formID in order for th.submitForm to work.
1. Define a click event handler and set on a button to initiate the submit.
  * Don't use the default HTML submit mechanism, as you will want to do a few things before the form gets submitted.
  * In that event handler, don't call the form's submit() method directly.  Instead, call th.submitForm().  This is for convenience, as th.submitForm() will cancel the default submit event and event propagation to avoid double-submitting the form.
1. In that event handler, call th.get('th:PerformUpdate', '1') and th.get('th:NextPage', 'myNextPage')
  * th:PerformUpdate gets passed on to the stored procedure associated with the page.  By setting this, the stored procedure can know whether it should do the work of processing submitted data.
  * th:NextPage tells Theas what page (i.e. the resource code for the HTML template) to display after the post has been processed.  For simplicity, Theas always posts form data back to the same URL that generated the form.  (This is different than some HTML development patterns in which form data is posted to the NEXT URL.)  When processing the post request, Theas may initiate a redirect (i.e. from inside the stored procedure)...but normally Theas will respect th:NextPage and will perform a redirect to that page.
  * Note that Theas could simply render the page indicated by th:NextPage and directly deliver it as the response to the post (without a redirect), but the "PRG pattern" (or Post-Redirect-Get) in which a redirect after post occurs is good for a number of reasons...and so Theas implements this by default.
1.  Include a reference to the ./Theas.js script in your HTML page.  This javascript file is automatically available from the Theas server (i.e. it is built-in to Theas), and it provides a number of useful functions.

**Custom Filters**

Theas uses the Jinja2 scripting engine.  Jinja2 "filters" are functions that the templating engine can execute.  Theas introduces a number of custom filters to simplify working with session state and HTML form fields.

1.  In your HTML form, always include the following block.  (You can simply copy-and-paste it):

        {{ "__th"|theasSessionToken }}
        {{ "__th"|theasXSRF }}
        {{ "__th"|theasHidden(name="th:NextPage") }}
        {{ "__th"|theasHidden(name="th:PerformUpdate") }}

  * The name immediately following the pipe (|) character is the name of the filter.  The string preceding the pipe character is passed into the filter as an argument.  Additional arguments as included in the parentheses after the filter name are also passed in if present--and these are echoed as attributes out to the HTML tag that is rendered.

  * Calling these filters does two things:  First, it declares a Theas control in-memory in the session on the Theas server.  Second, it renders the HTML needed to include an HTML input tag.  In other words, while it is possible to create HTML hidden fields without using the filter, this approach would not declare these controls in the session at the time the page was rendered.  (The controls would be declared in memory on the server upon submit of the page instead of upon render of the page.) 

  *  The string "__th" is used by convention to indicate a static Theas default value is to be passed in.  Theas will treat "__th" just like an empty string, but having ""|someFilter seems harder to read than "__th"|someFilter

  * **theasSessionToken** will output an HTML hidden form field containing the unique session token for this user session
  * **theasXSRF** will output an HTML hidden form field containing XSRF token information needed to validate the form post to prevent XSRF attacks
  * **theasHidden** will output a general HTML hidden form field, where the field name will be whatever is specified in the name="someName" parameter, and the default value is the string that precedes the pipe character.
    * _th:NextPage_ indicates the next page to redirect to after the post.  Note that this must be present, otherwise Theas will simply redirect to the current page after the post has been processed.  Even if re-displaying the current page is desired, it is best to include {{ "__th"|theasHidden(name="th:NextPage") }}  It is possible to change the value of this field in Javascript by calling th.get('th:NextPage', 'myNextPage'), **_however_** this call will have no effect unless the form field was first actually declared by including a call to the theasHidden(name="th:NextPage")

**All Filters**

  * _theasSessionToken_ Outputs a hidden field containing the session token for this user session
  * _theasXSRF_ Outputs a hidden field containing the XSRF data needed to validate the page to prevent XSRF attacks
  * _theasHidden_ Outputs a hidden field and declares a Theas control with this same name
  * _theasInput_ Outputs an HTML input field and declares a Theas control with this same name
  * _theasRadio_ Outputs an HTML radio field and declares a Theas control with this same name
  * _theasSelect_ Outputs an HTML select field and declares a Theas control with this same name
  * _theasCheckbox_ Outputs an HTML checkbox field and declares a Theas control with this same name
  * _theasTextArea Outputs an HTML textarea field and declares a Theas control with this same name
  * _theasEcho_ Outputs the specified HTML string if the specified paramters match the required criteria
  * _friendlydate_ formats a date value into a string, formatted for display to the user

If a global constant ALLOW_UNSAFE_FUNCTIONS is set to true (see theas.py), Theas can also support the following filters:

  * _theasDefineFunctions_ Allows inclusion of arbitrary Python source code within the HTML template to define new functions.  Obviously this can be very dangerous:  Only enable ALLOW_UNSAFE_FUNCTIONS if you are sure that your HTML templates are secure.
  * _theasDefineFilter_ Defines new Jinja2 custom filters that can be used later in this session (either later in this same HTML template, or in future HTML templates)

