# Get to know MongooseIM

## Overview

MongooseIM (previously esl-ejabberd) is Erlang Solutions' robust and efficient XMPP server aimed at large installations. Specifically designed for enterprise purposes, it is fault-tolerant, can utilize resources of multiple clustered machines and easily scale in need of more capacity (by just adding a box/VM). It provides support for WebSockets and reimplemented BOSH.
## Architecture

MongooseIM brings configurability, scalability and fault-tolerance to the core XMPP feature - routing messages. 
Its architecture is based on a set of pluggable modules enabling different features including:

-   Websockets

-   BOSH

-   MUC (Multi-User chat)

-   Rosters

-   MAM (Message Archive Management)

-   Last activity

-   Metrics

-   Offline messages

-   Privacy settings

-   vCards

This modular architecture allows high cutomisability and easy access to the desired features.  


MongooseIM enables authenticating users using external or internal databases (Mnesia, SQL), LDAP or external scripts. It also allows connecting anonymous user, when required.


For storing persistent data MongooseIM uses Mnesia (distributed internal Erlang database) and also MySQL and Postgres (SQL databases). On demand, MongooseIM can be customised to work with a database chosen by the customer.

Basic MongooseIM session storage is handled in Mnesia but using Redis is also possible.

## Deployment and managing

MongooseIM can be deployed for a number of scenarios fitting customer needs. The default installation setup consists of a single MongooseIM node using Mnesia, so it does not require any additional services. This primary system is sufficient for fast deployment and connecting XMPP clients.

A more scalable solution would be deploying MongooseIM with an external database for persistent data. Such installation setup requires a cluster of MongooseIM nodes, an external database and a load balancer to manage the traffic from the client applications.
If deployed on a 16 GB RAM machine with at least 4 cores a single MongooseIM node can handle 200-300 K online users.
This setup is suitable for systems up to 10 nodes.

If the service requires a cluster of more than 10 nodes, we recommend using Redis instead of Mnesia for session storage. To avoid a single point of failure, setting up a master-slave Redis is advisable. 

MongooseIM allows connecting different clusters as parts of larger systems. This feature is utilised in geo-localised services handling massive traffic from all-over the world.

MongooseIM gathers over 40 different XMPP related metrics allowing close monitoring of what happens inside the nodes. To manage the users, rosters, messages and general settings, we provide a command-line tool mongooseimctl.
General knowledge of Erlang and XMPP allows complete control over the system and its components.

# Getting started

## Installation 

# Getting started with MongooseIM on Mac OS X

MongooseIM is a robust and efficient XMPP server aimed at large installations. Specifically designed for enterprise purposes, it is fault-tolerant, can utilise the resources of multiple clustered machines, and easily scale when more capacity is required (by simply adding a box or VM). It provides support for WebSockets and reimplemented BOSH.

This short guide will show you how to compile MongooseIM from source code on Mac OS X, and get users chatting right away.

## Before you start
MongooseIM is supported on Mac OS X 10.6.8 and later. Before you can compile and run MongooseIM, you also need the following to be installed on your system. An easy way to install some of the packages is by using a package manager, such as Homebrew (see [http://brew.sh]) – the Homebrew commands are provided here.

* Gnu Make and GCC (the GNU Compiler Collection). To ensure that these are installed, you can install the Command Line Tools for Xcode, available via Xcode or from the Apple Developer website.
* Git – `brew install git`
* Erlang /OTP R15B or higher – `brew install erlang`

## Installation
To build and install MongooseIM from source code, do the following:
1. Clone the Git repository: `git clone https://github.com/esl/MongooseIM.git`
2. Go to your MongooseIM directory.
3. Run the following commands: `make`, and then `make rel`

# Running MongooseIM
From your MongooseIM directory, go to the release directory: `cd rel/mongooseim`

To start the MongooseIM server, run the following command: `bin/mongooseim start`

To verify that MongooseIM is running, enter the following: `bin/mongooseim ping`

If the response is `pong`, then MongooseIM is running.

To connect to the MongooseIM console after starting the server: `bin/mongooseim debug`

Alternatively, you can also run the server in interactive mode: `bin/mongooseim live`

## Registering a user
The default XMPP domain served by MongooseIM right after installation is `localhost`. Users on a different computer can register using the server’s IP address.

### Adium
1. Launch Adium. If the Adium Setup Assistant opens, close it.
2. In the **Adium** menu, select **Preferences**, and then select the **Accounts** tab.
3. Click the **+** button and select **XMPP (Jabber)**.
4. Enter a Jabber ID (for example, “user1@localhost”) and password, and then click **Register New Account**.
5. In the **Server** field, enter `localhost`, or the MongooseIM server’s IP address (users registering from a different computer), and then click **Request New Account**.

After registration, the user will connect automatically.
Registered users adding an existing account to Adium should enter the MongooseIM server’s IP address in the **Connect Server** field on the **Options** tab.

### Command line
You can register a user with the `mongooseimctl` utility:
`mongooseimctl register `_user domain password_

For example:
`mongooseimctl register user1 localhost GJ9TuHq8`

## Domains
To use your system’s domain name instead of localhost, edit the MongooseIM configuration file named **ejabberd.cfg** and find the line that contains the following: `{hosts ["localhost"] }.` Replace localhost with your domain name, for example: `{hosts, ["example.org"] }.` Save the configuration file and restart the MongooseIM server. A user’s Jabber ID will then use the domain instead of localhost, for example: `user1@example.org`

You can also configure multiple domains for one server: `{hosts, ["example1.org", "example2.org"] }.`

## Get chatting!
Users that are registered on your server can now add their accounts in a chat application like Adium (specifying either the server’s IP address or domain name), add each other as contacts, and start chatting.

## Configuration

(things, things, things)

## Security

## Clustering

## Debugging