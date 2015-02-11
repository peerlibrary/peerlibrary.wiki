We are using young languages like [CoffeeScript](http://coffeescript.org/) and [Stylus](http://learnboost.github.io/stylus/) so best practices are not yet clearly established. Lint or similar tools which would help are not available as well. Still, we are trying to have a consistent code style to increase code readability. **Consistency is the main code style guideline** and if in doubt, try to find a similar existing code and style your code the same.

We do this because we never assume one person will be responsible for one part of code — everyone should be comfortable to understand and adjust any piece of code. As a coder you leave comments, not only for yourself, but for everyone, explaining how something is implemented, especially when it is not obvious. Maybe you came across some problems, while doing it the usual way, so you used a different approach. If you don't mention that, somebody coming after you might want to change it to the conventional way and run into the same problems. If you leave a comment, that information is not lost.

If you find in existing code anything you think should be improved for code style, please fix it and make a **separate** pull request for it, separate from any other code changes. It is much easier to review a pull request if it is only code style changes. And it is much harder to review a pull request if it is both code style and code itself changes. But do please do make pull requests for code style. Such contributions are a great way to get involved with the project and are an easy way to get accustomed to the code anyway. Make sure your pull request improves code style consistency though.

General Guidelines
------------------

- All code should be in English. 
- Be verbose, always spell out all names. You will sometimes see widely used abbreviations like `min`, `max` and `id` that have no chance to be ambiguous. That is OK. Use `itemCount` instead of `numItems`.
- For indentation we are using 2 spaces. 
- No trailing whitespace.
- Separate mathematical operators with spaces: `x = 10 + Math.log(3 * a)` and not `x = 10+Math.log(3*a)`.

### Blank lines

Use blank lines to organize long code blocks into units of what they do. Often a block is preceded by a comment, explaining what the block does. 

So-so:

    calculateStockValue = (name, quantity) ->
      symbol = searchForStockSymbol name
      price = getQuote(symbol)?.lastTradePrice
      return unless price
      quantity * price    

Better:

    calculateStockValue = (companyName, stockQuantity) ->
      # Look up stock price.
      stockSymbol = searchForStockSymbol companyName
      stockPrice = getQuote(stockSymbol)?.lastTradePrice
  
      return unless stockPrice

      # Calculate stock value.
      stockValue = stockQuantity * stockPrice  
  
      stockValue  
  
Breaking of code with blank lines helps someone new understand the code quicker when they read it. You are leaving little hints behind, what parts of code to understand as one unit, one step of your algorithm. Imagine you were writing the code to be published in an article and you try to make everything as easy to learn as possible. It's the same here, because we assume our teammates are going to use the code after us.

Comments always have one blank line before them, except when they are the first line of an indented block of code.

    for item in items
      # No new line above this comment.
      ...
  
    # New line above this comment.
    ...
 
### Line wrapping

We do not wrap lines except when logically reasonable or when it greatly increases readability (we still wrap logically and not just at the end of the line). 

We do wrap comments at the 120 characters right margin. If the comment wraps to two lines, balance the lines so they are both approximately the same length.

So-so:

    # This is a very long comment that exceeds  |
    # one line.                                 |

Better:

    # This is a very long comment               |
    # that exceeds one line.                    |

When the comment gets over two lines, you don't worry about this anymore:

    # This is an even longer comment that will  |
    # surely go over the two lines limit, since |
    # I'm using so many words.                  |

CoffeeScript
------------

### Naming conventions

- Variables, functions, methods, fields are all in `lowerCamelCase`.
- Classes are in `UpperCamelCase`. 
- `CONSTANTS_ARE_ALL_UPPER_CASE`. 
- We always use `@` instead of `this`.
- All jQuery variables start with a dollar sign (while DOM elements do not), e.g.
  ```
  $listItem = $('li')
  listItem = $listItem[0]

  button = event.target
  $button = $(event.target)
  ```
- Private methods and fields should be prefixed with underscore (`_`). 

### Parentheses

CoffeeScript allows many parentheses to not be used, but in practice this led to many bugs in the past, so while we are trying to not use many parentheses, if something is unclear to you, how it would be parsed, it might be to CoffeeScript as well. It is better to use parentheses than to have a bug.

This especially happens in nested function calls. `display getWidget(x, top), 100` is not the same as `display getWidget x, top, 100`.

Other uses of parentheses:
- Always for jQuery functions, because of chaining: ```$someElement.addClass('active').css(opacity:x)```. Do it even if it's just one call (we might need to add another later): ```$otherElement.removeClass('disabled')```.

  The exception is when we're constructing a parameter with indentation:
  ```
  $someElement.css
    left: 0
    top: 0
  ```
  In that case only do parenthesis if you are actually using chaining:
  ```
  $someElement.css(
    left: 0
    top: 0
  ).show()
  ```

- Like the last example above, we in general need parentheses when chaining, for example in mongo calls:
  ```
  numX = Collection.documents.find(
    name: 'x'
  ).count()
  ```

- Parentheses are common in math expressions because of precedence and non-associativity. Always use them when you're calling mathematical functions since they would usually appear in an equation too, e.g. *x = 1 + abs(a-b)* becomes `x = 1 + Math.abs(a - b)` and not `x = 1 + Math.abs a - b`.

- Also do not forget that you do need parentheses when calling a function without arguments: `someCursor.count()`. 

  This is only for CoffeScript. In Spacebars (html files), if you would reference the same `count` function on the template data context, you wouldn't need parentheses:
  ```
  <div>Total: {{count}}</div>
  ```

### Creating objects

CoffeeScript allows you to create objects just by indentation, which we try to use as much as possible.

    kids =
      brother:
        name: "Max"
        age:  11
      sister:
        name: "Ida"
        age:  9

### Strings

For constant strings we are using single quotes (`'`) and for all user-exposed strings we are using double quotes (`"`). This makes easier to find which strings should be possibly translated. 

We are using double quotes where we need CoffeeScript string interpolation as well (which we prefer over string concatenation). In that case, use spaces to separate the expression from the curly brackets:

`name = "#{ firstName } #{ lastName }"` and not `name = "#{firstName} #{lastName}"`

### Private members

We are trying to define clear APIs even internally. If you find a need to access private method or field from the outside, think about changing the API. Maybe subclassing, or by converting private method into public (and creating all necessary tests), or by defining a getter or setter for the field.

### Comments

Both standalone one-sentence one-line comments and multi-sentence comments should have grammatically correct punctuation.

- When you are explaining what the code will do, end the sentence with a dot. 

  ```
  # Calculate total value.
  value = quantity * price
  ```
- Short after-the-line comments (which should not be sentences) do not have an ending dot:

  ```
  Meteor.setTimeout ->
    ...
  , 10 # ms
  ```

- Titles that are separating sections of code are also not a sentence (no dot).

  ```
  # Vector operations
  dotProduct(vector1, vector2) -> ...
  crossProduct(vector1, vector2) -> ...

  # Matrix operations
  transform(vector, Matrix) -> ...  
  ```

TODO comments should be one-line only, with grammatically correct punctuation, and formatted exactly as:

    # TODO: Description of a TODO.

Including leading spaces, `:` and space after `:`, so that they can be easily parsed.

### Undefined

Never set variables to `undefined`, instead, use `null`.

### Errors

All errors that are thrown or passed to callbacks should all be instances of `Error`. They should not be instances of `Meteor.Error` unless they are errors meant to go over the wire via DDP. That is, only use a `Meteor.Error` to specifically tell the client something, not to indicate a programming error or an unexpected condition in common code.

When we catch errors we should always use verbose name for error variable, like:

    try
       ...
    catch error
       ...

### Event handlers

Because CoffeeScript returns automatically last value in the function, we explicitly add empty `return` to all event handlers, like:

    return # Make sure CoffeeScript does not return anything.

Otherwise we might sometimes return `false` which influences how the event is processed afterwards. This would be very hard to debug.

Event handlers on templates take two arguments: event and template. We should always use verbose names for those arguments, like:

    'click button': (event, template) ->

Stylus
------

CSS class names are all in lower case with hyphens between words. We use pure Stylus style without braces (`{}`) and colons (`:`) otherwise used in CSS. We nest and reuse as possible. If needed, we use double quotes (`"`).

Templates
---------

Templates are written in HTML5 and [Spacebars](https://github.com/meteor/meteor/tree/devel/packages/spacebars). We still try to write HTML tags as XHTML, self-closing tags (`<br />`) and nesting them correctly, defining boolean attributes as `attribute="attribute"`. We indent for everything, HTML nesting or Spacebars tags. We use double colons everywhere. `camelCase` for helpers. We do not put spaces after `{{` or before `}}`. So:

    {{error}}
    {{#each publications}}
      {{> publicationsItem}}
    {{/each}}

We document templates with inline comments and TODOs where we do use spaces to make them more readable:

    {{! TODO: Description of a TODO. }}
    {{! General comment }}
    {{!
      Long comment with multiple lines.
      Second line. Try to align them.
    }}

Since Meteor currently does not have support for template namespaces and all template names are global, the naming convention is that `_` is used as a namespace separator. So for example in package `foo` with template `listBars`, the template should be named `foo_listBars`.

Routes
------

Routes should be namespaced by using the `.` (dot) as a namespace separator. When used in packages, the first component should be the package name. For example if there is a package `foo` with route `list`, the route name should be `foo.list`.

Commit messages
---------------

Commit messages should be descriptive and full sentences, with grammatically correct punctuation. If possible, they should reference relevant tickets (by appending something like `See #123`) or even close them (`Fixes #123`). GitHub recognizes that. If longer commit message is suitable (which is always a good thing), first one line summary should be made (50 characters is a soft limit), followed by an empty line, followed by a multi-line message:

    Added artificially lowering of the height in IE. Fixes #123
    
    In IE there is a problem when rendering when user is located
    higher than 2000m. By artificially lowering the height rendering
    now works again.

Terminology
-----------

Here are the conventions we are using.

### Authentication ###

* Sign in
* Sign out
* Create account
* Email (without -)