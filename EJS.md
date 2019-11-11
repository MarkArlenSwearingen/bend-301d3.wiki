EJS

https://ejs.co/
 EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. 
 
 Begin with index.ejs loading variables.
 Note that there is an option for /destroy that will remove DOM tags.
 Loops can be completed by iterating over an array.  Fantastic for adding content to the DOM.  Package specific notation is simple.
 if statements are incorporated.
 Partials are native to EJS.  These partials can be linked to other EJS files.  It's an excellent use case for a navigation bar, footer or header that should be the same on all pages.
 Layouts are not native to EJS but are easily supported.  They allow you to switch views going from URL to URL.  Use a package express-ejs-layouts.  Remember to NPM install.  There is some setup required.
 var = expressLayouts = require(express-ejs-layouts');
 app.use(expressLayouts);
 The <%- body> in layout.ejs can be used to remove the content betweeen <body> and </body>.   It uses a wrapper to do similar work to the partials in that the use case would be a navigation bar or footer.
 
 
 https://github.com/scotch-io/node-ejs/blob/master/views/pages/index.ejs
 What is the callback function used to insure that the include work correctly as mentioned in Caveats at 
 https://ejs.co/
 I was expecting to find some code in server.js.
 
Most of EJS will work as expected; however, there are a few things to note:

Obviously, since you do not have access to the filesystem, `ejs.renderFile` won't work.
For the same reason, includes do not work unless you use an include callback. Here is an example:
let str = "Hello <%= include('file', {person: 'John'}); %>",
      fn = ejs.compile(str, {client: true});

fn(data, null, function(path, d){ // include callback
  // path -> 'file'
  // d -> {person: 'John'}
  // Put your code here
  // Return the contents of file as a string
}); // returns rendered string

in one of John's videos he has:

app.get('/about', function(request, response){
response.render('about');
})