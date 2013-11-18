By their activity on PeerLibrary users gain or loose site reputation (not to be confused with their academic/scientific reputation). Site reputation is measured in karma points. Based on how much karma points you have, you can do various things with PeerLibrary operation and content. The idea is that through gaining reputation user learns how to operate PeerLibrary and work with content, while at the same time gain trust and understanding of the whole community, and community's perception of what is positive and negative, what should be encouraged and discouraged.

_"Karma points" is a working name, feel free to propose a better name, but we would like it to be different than reputation points so that it is not confused with academic/scientific reputation._

Privileges
----------

To not overwhelm novice users with too many possibilities and responsibly, and to limit misuses, some interactions with PeerLibrary are possible once you achieve some level of site reputation (karma points). The goal is that all aspects of operation and content can be expressed through those privileges and that any user can potentially achieve those privileges. The privileges are not really privileges, but more a mark of graduation for specific aspects of the site. While gained privileges allow you to interact with PeerLibrary in new ways, it is the community itself which gives you (peer) feedback and evaluates your interactions. We are all learning how to do that and how to put [our principles](Principles) to life.

_All this is loosely based on Stack Overflow [reputation](http://meta.stackoverflow.com/help/whats-reputation) and [privileges](http://stackoverflow.com/help/privileges?tab=all), so feel free to raise concerns if some good feature there is missing here, or that we might do something differently._

Process
-------

In general, various actions have various societal/community cost and various complexity in reversing them. For example, adding a spammy public annotation has low community cost and can be dealt with easily. Changing the publication title and thus its slug can make publication URL less stable, but still easily reversed. On the other hand, wrongly merging two publications together into one can require quite some work to be correctly reversed, especially if discovered after some time.

At the same time we want users to be empowered and feel safe in being active on the site. We want users to add annotations if they want, correct publication metadata including publication title, or merge publications together. There are costs if done wrongly, but gains are much larger. So the question is how can the community help users and guide them towards lively interaction with PeerLibrary and its content.

To address this, each action has two levels of karma points needed:
* a privilege level, when an user achieves access to it
* an execution level, when an user can directly execute the action, without having to consult anybody else in the community

Privilege level approximately relates to how familiar user has to be with PeerLibrary, content and the community, and what cost the action has if it is misused. Execution level signals how hard is to reverse the action. For example, annotating can have both of those low, and probably even equal. Proposing a merge does not necessary require much (downside is just more work for others to verify the proposal), execution does (reversing is hard). On the other hand, banning an user from the site requires a very good understanding of how the community operates and what is acceptable and not, reversing is technically relatively easy, but social consequences can be high.

The general workflow once a user has a privilege to invoke some action is:
* user proposes an action, for example, change of publication metadata, and stakes some amount of their karma points
* community confirms or opposes an action by staking some amount of their karma points
* when a threshold or karma points for or against is reached, action goes or not into the effect

Rationale is that reputation is lost only if it was misused. Otherwise it slowly builds up through time.

The interface for this should be of course very simple, but in the background we can compute things in a more involved manner.

List
----

* user can help process the crawl queue [#169](https://github.com/peerlibrary/peerlibrary/issues/169)
* user can process duplicate entity resolution queue (so some publications or persons can be one and same person), merges entities, decide which entity stays as primary and which are merged into
* user can propose entities for merging
* user can propose changes to metadata
* user can change metadata directly & can approve proposed changes
* user can propose that some user is a given person entity
* user can process queue of proposals for linking users and persons
* user can propose that some person is an author of the publication (isn't this metadata already?)
* user can process queue of linking authors and publications
* user can mark pages in the PDF as hidden by default (for pages which are not the publication content but where attached to PDF in the process of PDF creation)
* user can mark pages in the PDF as image-only which should be OCRed
* user can mark pages in the PDF as badly OCRed and propose manually improvements to the text
* user can edit text layer of PDF
* user can propose text PDF edit layer changes
* when having multiple PDFs for the same publication, decide which one is the best to use
* user can propose/add additional URLs where PDF or other formats for that given publication can be obtained
* user can make a public annotation
* user can make a public highlight

### Miscellaneous ###

* User gets 500 karma points if validates the e-mail address.
* User gets 100 karma points for each external authentication or other service it links the account to.