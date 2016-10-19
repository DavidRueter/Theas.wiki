Server-side errors result in a special Theas control named th:ErrorMessage being updated with an error message.

If th:ErrorMessage is not set or is set to an empty string, no error has occurred.  If an error has occurred, the value of th:ErrorMessage will provide information about the error.

When a server-side error occurs, usually we want the application user to see some sort of error message in the the browser.  To facilitate this, Theas.js provides a function for displaying a modal with the error message if one is present.  To use this capability, include javascript on the page as follows:

`$(document).ready(function () {`
  `if (! th.haveError()) {`
     `... include any normal javascript to be executed here`
  `}`
`});`