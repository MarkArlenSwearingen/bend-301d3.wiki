Welcome to the bend-301d3 wiki!

Handlebars

You may remember my presentation on bicycles so you will not be surprised to learn that I also like handlebars.
We do need to put things into context.  Both literally and figuratively.
The ten minute guide has buttons for HTML and JS.  If you didn't click on JS, I recommend that you do so.  
The var context contains the data object that is being merged into the templates.  

An analogy would be for a mail merge application.  The content is the address list that is being provided to the word processor to generate the mailing with content specific to each individual.


 https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes
  // This is the default context, which is passed to the template
  var context = {
    people: [ 
      { firstName: 'Homer', lastName: 'Simpson' },
      { firstName: 'Peter', lastName: 'Griffin' },
      { firstName: 'Eric', lastName: 'Cartman' },
      { firstName: 'Kenny', lastName: 'McCormick' },
      { firstName: 'Bart', lastName: 'Simpson' }
    ]
  };
  
   // Define our data object
  var context={
    "city": "London",
    "street": "Baker Street",
    "number": "221B"
  };
  
    // Define our data object
  var context={
    "description": {
      "escaped": "Using {{}} brackets will result in escaped HTML:",
      "unescaped": "Using {{{}}} will leave the context as it is:"
    },
    "example": "<button> Hello </button>"
  };

 // We will call this template on an array of objects
  var context = {
    animals:[
      {
        name: "cow",
        noise: "moooo"
      },
      {
        name: "cat",
        noise: "meow"
      },
      {
        name: "fish",
        noise: ""
      },
      {
        name: "farmer",
        noise: "Get off my property!"
      }
    ]
  };