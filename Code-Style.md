We are using young languages like [CoffeeScript](http://coffeescript.org/) and [Stylus](http://learnboost.github.io/stylus/) so best practices are not yet clearly established. Lint or similar tools which would help are not available as well. Still, we are trying to have a consistent code style to increase code readability. **Consistency is the main code style guideline** and if in doubt, try to find a similar existing code and style your code the same.

All code should be in English. Be verbose, always spell out all names. For indentation we are using 2 spaces. We do not wrap lines except when logically reasonable or when it greatly increases readability (we still wrap logically and not just at the end of the line). No trailing whitespace.

If you find in existing code anything you think should be improved for code style, please fix it and make a **separate** pull request for it, separate from any other code changes. It is much easier to review a pull request if it is only code style changes. And it is much harder to review a pull request if it is both code style and code itself changes. But do please do make pull requests for code style. Such contributions are a great way to get involved with the project and are an easy way to get accustomed to the code anyway. Make sure your pull request improves code style consistency though.

CoffeeScript
------------

Variables, functions, methods, fields are all in `lowerCamelCase` and classes in `UpperCamelCase`. `CONSTANTS_ARE_ALL_UPPER_CASE`. We always use `@` instead of `this`.

CoffeeScript allows many parentheses to not be used, but in practice this led to many bugs in the past, so while we are trying to not use many parentheses, if something is unclear to you how would be parsed, it might be to CoffeeScript as well, and use parentheses. It is better to use parentheses than to have a bug.

Similarly, CoffeeScript allows you to create objects just by indentation, which we try to use as much as possible.

For constant strings we are using single quotes (`'`) and for all user-exposed strings we are using double quotes (`"`). This makes easier to find which strings should be possibly translated. We are using double quotes where we need CoffeeScript string interpolation as well (which we prefer over string concatenation).

We are trying to define clear APIs even internally. Private methods and fields (methods and fields not really designed to be accessed from outside) on objects should be prefixed with underscore (`_`). If you find a need to access private method or field directly, think about changing the API. Maybe subclassing, or by converting private method into public (and creating all necessary tests), or by defining a getter or setter for the field.

Both standalone one-sentence one-line comments and multi-sentence comments should have grammatically correct punctuation, ex., they should end with a dot. The only exception is for short after-the-line comments which do not have an ending dot:

    Meteor.setTimeout ->
      ...
    , 10 # ms

TODO comments should be one-line only, with grammatically correct punctuation, and formatted exactly as:

    # TODO: Description of a TODO.

Including leading spaces, `:` and space after `:`, so that they can be easily parsed.

Never set variables to `undefined`, instead, use `null`.

All errors that are thrown or passed to callbacks should all be instances of `Error`. They should not be instances of `Meteor.Error` unless they are errors meant to go over the wire via DDP. That is, only use a `Meteor.Error` to specifically tell the client something, not to indicate a programming error or an unexpected condition in common code.

Because CoffeeScript returns automatically last value in the function, we explicitly add empty `return` to all event handlers, like:

    return # Make sure CoffeeScript does not return anything.

Otherwise we might sometimes return `false` which influences how the event is processed afterwards. This would be very hard to debug.

Event handlers on templates take two arguments: event and template. We should always use verbose names for those arguments, like:

    'click button': (event, template) ->

When we catch errors we should always use verbose name for error variable, like:

    try
       ...
    catch error
       ...

Stylus
------

CSS class names are all in lower case with hyphens between words. We use pure Stylus style without braces (`{}`) and colons (`:`) otherwise used in CSS. We nest and reuse as possible. If needed, we use double quotes (`"`).

Templates
---------

Templates are written in HTML5 and [Handlebars](http://handlebarsjs.com/) extended [by Meteor](https://github.com/meteor/meteor/wiki/Handlebars). We try to still write HTML tags as XHTML, self-closing tags (`<br />`) and nesting them correctly, defining boolean attributes as `attribute="attribute"`. We indent for everything, HTML nesting or Handlebars tags. We use double colons everywhere. `camelCase` for helpers. We do not put spaces after `{{` or before `}}`. So:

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

### Namespacing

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