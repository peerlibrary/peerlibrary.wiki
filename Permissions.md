PeerLibrary is supporting both private and public interactions with same publications and this page describes our permissions model to provide the balance between private and public use, while respecting the copyright of publications.

[Publications](Entities#publication)
====================================

Reading
-------

 * public:
   * open access – publication is open access and anybody can read it and access its subentities (annotations, highlights) (annotations and highlights can be further restricted)
   * closed access – publication is closed access, one has to have access (eg., institutional access, TODO: Currently not implemented yet) or show that they have access to the content of the publication (eg., by importing its PDF) to be able to read it, but metadata and access to subentities are available to anybody
 * private – publication is private, meaning only those explicitly listed as having access (directly or through groups) can read it and access the publication and its subentities

In addition, PeerLibrary site admins can access any publication (mostly used for debugging purposes and support) and any publication an user has in their library is always available to the user. If publication is public and later on it is switched to private, anyone who added the publication to their library will retain access to it. Rationale is that PeerLibary is a (collaborative) publication reader in the cloud. If you use it to read and organize publications and import your big collection of them (the one you were building up for years), you want to retain access to those publications in the cloud no matter how other users decide that permissions on the publication should be for new readers. In addition, if you would download a publication when it was public to your computer and store it there, you would retain access to it even if the publication was later on made private. Because we want to encourage use of a collaborative reader as this is the best way to build knowledge on top publications together, we would like to not provide any incentive for users to download publications and read them outside the collaborative environment. So in this case we behave like a desktop application even if we are in the cloud.

Open and closed access is meant for otherwise publicly published publications, while private publications are meant for those who prefer that their not yet published publications are discussed in private. It is not reasonable to make a published publication private because anyone who has access to it can gain access to it (by for example importing its PDF). But at the same time, somebody who has a PDF of an unpublished publication probably should be easily connected with others discussing the publication by simply importing it.

Modifying metadata
------------------

Metadata of the publication can be modified:
 * for public publications by:
   * a publication author
   * a publication maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private publications by:
   * a publication author
   * a publication maintainer (person or group)
   * a PeerLibrary site admin

Publication maintainers are appointed by anyone who can modify permissions.

TODO: We might support that other users propose metadata changes.

TODO: Modifying publication author might be a special case because it grants permissions?

TODO: What about merging publications together (duplicate entity resolution)?

Modifying permissions
---------------------

Permissions of a publication can be modified:
 * for public publications by:
   * a publication administrator (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private publications by:
   * a publication administrator (person or group)
   * a PeerLibrary site admin

Publication administrators are appointed by anyone who can already modify permissions. User who first imported a given publication becomes the publication administrator automatically.

Publication administrators are publication maintainers automatically (because they could anyway give themselves necessary permissions).

Adding annotations and highlights
---------------------------------

Users can add highlights if they have read access to the publication content. Users can add annotations if they have read access to the publication, but not necessary to the content (they will have harder time linking to highlights, thought).

TODO: Adding public annotations and highlights to public publications will be limited by karma points.

Manage related jobs
-------------------

Related jobs of the publication can be managed:
 * for public publications by:
   * a publication author
   * a publication maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private publications by:
   * a publication author
   * a publication maintainer (person or group)
   * a PeerLibrary site admin

[Annotations](Entities#annotation)
==================================

Reading
-------

 * public – annotation is public and anybody can read it and access its subentities (comments)
 * private – annotation is private, meaning only those explicitly listed as having access (directly or through groups) can read it and access the annotation and its subentities

Users can access annotations only if they can access the publication as well.

Modifying annotation
--------------------

Content of an annotation can be modified:
 * for public annotations by:
   * an annotation author
   * an annotation maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private annotations by:
   * an annotation author
   * an annotation maintainer (person or group)
   * a PeerLibrary site admin

Annotation maintainers are appointed by anyone who can modify permissions.

An annotation can be removed by anyone who can modify it.

TODO: We might support that other users propose content changes directly (and not just through comments).

Modifying permissions
---------------------

Permissions of an annotation can be modified:
 * for public annotations by:
   * an annotation administrator (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private annotations by:
   * an annotation administrator (person or group)
   * a PeerLibrary site admin

Annotation administrators are appointed by anyone who can already modify permissions. Author becomes the annotation administrator automatically.

Annotation administrators are annotation maintainers automatically (because they could anyway give themselves necessary permissions).

Adding comments
---------------

Users can add comments if they have access to the annotation.

TODO: Adding comments to public annotations will be limited by karma points.

[Highlights](Entities#highlight)
================================

Reading
-------

Users can access highlights only if they can access the publication content as well.

Modifying highlight
-------------------

A highlight can be modified by:
 * a highlight author
 * anyone with enough karma points (TODO: Currently not implemented yet)
 * a PeerLibrary site admin

TODO: Currently modifying a highlight is not implemented yet.

A highlight can be removed by anyone who can modify it.

TODO: What if a highlight is referenced by some annotation? Should we warn then? Disallow? (This in fact goes for any entity which can be referenced by an annotation.) Maybe we should make it that a highlight author can modify a highlight just until somebody else references it as well (after that they have to have satisfy other conditions).

TODO: What about merging highlights together which are in fact the same part of a publication?

[Comments](Entities#comment)
============================

Reading
-------

Users can access comments only if they can access the annotation as well.

Modifying comment
-----------------

Content of a comment can be modified by:
 * a comment author
 * anyone with enough karma points (TODO: Currently not implemented yet)
 * a PeerLibrary site admin

A comment can be removed by anyone who can modify it.

[Persons](Entities#person)
==========================

Reading
-------

Persons are always public.

TODO: But access to some profile elements could probably be limited. Like e-mail address.

Modifying person
----------------

A person can be modified by:
 * a person themself
 * a person maintainer (person or group)
 * anyone with enough karma points (TODO: Currently not implemented yet)
 * a PeerLibrary site admin

Person maintainers are appointed by anyone who can modify permissions.

A person can be removed by anyone who can modify permissions. (Because persons are used for permissions as well.)

TODO: We might support that other users propose person changes.

TODO: What about merging persons together (duplicate entity resolution)?

Modifying permissions
---------------------

Permissions of a person can be modified:
 * a person administrator (person or group)
 * anyone with enough karma points (TODO: Currently not implemented yet)
 * a PeerLibrary site admin

Person administrators are appointed by anyone who can already modify permissions. Creator of a person becomes the person administrator automatically. Person becomes their own person administrator automatically.

Person administrators are person maintainers automatically (because they could anyway give themselves necessary permissions).

Assigning authorship
--------------------

TODO: How we deal with assigning authorship of publications?

[Groups](Entities#group)
========================

Group names are not unique.

Reading
-------

 * public – group is public and anybody can read it and access it
 * private – group is private, meaning only those explicitly listed as having access (directly or through groups) can read it and access it

Group members have always access to a group.

Because groups are used also for permissions existence of a private group can be sometimes observed through permissions.

Modifying group
---------------

Metadata of the group can be modified:
 * for public groups by:
   * a group maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private groups by:
   * a group maintainer (person or group)
   * a PeerLibrary site admin

Group maintainers are appointed by anyone who can modify permissions.

A group can be removed by anyone who can modify permissions. (Because groups are used for permissions as well.)

Modifying permissions (group membership)
----------------------------------------

Permissions of a group and group membership can be modified, for both public and private groups by:
 * a group administrator (person or group)
 * a PeerLibrary site admin

Group administrators are appointed by anyone who can already modify permissions. Creator of a group becomes the group administrator automatically.

Group administrators are group maintainers automatically (because they could anyway give themselves necessary permissions).

Members of a group can decide to make their membership private or public.

Work inside a group
-------------------

Working inside a group, for both public and private groups by any member of the group. If the group is public, all work in the group is visible to everyone, if it is private, work is visible only to those who have access to it.

[Collections](Entities#collection)
==================================

Reading
-------

 * public – collection is public and anybody can read it and access it
 * private – collection is private, meaning only those explicitly listed as having access (directly or through groups) can read it and access it

Modifying collection
--------------------

Adding/removing from the collection and modifying its metadata can be done:
 * for public collections by:
   * a collection author (person or group)
   * a collection maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private collections by:
   * a collection author (person or group)
   * a collection maintainer (person or group)
   * a PeerLibrary site admin

Collection maintainers are appointed by anyone who can modify permissions.

A collection authorship can be transferred by anyone who can modify permissions.

A collection can be removed by anyone who can modify it.

Modifying permissions
---------------------

Permissions of a collection can be modified:
 * for public collections by:
   * a collection administrator (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private collections by:
   * a collection administrator (person or group)
   * a PeerLibrary site admin

Collection administrators are appointed by anyone who can already modify permissions. Author becomes the collection administrator automatically.

Collection administrators are collection maintainers automatically (because they could anyway give themselves necessary permissions).

TODO: Should there be discussions/commenting of collections? Collections where one can propose changes? Or even work collaboratively together on a collection (based on karma points, requiring much less points that maintenance)? So along with public and private, a collaborative option could be possible?

[Tags](Entities#tag)
====================

There are four tag types:
 * public owned – public tags owned and maintained by the owner (trademark tags, institutional tags, endorsement tags, etc.) (TODO: Currently not implemented yet)
 * public confirmed – public tags created by the community, maintained by the community (TODO: Currently not implemented yet)
 * public unconfirmed – public tags created by the community, but not yet reviewed/confirmed/maintained by the community
 * private – private tags for internal/personal use

Tag names are not unique.

Reading
-------

 * public – tag is public and anybody can read it and access it
 * private – tag is private, meaning only those explicitly listed as having access (directly or through groups) can read it and access it

Modifying metadata
------------------

Description and metadata of the tag can be modified:
 * for public owned tags by
   * a tag maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for public confirmed tags by:
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for public unconfirmed tags by:
   * a tag maintainer (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private tags by:
   * a tag maintainer (person or group)
   * a PeerLibrary site admin

Tag maintainers are appointed by anyone who can modify permissions.

All tags except public owned tags can be removed by anyone who can modify its metadata. Public owned tags can be removed by anyone who can modify its permissions.

When public unconfirmed tags become confirmed, current maintainers and administrators loose permissions over the tag. By creating a public unconfirmed tag you are contributing it to the commons/community and once the community adopts it you will not have (necessary) permissions over it anymore (except if you have enough karma points). If this is not what you want, you can request public owned tag or create a private tag.

TODO: What about merging tags together (duplicate entity resolution)?

Modifying permissions
---------------------

Permissions of a tag can be modified:
 * for public owned tags by
   * a tag administrator (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for public confirmed tags by:
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for public unconfirmed tags by:
   * a tag administrator (person or group)
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
 * for private tags by:
   * a tag administrator (person or group)
   * a PeerLibrary site admin

Tag administrators are appointed by anyone who can already modify permissions. Author becomes the tag administrator automatically.

Tag administrators are tag maintainers automatically (because they could anyway give themselves necessary permissions).

Tagging
-------

 * public owned – owner can decide if anybody can use the tag to tag, can propose the tag, or if only an explicit tagger (person or group) can tag
 * public confirmed, public unconfirmed, private – whoever can access the tag can tag with the tag

For public owned tags, tag taggers are appointed by anyone who can modify permissions.
