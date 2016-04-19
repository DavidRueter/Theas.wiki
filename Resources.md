The Theas server retrieves resources like HTML and HTML templates from the database (tblSysWebResources).

A resource is basically just a unique name and the data to use or serve up.

Ways resources can be used:

1. HTML file to be sent to the browser as-is (with no template processing)
1. HTML template (Jinja2 template) to be rendered by the server to generate HTML to send to the browser
1. Static Block of HTML or text, to be included in an HTML file or template (such as common navigation)
1. Other type of data--such as CSS, JS, JPG, PNG, etc.  (However you might want to serve these up via an external CDN or web server.)

Additionally, each resource can be flagged to require authentication.  If this flag is set, the resource will be served only if there is an active session with a logged-in user.  (If there is not, the server will redirect the browser to the login page.)


Each resource record contains the following fields:

1. ResourceCode is the unique code by which this resource will be identified.  ResourceCode may be a simple string like "Template1", may be more like a file name like "index.htm", or may be more like a path such as "/portal/orderhistory.html"  In other words, resources are not hierarchical, but may use codes that emulate a hierarchical structure.

1. Description is a human-readable description of the resource to help ease administration.

1. ResourceText is where the actual contents of the resource (i.e. the HTML) are usually stored.  If the resource has binary data, such as a JPG or PNG, see the ResourceData field.

1. Flags:
  1. Is Public:  This resource may be served up directly on the internet to any browser that requests it
  1. Is Static Block:  This resource may be included into other HTML and template resources.  For inclusion in a template, the template may simply inject this static block using normal Jinja2 syntax, like this:  {{ data._Local.theasStaticBlocks['MySharedNav'].data }} (where "MySharedNav" is the resource code of the static block.  For inclusion in an HTML file, the HTML file will use something like this:  $__thInclude_MySharedNav

1. LanguageID is left NULL if the resource pertains to the default language.  If there are to be different versions of the same resource for different languages, an integer may be stored in LanguageID to indicate which language this specific template record is for.
