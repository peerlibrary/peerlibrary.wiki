_Brainstorming, feel free to add your own ideas. We will filter and prioritize them later and create a roadmap._

## Natural search & autocompletion ##

Facebook-like search by natural-language parsing of the search query.

## Instant search ##

While searching, results immediately appear.

## Discussions ##

Each paragraph can have a discussion, alongside the publication itself.

## Collaborative notes ##

Each paragraph can have collaborative notes, alongside the publication itself.

Personal ones, too.

## Collaborative meta-data editing ##

Wikipedia-stype.

## Self-publishing ##

Authors can upload their own publications and submit them into for a publication.

Author can always add a publication to their personal collection. But if they want it to appear in search and publicly, they have to submit for a publication.

## Crowdsourced peer-review and ranking ##

Before publishing and afterwards.

When the author decides to publish a private version publicly, publication is in an intelligent manner assigned to relevant peer-reviewers and results aggregated. If overall feedback is positive, publication is made public.

After publication, users can provide various feedback on the publication:
* open/read it
* discuss it, engage in writing notes
* follow discussions and notes
* star/bookmark publications/add to their collection
* provide positive or negative reviews

There should be a difference between "liking" or "disliking" something and evaluating the publication on some more scientific terms as "good" or "bad". The latter should have an explanation why the evaluation is done like this. And possibly the author can then confirm or rebuke the evaluation.

All this can then be used to improve on initial peer-review results. Initial peer-review is just a threshold to get a publication into a wide community scrutiny.

We do not want a global score for authors, who is higher or lower, or publications. We want peer-review just to influence the order of search results for each particular search query. It might be that for some search query one publication is higher than the other and for the other search query is vice-versa. Or this could happen even for same query but different users, if different users "trust" authors differently.

Question: With latter, aren't we creating a filter bubble if we allow that publications which align better with one users are higher than for some other user? On the other hand, if somebody is interested in more obscure fields, we should provide him or her with relevant results for this field.

Question: If our data will be public through public API, what prevents somebody else to compute a global score for authors? Is this really bad?

Question: We could learn what are personal opinions and make sure that each user does not get only results which are confirming his or her opinion, but also oppose, if such exist. We could try to learn how field is partitioned (authors staring/liking/following/citing each other) and if we know that they are on the same topic, just that they are of opposite view, we could try to cross-pollinate communities with ideas between those partitions. If we learn which publications partition the field, we could propose this publication initially higher in the search results to see how the user will rate it.

## Versions ##

Publications can have multiple versions.

In general, everything is versioned, nothing is deleted, audit log is retained.

Where collaborative authoring is possible, real-time feedback and real-time authoring should be preferred (more Google Docs than Wikipedia).

## Public API ##

For integration of 3rd part applications.

## Store related data ##

Authors can attach all relevant data directly to the publication, allowing easier evaluation of the conclusion by others.

Question: How to deal with privacy of this data? We could store it, but not just everybody could download it. We could have author-defined processes how to ask for access to this data.

## Site reputation ##

(Not to be confused with reputation of the author.)

User can gain various content-related, moderation-related, and administration-related privileges by being engaged on the site. In a StackOverflow manner. With this we hope to create self-moderating and self-administering community.

## Social aspects ##

Users can follow (subscribe to news about) each other, can like/star publications and comments.

## Personal library ##

Users can add/bookmark publications into their personal library (can be private or public).

This somehow relates also to publications they personally uploaded.

This should help authors maintain their personal bibliographies and manage their references.

Question: What exactly is the difference between staring/following and add/bookmarking a publication?

## Personal profile page ##

Users should be able to have a personal profile page which they can share and others can immediately see what they are interested in, what they are publishing, so it can become their scientific identity page.

## Embedded bibliography ##

A way to embed author's bibliography into their homepage.

This could be also an example of using our public API.

## Deep linking ##

URL should always present current visual state of the site's interface so that user can easily share it with others and others do not have to click and open windows or whatever to get to the same state. Eg., somebody reads a page of the publication and has a particular comment for one paragraph displayed. If he or she shares this, the other person should get exactly the same comment displayed.

## Private publications ##

We should encourage users to upload their private documents as well, to use the same system they know, PeerLibrary, to discuss them and collaborate with others, making new and new versions.

Question: For this, they should probably be able to create some (concept of) groups/projects for easier sharing between common collaborators?

## Institutional accounts ##

We should provide ways for institutions, universities, departments to create profile pages where they can aggregate publications of their members. Users should be able to be members of multiple institutions.

Institutions should be able to submit publications in the name of the authors.

Question: Do we simply in general allow that users can submit publications for anybody? What is the relation of the user who submitted the publication to the publication? Does he or she retain any specific privileges over the submission or are publications simply administrated collaboratively once they are published?

## Private and institutional peer-review ##

Users with private publications or institutions submitting publications could want internal peer-review to happen between members of the institution. Main use case here are conferences, where a conference can create an institutional account, upload some publications and its members can then peer-review them in the same automatic manner as general submissions, only peer-reviewers are selected between members.

Question: How does this internal peer-review relate to site-wide peer-review? If publications pass it, do we also make publications site-wide? Maybe we should simply see standing of peer-reviewers site-wide and see if the publication would pass site-wide threshold and publish them or start collecting additional peer-reviews otherwise.

Question: Do we really need internal peer-reviews? Wouldn't it be easier for conference organizers if they could tap into the whole community to peer-review publications? But then publications could leak before being presented at the conference? But this is probably issue already with site-wide peer-reviews?

## Editor selections ##

We could offer users to create personal collections of publications. Other users could not just subscribe to their own publications, but also to publications they picked for collections. So we could have not just search-based discovery of publications, but a more personalized approach, where users themselves would pick publications. Combined with institutional accounts this could be a way to run reading clubs, where reading club with suggest new readings through this feature.

Question: Do we really want this to integrate into the site? Or should this be done by third-party services? Or even simply through blogs and social networks? On the other hand, Pinterest is all just about that and it seems a valuable service to provide to our users as well.

## Links between papers ##

We should collect information about links between papers: is paper citing another paper, does paper seems duplicate (plagiarism?) of another paper, is paper a continuation (new version?) of another paper, from same author or from other authors. So it would be useful not to just have links into the past (what the paper cites) but also into the future (who cites this paper) and horizontally (what is similar around, but not necessary directly linked).

This links could be made clickable directly on the displayed publication from the relevant part of the text (like citation).

## External links ##

Similar to internal links (links between papers) we could encourage users to add links to outside sources. For example, for less known terms they could make links to Wikipedia. So along the discussions and notes we could support making publications more "hyper" and linked to other web resources. In this way PDFs would become less static. While it is hard (impossible) to change PDFs it is relatively easy to overlay over them, in the sense of creating links for text displayed.

## Glossary ##

Collaborative glossary of scientific terms and being possible to click on words in the displayed publication and retrieve their defintions.

Question: Should this be just external links?

## Rich-text references ##

All text input forms are rich-text but users can trigger some special links by typing a reference (similar to how Facebook allows you to tag people in posts and comments). We could support:
* @user
* %paragraph
* #wikipedia_reference/keyword, #wikipedia_reference#section
* &other_paper, &other_paper%paragraph, &other_paper#section

## LaTeX support ##

You can use LaTeX if you type it in ``$ $`` for inline and ``$$ $$`` for stand-alone.

Question: How does one type $ itself? How do we escape?

## Collect comments on publications from Twitter ##

Collect comments on publications from Twitter in a similar way [#arseniclife](http://www.slate.com/articles/health_and_science/science/2011/05/the_discovery_of_arsenicbased_twitter.single.html) hashtag was used.

## P2P or federation of installations ##

To assure longevity of publications, comments, notes and everything else added to the PeerLibrary, it should support federation of all this data among many installations. The idea is that people can deploy their own installations and decide which part of all data published to federate. Maybe all, but maybe some will select only fields they personally are interested it. By having such federation built-in it would be much easier to establish redundancy, but also mirrors all around the world, getting data closer to users.

## Calendar for science events ##

We could provide a calendar for science events and a way for people to know where they can meet some other researcher they are interested in meeting. To facilitate getting researchers to know each other personally. We could even provide some way for them to find each other in a big conference.