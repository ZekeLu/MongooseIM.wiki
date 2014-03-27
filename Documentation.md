1. Get to know MongooseIM

    **Overview**
    MongooseIM (previously esl-ejabberd) is Erlang Solutions' robust and efficient XMPP server aimed at large installations. Specifically designed for enterprise purposes, it is fault-tolerant, can utilize resources of multiple clustered machines and easily scale in need of more capacity (by just adding a box/VM). It provides support for WebSockets and reimplemented BOSH.

    **Architecture**

    MongooseIM brings configurability, scalability and fault-tolerance to the core XMPP feature - routing messages. 
It’s architecture is based on a set of pluggable modules enabling different features including:

    - Websockets

    - BOSH

    - MUC (Multi-User chat)

    - Rosters

    - MAM (Message Archive Management)

    - Last activity

    - Metrics

    - Offline messages

    - Privacy settings

    - vCards


    This modular architecture allows high cutomisability and easy access to the desired features.  



    MongooseIM enables authenticating users using external or internal databases (Mnesia, SQL), LDAP or external scripts. It also allows connecting anonymous user, when required.


    For storing persistent data MongooseIM uses Mnesia (distributed internal Erlang database) and also MySQL and Postgres (SQL databases). On demand, MongooseIM can be customised to work with a database chosen by the customer.

    Basic MongooseIM session storage is handled in Mnesia but using Redis is also possible.

    **Deployment and managing**

    MongooseIM can be deployed for a number of scenarios fitting customer needs. The default installation setup consists of a singe MongooseIM node using Mnesia, so it does not require any additional services. This primary system is sufficient for fast deployment and connecting XMPP clients.

    A more scalable solution would be deploying MongooseIM with an external database for persistent data. Such installation setup requires a cluster of MongooseIM nodes, an external database and a load balancer to manage the traffic from the client applications.
    If deployed on a 16 GB RAM machine with at least 4 cores a single MongooseIM node can handle 200-300 K online users.
    This setup is suitable for systems up to 10 nodes.

    If the service requires a cluster of more than 10 nodes, we recommend using Redis instead of Mnesia for session storage. To avoid a single point of failure, setting up a master-slave Redis is advisable. 

    MongooseIM allows connecting different clusters as parts of larger systems. This feature is utilised in geo-localised services handling massive traffic from all-over the world.



    MongooseIM gathers over 40 different XMPP related metrics allowing close monitoring of what happens inside the nodes. To manage the users, rosters, messages and general settings, we provided a command-line tool mongooseimctl.
    General knowledge of Erlang and XMPP allows complete control over the system and its components.

2. Getting started:

    - installation 

    (sections for Mac, Linux, Windows, et cetera)

    - configuration


3. Security

4. Clustering

5. Debugging