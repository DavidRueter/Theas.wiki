Server-side errors result in a special Theas control named th:ErrorMessage being updated with an error message.

If th:ErrorMessage is not set or is set to an empty string, no error has occurred.  If an error has occurred, the value of th:ErrorMessage will provide information about the error.

When a server-side error occurs, usually we want the application user to see some sort of error message in the the browser.  To facilitate this, Theas.js provides a function for displaying a modal with the error message if one is present.  To use this capability, include javascript on the page as follows:

    $(document).ready(function () {
      if (! th.haveError()) {
         ... include any normal javascript to be executed here
      }
    });

th:ErrorMessage, like all Theas controls, persist values across multiple requests.  This is helpful:  for example, when processing a form post and then performing a redirect (PRG) a server-side error might occur on the post (due to data validation, or some other reason).  We would want to display the error message to the user, but we may wish to do so in a modal on the original page that was submitted--rather than on the redirected page.  Or other times, we may wish to display the modal on the new redirected page. Since th:ErrorMessage is persisted across multiple requests, we can have any number of server-side or client-side redirects occur...and the error message will still be available to the final page that is displayed.

Client-side code must explicitly clear the error message as appropriate.  (Server-side code cannot do this, as depending on what redirects are involved, the server-side code does not know for sure that the message was displayed in the browser).  Theas.js takes care of clearing the error message automatically when the error message modal is displayed.

The way the error message is cleared is by issuing an async call back to the Theas server, to /async?cmd=clearerror In this way, by using the `if (! th.haveError())...` pattern described above, the error message modal will automatically be displayed, and the error message will be automatically cleared.

Alternately, the message could be cleared by calling `th.get('th:ErrorMessage', '')` in javascript prior to performing a form post, or by returning th:ErrorMessage=& in TheasParams from a stored procedure.  (Remember that th:ErrorMessage is a normal Theas control.)   

The stored procedure processing the form post can set th:ErrorMessage and return it in column TheasParams in the general resultset.  The Theas server will then receive this value, and will update the value of the th:ErrorMessage control.  The next page that is displayed will receive the th:ErrorMessage as a hidden form field, and th.haveError() in javascript will display a modal as needed.

Note that any sort of server-side error will be handled in this way:  errors that might occur in the Python code, errors explicitly raised due to business logic in the stored procedure, or unhandled errors in a stored procedure caught with a try/catch block.