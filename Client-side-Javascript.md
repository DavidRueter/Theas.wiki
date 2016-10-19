Values for form fields are generally rendered in HTML using Jinja2 filters like this:

    {{ data.EmployerJob.JobTitle|theasInput(id="JobTitle",
    name="EmployerJob:JobTitle", placeholder="", class="form-control input-md",
    required="true") }}

This causes HTML to be rendered something like this:

    <input id="JobTitle" name="EmployerJob:JobTitle" placeholder="" 
     class="form-control input-md _thControl" required="true"
     style="visibility:hidden"
     value="some value from the specified field"/>

Since this is rendered as an HTML string, the value must be percent-encoded so as to prevent special characters like embedded quotes from breaking the HTML.  Theas takes care of this encoding automatically.

In the client-side javascript, assuming that `<script src="Theas.js"></script>` is present as normal, Theas will automatically take care of decoding the values automatically as well.

So as to prevent displaying encoded characters before decoding is complete, Theas automatically renders the form field with style="visibility:hidden", and automatically adds the class "_thControl".  When the Theas javascript has completed percent decoding of the values, it automatically changes the style of "_thControl" fields to style="visibility:visible".

Sometimes we may wish to have some javascript code execute after percent decoding is complete.  For example, if we have data in a text area that will be managed by a WYSIWYG HTML editor, we may wish to defer initialization of the HTML editor until after the value has been percent decoded.  To do this, you can call th.ready() as follows:

    <script type="text/javascript">
    $(document).ready(function () {

            th.ready(function() {
                //activate Froala HTML editor
                $('#jobDescription').froalaEditor();
            });

    });
    </script>

In other words, th.ready() works much like $(document).ready(): it defines a function to be executed with Theas is ready (when percent decoding has been completed).



