PeerLibrary is supporting both private and public interactions with same publications and this page describes our permissions model to provide the balance between private and public use, while respecting the copyright of publications.

Publications
============

Reading
-------

 * public:
   * _open access_ – publication is open access and anybody can read it and access its subentities (annotations, highlights) (annotations and highlights can be further restricted)
   * _closed access_ – publication is closed access, one has to have access (eg., institutional access, TODO: Currently not implemented yet) or show that they have access to the content of the publication (eg., by importing its PDF) to be able to read it, but metadata and access to subentities is available to anybody
 * _private_ – publication is private, meaning only those explicitly listed as having access (directly or through groups) can read it and access the publication and its subentities

In addition, PeerLibrary site admins can access any publication (mostly used for debugging purposes and support) and any publication an user has in their library is always available to the user. If publication is public and later on it is switched to private, anyone who added the publication to their library will retain access to it. Rationale is that PeerLibary is a (collaborative) publication reader in the cloud. If you use it to read and organize publications and import your big collection of them (the one you were building up for years), you want to retain access to those publications in the cloud no matter how other users decide that permissions on the publication should be for new readers. In addition, if you would download a publication when it was public to your computer and store it there, you would retain access to it even if the publication was later on made private. Because we want to encourage use of a collaborative reader as this is the best way we can build knowledge on top publications together, we would like to not provide any incentive for users to download publications and read them outside the collaborative environment. So in this case we behave like a desktop application even if we are in the cloud.

Open and closed access is meant for otherwise publicly published publications, while private publications are meant for those who prefer that their not yet published publications are discussed in private. It is not reasonable to make a published publication private because anyone who has access to it can gain access to it (by for example importing its PDF). But at the same time, somebody who has a PDF of an unpublished publication probably should be easily connected with others discussing the publication by simply importing it.

Modifying metadata
------------------

Metadata of the publication can be modified:
 * for public publications by:
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
   * a publication maintainer
 * for private publications by:
   * a PeerLibrary site admin
   * a publication maintainer

Publication maintainers are appointed by anyone who can modify permissions. User who first imported a given publication becomes the publication maintainer automatically.

TODO: We might support that other users propose metadata changes.

Modifying permissions
---------------------

Permissions of the publication can be modified:
 * for public publications by:
   * anyone with enough karma points (TODO: Currently not implemented yet)
   * a PeerLibrary site admin
   * a publication administrator
 * for private publications by:
   * a PeerLibrary site admin
   * a publication administrator

Publication administrators are appointed by anyone who can already modify permissions. User who first imported a given publication becomes the publication administrator automatically.

Publication administrators are publication maintainer automatically (because they could anyway give themselves necessary permissions).

Adding annotations and highlights
---------------------------------

Users can add highlights if they have read access to the publication content. Users can add annotations if they have read access to the publication, but not necessary to the content (they will have harder time linking to highlights, thought).

TODO: Adding public annotations and highlights will be limited by karma points.

