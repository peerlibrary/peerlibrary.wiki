_Please feel free to add any related projects you might know about, or update and contribute to the list. Tell us what you find good and bad and what should we learn from other projects. Have we missed something? Have we been too cursory? Is our information about a project obsolete?_

[openrev.org](http://www.openrev.org/)
--------------------------------------

openrev.org is a public web service that allows uploading and commenting papers online, much like PeerLibrary does. The development team consists of [of graduate students of Harvard University](http://www.openrev.org/about-us), and the website is public since August 12, 2014.

The source code of openrev.org is not freely available (yet?). Judging from the HTML and JavaScript code, openrev.org uses Drupal 7 with its [JavaScript functionality](https://www.drupal.org/node/121997). The interface is not reactive. Comments are stored in MarkDown. MathJax markup and image uploads in comment fields are allowed.

* [Twitter](https://twitter.com/OpenRevTeam)
* [Facebook](https://www.facebook.com/openrevteam)

[Hypothes.is](http://hypothes.is/)
----------------------------------

Hypothes.is will be an open platform for the collaborative evaluation of knowledge. It will combine sentence-level critique with community peer-review. It is building upon [Annotator](Related-Projects#annotator). Their aim is to allow people to annotate anything on the web. In comparison, PeerLibrary will also provide annotations for publications, but the main aim is more in being a cloud service for science community improving ways of finding and discussing scientific papers and scientific communication in general, making science more accessible to everybody. Annotations are only one part of this. A big part is having a community which can interact with others. Still, this means we share a same goal with Hypothes.is and can collaborate a lot. It is written in [Python](http://python.org/), [CoffeeScript](http://coffeescript.org/) and [Pyramid](http://www.pylonsproject.org/). [Alpha version](https://hypothes.is/alpha/). [Architecture diagram](http://imagedemo.dokku.hypothes.is/). [Source code](https://github.com/hypothesis).

**Collaboration:** The best would be to federate annotations through [open annotation standard](Related-Projects#open-annotation-standard). We could have a common browser addon so that users have to install only one addon and can get access to any service provided by the addon. We can reuse/share code. We can learn from their user interface.

**Good ideas:** [Fuzzy anchoring](http://hypothes.is/blog/fuzzy-anchoring/) and [cross format annotation](http://hypothes.is/blog/cross-format-annotation/). While PeerLibrary works mostly on scientific publications which do not change after publication, it is still important to remember that more open access publications there will be, publications will be available in multiple formats. Not to mention that for old publications there are often multiple versions of same paper scanned. So supporting multiple publications and fuzzy way of anchoring still applies to PeerLibrary.

[Annotator](http://okfnlabs.org/annotator/)
-------------------------------------------

The Annotator is an open-source JavaScript library and tool that can be added to any webpage to make it annotatable. [AnnotateIt](http://annotateit.org/) is a cloud service using this library. You can use it to provide annotation on your page or load it to annotate any web page. It is written in [CoffeeScript](http://coffeescript.org/) and [Node.js](nodejs.org). [Source code](https://github.com/okfn/annotator).

**Collaboration:** Annotator is used as a basis for [Hypothes.is](Related-Projects#hypothesis) so main ideas for collaboration are there. We can still reuse/share code (technology stack is close to ours).

**Good ideas:** [Plugin architecture](https://github.com/okfn/annotator#writing-plugins) to easy extend annotator.

[Open Annotation Standard](http://www.openannotation.org/)
----------------------------------------------------------

Open Annotation Data Model & Ontology specifies an interoperable framework for creating associations between related resources, annotations. [Specification](http://www.openannotation.org/spec/core/).

**Collaboration:** Use the data model to be interoperable with other platforms. Get involved with Open Annotation community.

[SelectedPapers](http://selectedpapers.net/)
--------------------------------------------

Federation protocol for discussion of scientific papers through social networks and a project indexing them. Uses hashtag `#spnetwork` and publication ID prefixes `arXiv:`, `PMID:` and `doi:`. It uses [more hashtags](http://docs.selectedpapers.net/hashtags.html) to provide categorization, recommendations and peer review. It is written in [Python](http://python.org/) and [CherryPy](http://www.cherrypy.org/). [Paper](http://www.frontiersin.org/Computational_Neuroscience/10.3389/fncom.2012.00001/abstract). Blog [1](http://johncarlosbaez.wordpress.com/2013/06/07/the-selected-papers-network-part-1/), [2](https://johncarlosbaez.wordpress.com/2013/06/14/the-selected-papers-network-part-2/), [3](https://johncarlosbaez.wordpress.com/2013/07/12/the-selected-papers-network-part-3/), [4](https://johncarlosbaez.wordpress.com/2013/07/29/the-selected-papers-network-part-4/). [Source code](https://github.com/cjlee112/spnet).

**Collaboration:** Integrating [SelectedPapers protocol](http://docs.selectedpapers.net/) to import and export annotations, that is, federate with SelectedPapers network.

**Good ideas:** Collecting annotations and comments from social networks so that discussions can happen there as well and still be attached to the publications. Pro-actively using social networks to broadcast your interactions with publications, so that your interactions are not locked into the site and available only to users of the site, but to people outside as well.

[nb](http://nb.mit.edu/)
------------------------

Written in [Python](http://python.org/) and [Django](https://www.djangoproject.com/). [Paper](http://people.csail.mit.edu/karger/Papers/nb.pdf). [Source code](https://github.com/nbproject/nbproject).

[KnowNodes](http://www.knownodes.com/)
--------------------------------------

KnowNodes is a decentralized way for groups of people with different needs to organize their knowledge and actions in an open way. It allows users to define relations between arbitrary web resources. By defining such relations, they create bi-directional and annotated link between those resources. It is written in [CoffeeScript](http://coffeescript.org/) and [Node.js](nodejs.org). [Source code](https://github.com/CyberCRI/KnowNodes).

**Collaboration:** Because our annotations will be able to link to external resources as well, together with commentary of this link, we could provide an integrated interface for KnowNodes as a special type of annotation for this purpose, federating data.

**Good ideas:** All content is licensed under [CC-0](https://creativecommons.org/publicdomain/zero/1.0/) (public domain dedication) which really makes sharing, use, reuse and remix easy. Attribution requirement of other CC licenses really creates a problem when you have many sources of data combined in one page, which happens with annotations.

[MyScienceWork](http://www.mysciencework.com/)
----------------------------------------------

A European start-up with a goal to diffuse information and knowledge in a free and accessible way. Many ideas are similar to PeerLibrary and technical implementations interesting. For example, you can read publications in the browser where they render it through their custom PDF to HTML translator, including images and mathematical formulas, additionally providing links between references. Sadly, for reading more than one page they require you to register. They do not provide any annotation or other interaction features while reading. They provide a social network experience with a wall to post messages to your followers. It seems a lot of effort has been put into building a corpus of publications and rendering it in the browser. Project is not open source and no public API is available. As such it looks like yet another walled garden trying to lock users in. They do promote open access.

**Collaboration:** Possibly federate publications and parsed meta-information about publications, links between publications and so on. They could integrate some of our features if codebase is compatible. Probably they could easily integrate [Hypothes.is](Related-Projects#hypothesis) with their PDF renderer.

**Good ideas:** Rendering PDFs directly with the browser, without canvas. Providing social network aspects (although it would be probably better just to build upon existing like [SelectedPapers](Related-Projects#selectedpapers) is doing).

[ShareLaTeX](https://www.sharelatex.com/)
-----------------------------------------

Online LaTeX editor for collaborative editing.

**Collaboration:** We could integrate so that their users can open rendered final papers in PeerLibrary. [#158](https://github.com/peerlibrary/peerlibrary/issues/158)

[writeLaTeX](https://www.writelatex.com/)
-----------------------------------------

Online Collaborative LaTeX Editor. [Developer documentation](https://www.writelatex.com/devs).

**Collaboration:** We could integrate so that their users can open rendered final papers in PeerLibrary. [#158](https://github.com/peerlibrary/peerlibrary/issues/158)

***

To be added:

[GrowUp](http://vimeo.com/27498340)

[figshare](http://figshare.com/)

[Scholarpedia](http://www.scholarpedia.org/article/Main_Page)

[PaperRater](http://www.paperrater.org/)

[Discourse](http://www.discourse.org/)

[Disqus](https://disqus.com/)

[reddit](http://www.reddit.com/)

[Mendeley](http://www.mendeley.com/), [resources](http://resources.mendeley.com/)

[Linked Data](http://linkeddata.org/)

[Digress.it](http://digress.it/)

[Reflect](http://engage.cs.washington.edu/reflect/)

[Journal Lab](http://www.journallab.org/)

[Scribd](http://www.scribd.com/)

[citeulike](http://www.citeulike.org/)

[Episciences](http://episciences.org/)

[Annotum](http://annotum.org/)

[PubPeer](https://pubpeer.com/)

[altmetrics](http://altmetrics.org/), [manifesto](http://altmetrics.org/manifesto/)

[Rap Genius](http://rapgenius.com/)

[ISSUU](http://issuu.com/)

[Open Science Framework](https://openscienceframework.org/)

[JournalFire](http://journalfire.com/)

[OpinionSpace](http://opinion.berkeley.edu/)

[Altmetric](http://www.altmetric.com/)

[EasyChar](http://www.easychair.org/)

[Casetext](https://casetext.com/)

[Public Knowledge Project](http:/pkp.sfu.ca/)

[ReadCube](http://www.readcube.com/)

[Papers](http://www.papersapp.com/)

[co-ment](http://www.co-ment.com)

[Editorially](https://editorially.com)

[Xanadu](http://xanadu.com/)

[Authorea](https://www.authorea.com/)

[African Human Rights Case Law Analyser](http://dev.ihrda.org/)

[ECHR CaseLaw Collection](http://echr.ketse.com/)

[diigo](https://www.diigo.com/)

[Academia.edu](http://www.academia.edu/)

[Free Law Project](http://freelawproject.org/)

[DocumentCloud](https://www.documentcloud.org/home)

[Draft](https://draftin.com/)

[ResearchGate](http://www.researchgate.net/)

[SciRate](https://scirate3.herokuapp.com/)

[Fidus Writer](http://fiduswriter.org/)

[FreeFullPDF](http://www.freefullpdf.com/)

[ImpactStory](http://impactstory.org/)

[Neuro-Cloud](http://www.neuro-cloud.net/)

[Schollit](http://www.schollit.com/)

[eLife Lens](http://lens.elifesciences.org/)

[PaperCritic](http://www.papercritic.com/)

[Cyberleninka](http://cyberleninka.ru/)

[Pubget](http://pubget.com/)

[Sparrho](http://www.sparrho.com/)

[colwiz](http://www.colwiz.com/)

[Utopia Docs](http://utopiadocs.com/)

[crossref](http://www.crossref.org/)

[PubMed Commons](http://www.ncbi.nlm.nih.gov/pubmedcommons)

[Publons](https://publons.com/)

[Zotero](http://www.zotero.org/)

[Google Scholar](scholar.google.com)

[DataCite](http://www.datacite.org/)

[Dryad](http://datadryad.org/)

[perma.cc](http://perma.cc/)

[Overview](https://www.overviewproject.org/), [project](http://overview.ap.org/)

[Nature Network](http://network.nature.com/)

[Scitable](http://www.nature.com/scitable)

[BiomedExperts](http://www.biomedexperts.com/)

[CCSd](http://ccsd.cnrs.fr/)

[CritSuite](http://zesty.ca/crit/)

[Open Archives Initiative Protocol](http://www.openarchives.org/OAI/openarchivesprotocol.html)

[Liberating Research](http://www.lib-res.org/)

[Peer Evaluation](http://peerevaluation.org/)

[Public Knowledge Project](https://pkp.sfu.ca/), [Open Journal Systems](http://pkp.sfu.ca/ojs/)

[The Open Academic Environment](http://www.oaeproject.org/)

[DataThief](http://www.datathief.org/)

[ScienceOpen](https://www.scienceopen.com/home)

[Google Docs Viewer](https://docs.google.com/viewer)

[BookShout](http://info.bookshout.com/)

[Web Viewers](http://webviewers.org/xwiki/bin/view/Main/WebHome)

[ViewerJS](http://viewerjs.org/)

[Google Scholar Library](http://googlescholar.blogspot.co.uk/2013/11/google-scholar-library.html)

[ResourceSync](http://www.openarchives.org/rs/toc)

[Annotation Ontology](https://code.google.com/p/annotation-ontology/)

[Domeo](http://swan.mindinformatics.org/)

[unglue.it](https://unglue.it/)

[A.nnotate](http://a.nnotate.com/)

[The Winnower](https://thewinnower.com/)

[Utopia Documents](http://utopiadocs.cs.man.ac.uk/)

[Open Video Annotation Project](http://www.openvideoannotation.org/index.php)

[Academic Torrents](http://academictorrents.com/)

[PubChase](https://www.pubchase.com/)

[Critique It](https://edu.critiqueit.com/)

[Opening Science](http://www.openingscience.org/)

[Journal Article Tag Suite](http://jats.nlm.nih.gov/)

[Annotea](http://www.annotea.org/)

[OA Sandbox](http://oa-sandbox.org/)

[Microsoft Academic Search](http://academic.research.microsoft.com/)

[AcaWiki](http://acawiki.org/Home)

[ScienceGist](http://www.sciencegist.com/)

[Notable PDF](http://www.notablepdf.com/), [Chrome extension](https://chrome.google.com/webstore/detail/notable-pdf-%E2%80%93-viewer-and/ecnphlgnajanjnkcmbpancdjoidceilk?hl=en-US&utm_source=hn)

[OSC SciNet](http://scinet.osf.io/)

[Fargo.io](http://fargo.io)

[Center for Open Science](http://centerforopenscience.org/)

[Sciencescape](https://sciencescape.org/)

[Partridge project](http://papro.org.uk/)

[Open Repository](http://www.openrepository.com/)

[Annotorious](https://annotorious.github.io/)

[iCyte](http://www.icyte.com/)

[ArchivesSpace](http://archivesspace.org/)

[Calaméo](http://en.calameo.com/)

[The Open Journal](http://theoj.org/)

[Peerage of Science](http://www.peerageofscience.org/)

[Standard Analytics](http://www.standardanalytics.io/)

[SocialCite](http://www.social-cite.org/)

[Faculty of 1000](http://f1000.com/)

[Nanopub.org](http://nanopub.org/wordpress/)

[Overleaf](https://www.writelatex.com/overleaf)

[Axios review](http://axiosreview.org/)

[SciPlore](http://sciplore.org/)

[SciRate](https://scirate.com/)

[Scholastica](https://scholasticahq.com/)

[Scholarometer](http://scholarometer.indiana.edu/)

[KWARC](https://kwarc.info/)

[SharePoint](http://www.vizit.com/sharepoint-pdf/)

[Feedbooks](http://www.feedbooks.com/)

[Pundit](https://thepund.it/)

[Citation Style Language](http://citationstyles.org/)

[Open Scholar](http://www.openscholar.org.uk/)

[Academic Karma](http://academickarma.org/)

[ParsCit](http://aye.comp.nus.edu.sg/parsCit/)

[Open Syllabus Project](http://opensyllabusproject.org/)

[DataCite](http://www.datacite.org/)

[Article-Level Metrics](https://articlemetrics.github.io/)

[citoid](https://www.mediawiki.org/wiki/Citoid)

[Common Libraries](http://commonlibraries.cc/)

List of many more: http://dirtdirectory.org/categories/annotation