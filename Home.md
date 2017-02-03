## Notes taken during development. ##

- Tool versioning and project setting inside global.json

Files in web applications
 - project.json
    - Dependency section -> managed by nuget packet manager. These are all listed inside this section.
    - Frameworks section -> describes which framework the application will use.
    - wwwroot -> root of website. Files served over HTTP, css and js files are available through this core file folder.
    - Startup.cs -> configuration sources and services
    - web.config -> instructs IIS on what to do when an HTTP request from the application

Adding new services
ConfigureServices() in Startup.cs will set up services inside the system. To add, you can do:

 - AddTransient() : Add single instance of service with variable lifetime
 - AddSingleton() : adds a single instance of a service used throughout the application
 - AddScoped() : add a service instance scoped to a single HTTP request
 - UseStaticFiles() : any request for a local file on disk will be served

Startup and Middleware
Middleware controls an application's response to HTTP requests
This is essentially a way to handle misc. events that occur from using a website.
Setting this up in .CORE is modifying code inside of Configure();
inside this, we invoke extension methods w/ IApplicationBuilder interface, to add middleware.

Logger
 - sees everything about incoming request
 - records information about the request
 - can change or reject request
 - Usually records information and passes along to ->

Authorizer
  - looks for access or cookie tokens, and allows the request to procede, or kill/redirect.

Router
  - looks at URL, determines next destination based on code.
  - if nothing found, might return 404 error, OR it can return control to the Authorizer, which can return to the Logger.

app.Run(async (context) => {

});

This is invoked for every HTTP request that arrives. This context object is set up each time and gives access to information on the request AND the response.

If nothing is passed as a param to middleware functions then...
"Terminal Middleware" 
 - When a request reaches this, it does not continue into anything else, because it doesn't call into anything else.

MVC
GOAL: to direct a request to a controller method.
Setting up ASP.NET MVC
1) install package dependency (services.AddMvc())
2) Add MVC services (what MVC requires at runtime)
3) Add middleware for MVC to receive requests.

Routing
"convention based routing" - providing templates for mvc that specify a controller and action name.
"attribute based routing" - Use C# attributes on controllers and methods in them that specify when to call a specific controller.

You can combine these!

Attribute based routing....
[Route("[controller]/[action]")]
At the top of a controller, this will default the application to
being ready for whatever the controller is in the namespace, and if it finds
actions of the same name entered within the controller, it will default to their execution path.

Steer away if possible from using HttpContext() inside of a controller.

ObjectResult()
 - defaults to serializing models into json or w/e.
 - This gives information from a model that can then be easily consumed by JS or JSON

Controller: Build a model, return a result.

Razor View Engine
 Views/ControllerName/x.cshtml

 "html" -> tab will auto complete basic html tags for a standard web page.
 Directives - Help specify for VS what namespace a specific object is expected to come from,
 which then enables intellisense and the like. THESE ARE LOWERCASE

Forms to Models
--Be careful about input models
there can always be something that tried to populate from the network request that you might not want set or even seen.
This is model binding. It tries to bind what is in the request to your model.

It is better to create a viewmodel with the specific properties you want to be set/changed in the request.

Data Annotations for models
1) minLength/maxLength
2) Range
3) RegularExpression
4) Display
5) DataType
6) Required
7) Compare

When writing an action that accepts posted form values,
use ValidateAntiForgeryToken! When operating with users w/ cookies
or form post acceptance.

Entity Framework migrations
  - c# code to create database, inside of which you can create a schema.
  This can be created dynamically by the framework based on logic.

Razor View Engine

@RendSection();
- specify a section by name anywhere and it can be dynamically rendered at this point in the application.
@RenderBody();
- Render a body of code from a separate view for use with shared views/controller objects.
@ViewBag
- Dynamically add metadata contextually relevant to a view

_ViewStart.cshtml
- remove duplicate code from codeblocks in individual views.
- set up code for views can also be placed here.
- This basically routes views and layouts according to how the application was set up.

_ViewImports.cshtml
- also influences views in the hierarchy.
- place common using directives to pull namespaces that views need
- if there are common namespaces used in multiple views, they can be referenced from this location.
- no HTML is rendered in this view. Simply holds commonly used namespaces/references

Tag Helpers >> these kick ass
- Help render HTML.
- Used instead of HTML helpers, they blend into the html more

Partial Views/Components
- view that renders just a part of a full view.
- used when view code needs to be reused in the application.

ASP.NET Identities ----
Authorize/AllowAnonymous
- attribute placable on controllers or actions, which will apply to all actions inside.
- MVC won't allow requests to reach an action protected by Authorize unless user also gives an authorization check.
- AllowAnonymous is Authorize BUT it is useful when there are 1 or 2 actions that might not need authorization that   deserve to live in the same space as the other logic for the controller.


When implementing extension methods for the IApplicationBuilder class, it is common
convention to put the file in the same namespace as IApplicationBuilder, Microsoft.AspNetCore.Builder

Large Javascript Presence in application***
 - Have a build process for all javascript with a "taskrunner". This concatinates all the .js files and minifies them to minimize the downloads for each page load.
 - Additionally, consider putting them into a content deliver network (CDN). This is run by microsoft.

<environment helper tag in html will tell the application to only render the following markup if a specific location has been hit.
EX:
<environment names="Development">
		<script src="/node_modules/jquery/dist/jquery.js"></script>
		<script src="/node_modules/jquery-validation/dist/jquery.validate.js"></script>
		<script src="/node_modules/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js"></script>
</environment>

This will only render the above jquery files and scripts if the application is operating under a Development environment setting.
asp-fallback-src: The local jQuery files to be used in case of a script load failure.
asp-fallback-test: conducts a test that the jquery was actually loaded. Then, if it fails it loads the fallback source above (local jQuery files).
