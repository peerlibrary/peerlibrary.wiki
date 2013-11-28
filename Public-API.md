Server side PeerLibrary publishes data through [Distributed Data Protocol](https://en.wikipedia.org/wiki/Distributed_Data_Protocol) (DDP). Client side PeerLibrary itself uses this protocol to communicate with the server. Thus, you can build your own interface to PeerLibrary data or your own service or tool based on PeerLibrary data by using DDP.

Protocol uses a [publish-subscribe](https://en.wikipedia.org/wiki/Publish-subscribe_pattern) messaging pattern which allows faster propagation of changes to consumers. See [DDP specification](https://github.com/meteor/meteor/blob/master/packages/livedata/DDP.md) for more details. There are DDP clients in various languages:
* [pyddp](https://github.com/foxdog-studios/pyddp), Python
* [ObjectiveDDP](https://github.com/boundsj/ObjectiveDDP), Objective-C
* [DDPClient.NET](https://github.com/sonyarouje/DDPClient.NET), .NET
* [java-ddp-client](https://github.com/kutrumbo/java-ddp-client), Java
* [node-ddpclient](https://github.com/alansikora/node-ddpclient), JavaScript, node.js
* [node-ddp-client](https://github.com/oortcloud/node-ddp-client), JavaScript, node.js, more callback style approach

Data License
============

All public data available through public API is licensed worldwide under [CC0](https://creativecommons.org/publicdomain/zero/1.0/) (public domain) license. In other words, all data is seen as a common good and dedicated to the public domain. Although under this license there is no legal requirement of attribution, do not forget that using works of others without properly citing sources can be seen as plagiarism.

For private data (private publications, private annotations, etc.) users retain full ownership, copyright and other rights and even if you can access private data by using public API in the name of the user, you should consult the user about the conditions under which you can use their private data.

DDP Endpoints
=============

Server side PeerLibrary publishes data through multiple endpoints to which your DDP client can subscribe. Stability of this endpoints differ and behavior and semantics of less stable endpoints can change while we develop PeerLibrary further. While you can use them all, we encourage you that for production use you use only stable endpoints.

Please provide us with feedback on our DDP endpoints. Currently, they are defined around needs of PeerLibrary client side. If you need some other endpoints or different semantics of existing ones, please share with us your use case. Same goes for less stable endpoints, if you are using them, tell us and explain why they are important to you.

TODO: Make a list of available endpoints [#173](https://github.com/peerlibrary/peerlibrary/issues/173)