By their activity on PeerLibrary, users gain or lose site reputation (not to be confused with their academic/scientific reputation). Site reputation is measured in karma points. Based on how much karma points you have, you can do various things with PeerLibrary operation and content. The idea is that through gaining reputation, the user learns how to operate PeerLibrary and work with content, while at the same time gain trust and understanding of the whole community, and community's perception of what are positive and negative interactions, what should be encouraged and discouraged.

_"Karma points" is a working name, feel free to propose a better name, but we would like it to be different than reputation points so that it is not confused with academic/scientific reputation._

In general, various actions have various societal/community cost and various complexity in reversing them. For example, adding a spammy public annotation has low community cost (mostly just a nuisance) and can be dealt with easily. Changing the publication title and thus its slug can make publication URL less stable, but still easily reversed. On the other hand, wrongly merging two publications together into one can require quite some work to be correctly reversed, especially if discovered after some time.

At the same time we want users to be empowered and feel safe in being active on the site. We want users to add annotations if they want, correct publication metadata including publication title, or merge publications together. There are costs if done wrongly, but gains of having active users and collaboration are much larger. So the question is how can the community help users and guide them towards lively and positive interaction with PeerLibrary and its content.

To address this, all interactions with PeerLibrary are possible at all times no matter your reputation. (With a possible exception of access to privacy sensitive data.) Any user can see what features and possibilities PeerLibrary provides for site operations and content. The difference is how the invoked action is executed. Can the user only propose an action and other users have to confirm it, or can the user execute the action immediately.

Each action requires some level of karma points to be bid for its execution. If a user has enough points for a given action, action can be executed immediately as user can bid all necessary karma points themself. Otherwise the action becomes just a proposal for the action and other users can bid for or against the action.

When a user reaches reputation which allows immediate execution of a given action, it is said that the user reached the privilege of that action. The privileges are not really privileges, but more a mark of graduation for a specific aspect of the site. Even after reaching a privilege for a given action, user can still decide to bid less in a particular case, if he or she is unsure about the action.

While PeerLibrary provides some expected ways of interaction with the site, it is the community which gives you (peer) feedback and evaluates your interactions. We are all learning how to do that and how to put [our principles](Principles) to life.

Each action has two levels of karma points:
* an execution level, when an user can directly execute the action, without having to consult anybody else in the community
* a user maximum, a maximum amount of karma points any user can bid for a given action

The second limit allows actions which always require multiple users to agree on them.

For example, annotating can have execution level low and user maximum equal. Anybody can propose a merge, but wrong execution costs (reversing is hard), so a high execution level is suitable. On the other hand, reversing of a user ban from the site is technically relatively easy, but social consequences can be high. Thus, multiple users might be required to always bid.

There are two ways on how the community provides a feedback on actions:
* with bidding on actions pending execution in moderation queues
* through widgets around the site providing feedback (for example, upvoting or downvoting of annotations)

TODO: How does one gain or loose reputation (karma points) based on community feedback? The idea is that reputation is lost only if it is misused. Otherwise it slowly builds up through actions. More complex actions one successfully proposes, more karma points he or she gains. Multiple users can bid together on a complex action even if none of them have enough points individually and thus gain more reputation. Or, a user might already have enough karma points so he or she can operate independently.

Actions
-------

* Making a public annotation.
* Making a public highlight.
* Tagging a publication, person, annotation, highlight with a public existing tag.
* Creating a new public tag.
* Metadata changes.
* Maintaining a publication.
* Duplicate entity resolution (so some publications or persons can be one and same person), merging entities, deciding which entity stays as primary and which are merged into.
* Linking authenticated users to automatically made persons. (Already covered by entity resolution?)
* Linking persons to the publication as an author. (Or is this already covered by metadata changes?)
* Marking pages in the PDF as hidden by default (for pages which are not the publication content but where attached to PDF in the process of PDF creation). (Is this just a special case of tagging?)
* Marking pages in the PDF as image-only which should be OCRed. (Is this just a special case of tagging?)
* Marking pages in the PDF as badly OCRed. (Is this just a special case of tagging?)
* Editing a text layer of a PDF (fixing badly OCRed pages).
* When having multiple PDFs or formats for the same publication, deciding which one is the best to use.
* Adding additional URLs where PDF or other formats for that given publication can be obtained.
* Processing the crawled publications. [#169](https://github.com/peerlibrary/peerlibrary/issues/169)

TODO: Is providing feedback on other users' actions action as well? Can anybody provide feedback on any action or are some karma points needed?

Miscellaneous
-------------

* User gets 500 karma points if validates the e-mail address.
* User gets 100 karma points for each external authentication or other service it links the account to.
* User gets 50 karma points if he or she reads privacy policy (we could embed some secret link or button into the text).
* User gets 50 karma points if he or she reads terms of use  (we could embed some secret link or button into the text).