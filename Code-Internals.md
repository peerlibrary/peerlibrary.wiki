In addition to [Meteor API](http://docs.meteor.com/), APIs of libraries we are using, APIs of internal and external services we are using, we use internal to the project APIs to keep things decoupled and with clear separation of concerns. Additionally, sometimes we augment or even modify other APIs for additional features we need. This page tries to document all this. **It means that sometimes official API documentation does not hold when programming for PeerLibrary.**

Meteor fork
-----------

We are using a [fork of Meteor](https://github.com/peerlibrary/meteor/tree/peerlibrary) with some additions which have not yet been merged upstream. In addition to some bugfixes, we have [changes to](https://github.com/peerlibrary/meteor/compare/master...peerlibrary):
 * allow specifying no encoding in HTTP calls to be able to get binary files
 * allow redefining an existing template, so that we can redefine some Accounts UI templates while keeping the rest
 * increase testing timeout because [PeerDB](https://github.com/peerlibrary/meteor-peerdb) tests take a long time where it seems things hang, but not really
 * allow setting initial static page `<title/>`
 * allow setting initial content of the static page `<body/>`
 * make all JavaScript files be loaded at the end of the `<body/>` so that content of the body (loading animation) is displayed while JavaScript files are being loaded

PeerDB
------

For database access we are using our reactive database layer called [PeerDB](https://github.com/peerlibrary/meteor-peerdb) which provides additional features like references, generators, triggers, migrations. All database collections, documents and access should be done through PeerDB and not through Meteor collections API.

meteor-middleware
-----------------

We use [meteor-middleware](https://github.com/peerlibrary/meteor-middleware) to define our publish endpoints. It allows easy post-processing and manipulation of published documents. Read its documentation how to use it, but the most basic use case is that instead of doing:

```
Meteor.publish 'publish-name', (argument1, argument2) ->
```

You do:

```
new PublishEndpoint 'publish-name', (argument1, argument2) ->
```

The publish function code can stay the same and you can refer to Meteor documentation and other resources how to write publish functions.

meteor-related and permissions
------------------------------

To define publish endpoints with reactive dependencies we use [meteor-related](https://github.com/peerlibrary/meteor-related). We use this extensively for handling permissions in PeerLibrary where we want to limit which documents are published based on user's permissions. Observe code patterns in existing publish endpoints to see how we are using our permissions when publishing data. In short, we have helper methods defined on PeerDB documents which allow you to limit queries and check for permissions.

Similarly, for modifying documents we are using Meteor methods which then use same PeerDB document methods for permission checks before allowing a modification.

meteor-router
-------------

We are using [meteor-router](https://github.com/peerlibrary/meteor-router/tree/peerlibrary) with [changes](https://github.com/peerlibrary/meteor-router/compare/master...peerlibrary) which allow us to define routers in a way that they can be resolved both on the client and server side which we use to parse links to PeerLibrary documents in HTML content.

For each PeerDB document you have also two template helpers available:

* `*PathFromId(documentId, optional)` – returns URL path to the document based on its ID, it tries to be smart and gives full URL path if data is available; sometimes you can pass also additional optional data which will help create URL path, if you have it available
* `*Reference(documentId, document)` – returns and object with:
  * `_id` – a document ID, useful when using in the template, eg., `{{#with annotationReference _id this}}...{{/with}}`
  * `text` – a canonical text to display for the link to the document, eg., `a:yHkbKzwiYbFioX5AT`
  * `title` – user friendly title for the link, like publication title

Persons instead of users
------------------------

We are using two PeerDB documents for users: `User`, which overlays Meteor Accounts users, and `Person`, which is our own collection. The reason why we have two collections is that we have also persons who are not users, eg., authors of publications which have not yet registered for the account. We are using `User` document only when dealing with registration, logging-in and linking with 3rd party authentication systems. For all other purposes in PeerLibrary we are using `Person` documents. `Person`s are referenced in all other documents, are displayed to users, have user's metadata and so on.

In client and server side code you can use helpers to access `Person` documents, similar to Meteor's helpers for Meteor Accounts users:

* `Meteor.person(userId, fields)` – calling without arguments it return a document for currently logged-in user, but you can specify alternative `userId` and/or fields to limit returned fields to (useful in reactive contexts where you might not want to register dependency on all fields)
* `Meteor.personId(userId)` – returns person ID for currently logged-in user or provided `userId`

Inside `Meteor.publish` context, `this` has `personId` available.

Template helpers available:
* `currentPersonId` – useful for checking if user is signed in or not (without registering any unnecessary reactive dependency on fields)
* `currentPerson` – whole Person document
* `currentUserId` – Meteor Accounts users analog, not really needed, but just to match existing `curentUser` provided by Meteor
