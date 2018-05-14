A website is generally comprised of a number of HTML pages.  Each page generally has one or more link to a different page.
These links are generally a URL to a specific location, and may either be absolute (and thus contain the complete URL beginning with HTTP://) or relative to the site (containing no leading slash).

So a page named Page1 might have a link to Page2 like this:
  `<a href=”Page2.html”>Go to Page 2</html>`

When the link is clicked, the browser navigates to Page2.

Or, in the case of an absolute link:
  `<a href=”http://someothersite.com/somepage.html”>Visit another site</html>`

When the link is clicked, the browser navigates to somepage.html from the specified site.
In this way, the determination of what page the browser is to display is explicitly determined by the URL included in the href attribute.

But consider what happens when someone visits a website without specifying a particular page.  For example, what if a user opened a new browser tab and went to http://www.mysite.com … what page should be shown?  This URL does not include an indication of the page.  (A URL that indicates a specific page would be like http://www.mysite.com/Page3.html ... where Page3.html is the specific page on the server located at www.mysite.com)

When a specific page is not requested by the browser, the web server needs to decide what to serve up.  Normally, for a public-facing website, the web server has a list of pages to try to serve if the page is not specified in the URL.
For example, the web server at www.mysite.com might be set up to look for default pages in the following order:

1.	Index.html
1.	Index.htm
1.	Default.html
1.	Default.htm

Thus when a request comes in to the server without a page specified, the server will look to see if there is a document Index.html on the server.  If so, it serves it up.  If not, it goes on to Index.htm:  if it exists, it serves it up.  If not, it goes on to Default.html… and so on.

If no document is found to match any of the default pages to be searched, the web server may respond with a general hard-coded “welcome” page for the server.  Some servers may display a list of links to available documents.  Some servers may return an error, or redirect the browser to a different site.

The point is this:  even in the case of a simple website that uses only static HTML pages, there are times when the browser doesn’t specify a specific page to serve.  In these cases the web server needs to decide what page to serve.

With dynamic web sites and web applications, determining what content to send to the browser is even more challenging.  Instead of simply depending on hard-coded URLs in href attributes, data from a database and/or logic in the application may instead dictate what should be served.

Consider a simple web application that has a login screen.  If a browser visits that site and the user is not logged in, the user should be served the login screen.  But if a browser visits that site (same URL) and the user IS logged in, the user should be served the secure page instead of the login screen.

Things become even more complex when other business logic in the application needs to determine what content should be served to the browser.  And add to that the complexity of user-initiated navigation to specific pages such as through a menu:  it could be that the user’s click should influence what is shown, but that the application needs to make a decision in view of that click.

For example, suppose that when a user logs in the system checks to see if the user’s password is about to expire.  If the password is about to expire, the system should serve up the change password screen.  Otherwise, the system should serve up Page1.

Then in Page1, the user clicks on a link to go to AdvancedFeature1.  The system looks at the user’s account, and determines whether the user has permissions to go to that page.  If the user does have permission, the system should serve up AdvancedFeature1.  If the user does not have permission, the system should serve up either an error page or a page explaining how the user can upgrade to unlock this feature.

This whole business of determining what content to actually send to the browser gets complicated in a hurry.  This work of determining what content to serve is called “routing”, because the application needs to determine what page to route the user to.

Some places with information that may influence routing decisions include:
* Static HTML links
* Links stored in a database
* Web server business logic
* Client-side (javascript) business logic
* Session state
* Database state
* Server state
* …and more

Since there are so many different factors that can influence routing decisions, it can get confusing keeping things straight.

For example, if code in the web server application says to go to Page8 but javascript in the browser explicitly requests Page9 which one is right?  Which content should be served up?

To deal with this complexity web application developers sometimes use 3rd party routing libraries.  For example, Microsoft provides URL routing in ASP.net  (see https://docs.microsoft.com/en-us/aspnet/web-forms/overview/getting-started/getting-started-with-aspnet-45-web-forms/url-routing )

The basic idea is that when the browser requests a URL, the URL is parsed into segments according to patterns defined in a route table.  The route table may have placeholders to indicate variable data embedded in the URL.  Microsoft’s documentation uses this example:
          routes.MapPageRoute(
              "ProductsByCategoryRoute",
              "Category/{categoryName}",
              "~/ProductList.aspx"
          );
Category/{categoryName}

This statement adds a route named ProductsByCategoryRoute.  This route will apply if the URL from the browser matches Category/xxx.  If the route applies, xxx will be taken to be the value of categoryName, and then the web server will load the ProductList.aspx page and will pass into it the categoryName.  The output from processing of ProductList.aspx will be sent to the browser.

If the browser requested a URL of http://mysite/Category/abc the router would break this URL down into segments and would understand that the Category route should be taken, and that abc is the value of the categoryName variable… and the actual content would be generated by the HTML and code in ProductList.aspx.
In summary, routing is simply the means by which a URL is mapped to the page that should generate content for the response


Traditional web sites and many web applications use pages.  For example, the browser might make a request to a URL, and the web server then serves up one page of information that is displayed in the browser.  A link is clicked, and the browser requests a different URL and the web server then serves up a different page of information.

An alternate approach that is sometimes used in modern web applications and some web sites is a “single page application”.  This means that the browser makes a request to a URL, and the web server then serves up one page (as normal).  This page is made up of HTML, CSS, and JavaScript like any other web page.  The difference is that the JavaScript in this page is actually an application that runs that updates things in the browser’s window.

For example, this application might display some menu buttons.  When a button is clicked, instead of the browser navigating to a different URL, no request is sent to the web server at all.  Instead, the JavaScript application that is running simply take appropriate action based on the click, and updates the window accordingly.
Some people think that SPA’s are a good thing and think that they provide a better user experience.  Some people think that they are a bad thing, saying that they are more complicated to create, harder to support, face challenges with search engines, don’t work natively with the browser’s “back” button, and don’t deliver as good of a user experience.

In a single-page application, there aren’t really “pages” to route to.  (I guess it would be possible to have a JavaScript router load pages from URLs and make these available inside a SPA…but this doesn’t seem to be too useful.)  Instead, the JavaScript app would simply update the browser window with new content as needed.
If using Vue.js (a JavaScript library for updating the browser window) you could use a router to route URLs to Vue “components”.  Each Vue component would be responsible for generating content for the view indicated by the route.
