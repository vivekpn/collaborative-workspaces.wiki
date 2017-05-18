Collaborative Editor
1. [Exploiting single-user web applications for shared editing: a generic transformation approach](http://dl.acm.org/citation.cfm?id=2187978)
2. [CoRED: browser-based Collaborative Real-time Editor for Java web applications](http://dl.acm.org/citation.cfm?id=2145399)


Operational Transformation
1. [Consistency in Real-time Collaborative Editing Systems Based on Partial Persistent Sequences](https://smartech.gatech.edu/handle/1853/31372)
2. [Differential synchronization](http://dl.acm.org/citation.cfm?id=1600198)

P2P Messaging
1. [Leveraging WebRTC for P2P content distribution in web browsers](http://ieeexplore.ieee.org/abstract/document/6733637/)
2. [Logoot-Undo: Distributed Collaborative Editing System on P2P Networks](http://ieeexplore.ieee.org/abstract/document/5374392/)

Emscripten
1. [Emscripten: an LLVM-to-JavaScript compiler](http://dl.acm.org/citation.cfm?id=2048224)

PubSub
1. [A Comparative Study of Pub/Sub Methods in Structured P2P Networks](http://link.springer.com/chapter/10.1007/978-3-540-71661-7_37)


***

Source: http://stackoverflow.com/a/26567834/3844728
  Operational Transformation: E.g.
        Google Wave OT. The approach is based on the so called Jupiter approach.
        ShareJs. Based on the same OT algorithm as Google Wave OT.
        Coweb-jsoe. Based on COT - a very sophisticated OT approach that also supports p2p message propagation.
        OpenCoweb. It leverages OpenCoweb-jsoe in order to provide a full-fledged Framework for a lot of similar problems.
        OT.js is based on the operation-types of ShareJs.
        DriveSDK. A very interesting API that can do a lot of things - e.g. collaboration on graphs.
        SwellRT is a Fork of Apache Wave. Is is federated, and supports rich text.

    Differential Synchronization:
        Diff-Match-Patch from Neil Fraser.
        MobWrite leverages the Diff-Match-Patch algorithm.

    CRDT (Commutative Replicated Data Type):
        There are a lot of different CRDT algorithms that allow the implementation of shared types. Some CRDTs work with P2P message propagation, some rely on client-server models
        Yjs allows you to share arbitrary data types (RichText, Array, Hash Maps, .. extendable). Offline support and support for P2P communication protocols (there are modules for XMPP, Websockets, and WebRTC)
        SwarmJS Client server shared database with offline support. Works well with React
        Woot An implementation of the Woot CRDT
        CRDT Another CRDT implementation
