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

### Getting started with MongooseIM on Mac OS X

This short guide will show you how to compile MongooseIM from source code on Mac OS X, and get users chatting right away.

#### Before you start

MongooseIM is supported on Mac OS X 10.6.8 and later. Before you can compile and run MongooseIM, you also need the following to be installed on your system: 

* Gnu Make and GCC (the GNU Compiler Collection). To ensure that these are installed, you can install the Command Line Tools for Xcode, available via Xcode or from the Apple Developer website.
* Git – `brew install git`
* Erlang /OTP R15B or higher – `brew install erlang`

An easy way to install some of the packages is by using a package manager, such as [Homebrew](http://brew.sh) – the Homebrew commands are provided here.

#### Installation

To build and install MongooseIM from source code, do the following:

1. Clone the Git repository:  `git clone https://github.com/esl/MongooseIM.git`
2. Go to your MongooseIM directory.
3. Run the following commands: `make` and then `make rel`.

#### Running MongooseIM

* From your MongooseIM directory, go to the release directory:  `cd rel/mongooseim`
* To start the MongooseIM server, run the following command:  `bin/mongooseim start`
* To verify that MongooseIM is running, enter the following:  `bin/mongooseim ping`<br \>If the response is `pong`, then MongooseIM is running.
* To connect to the MongooseIM console after starting the server:  `bin/mongooseim debug`
* Alternatively, you can also run the server in interactive mode:  `bin/mongooseim live`

#### Registering a user

The default XMPP domain served by MongooseIM right after installation is `localhost`. Users on a different computer can register using the server’s IP address.

##### Adium

1. Launch Adium. If the Adium Setup Assistant opens, close it.
2. In the **Adium** menu, select **Preferences**, and then select the **Accounts** tab.
3. Click the **+** button and select **XMPP (Jabber)**.
4. Enter a Jabber ID (for example, “user1@localhost”) and password, and then click **Register New Account**.
5. In the **Server** field, enter the following:
	* Users registering on the computer on which MongooseIM is running: `localhost`
	* Users registering from a different computer: the MongooseIM server’s IP address
6. Click **Request New Account**.

After registration, the user will connect automatically.

Registered users wishing to add an existing account to Adium should enter the MongooseIM server’s IP address in the **Connect Server** field on the **Options** tab.

##### Command line

You can register a user with the `mongooseimctl` utility:  
`mongooseimctl register user domain password`

For example:  
`mongooseimctl register user1 localhost GJ9TuHq8`

#### Domains

To use your system’s domain name instead of localhost, edit the following MongooseIM configuration file: `$REPO/rel/mongooseim/etc/ejabberd.cfg` (where `$REPO` is the repository root). Find the line that contains the following: `{hosts ["localhost"] }.` Replace localhost with your domain name, for example: `{hosts, ["example.org"] }.` Save the configuration file and restart the MongooseIM server. A user’s Jabber ID will then use the domain instead of localhost, for example: `user1@example.org`

You can also configure multiple domains for one server:  
`{hosts, ["example1.org", "example2.org"] }.`

#### Get chatting!

Users that are registered on your server can now add their accounts in a chat application like Adium (specifying either the server’s IP address or domain name), add each other as contacts, and start chatting.

## Configuration

## Security

## Clustering
====

Environment configuration
---

### File descriptors

To handle large traffic some of the system variables need to be tuned. Number one on that list is the maximum number of file descriptors which by default is set to 1024. Each MongooseIM connection consumes ~1 file descriptor, so the default value will not suffice for larger installations - when it is exceeded, emfile errors will appear in logs.

To check the current limit execute: `ulimit -n`.
To list all lmits execute `ulimit -a`.


In the example below we set limits for an ejabberd user. To increase the limit the following entries should be added in `/etc/security/limits.conf`:

> ejabberd   soft   nofile   1000000

> ejabberd   hard   nofile   1000000

If you are using **Ubuntu** all `/etc/pam.d/common-session*` files should include
`session required pam_limits.so`.


### vm.args and vars.config

Before making a release some values in `rel/files/vm.args' have to be changed. When using an SSL connection we advise to increase ERL_MAX_PORTS to 350000. This value
specifies how many ports (files, drivers, sockets etc) can be used by Erlang VM.
Be cautious - it preallocates some structures inside the VM and will have impact on memory usage. We suggest 350000 for 100K users when using an ssl connection or 250000 in other cases.

To check how memory consumption changes depending on ERL_MAX_PORTS use the following command:
`env ERL_MAX_PORTS=[given value] erl -noinput -eval 'io:format("~p~n",[erlang:memory(system)]).' -s erlang halt`

Another change you need to make when building a MongooseIM cluster is setting the -sname. To do it just set node_name in `rel/vars.config` with node's hostname, which **must** be resolvable on other nodes in the cluster.

### Port range

To connect to other nodes a freshly started node uses a port from the range `inet_dist_listen_min` to `inet_dist_listen_max`.
To enable this, add the following line to the `vm.args` file:

`-kernel inet_dist_listen_min 50000 inet_dist_listen_max 50010`
Make sure that the range you set provides enough ports for all the nodes in the cluster.

Remember to keep an epmd port open (port 4369) if any firewall restrictions are required.
Epmd keeps track of which erlang node is using which ports on the local machine.


Load Balancing
---

### Elastic Load balancer

We do not recommend using ELB. Many of our users reported it to prematurely drop connections, especially when using BOSH. All known AWS installations are using custom load balancing solutions for XMPP.

### DNS based load balancing

Load balancing can be performed on a DNS level. A DNS response can have a number of IP addresses that can be returned to the client side in a random order. 

On the AWS stack this type of balancing is provided by Route53. The description of their service can be found at:
http://docs.aws.amazon.com/Route53/latest/DeveloperGuide/WeightedResourceRecordSets.html

### Software load balancer

A good examples of load balancing on the application layer are HAProxy and Nginx. 

### Other
The approaches described above can be mixed - we can use DNS load balancing to pick a
software load balancer which will select one of the nodes.


Connecting nodes
---

Checklist:
- working directory `rel/mongooseim`
- the same cookie across all nodes (vm.args -setcookie parameter)
- each node should be able to ping other nodes using its sname
   (ex. `net_adm:ping(mongoose@localhost)`)
- no mnesia files - no `Mnesia.mongooseim@localhost` directory in cwd on new node's release

### Initial node

Start erlang shell  `-sname mongooseim@node1 -setcookie ejabberd`

     mnesia:start().
     mnesia:change_table_copy_type(schema, node(), disc_copies).
     [mnesia:change_table_copy_type(Tab, node(), ram_copies) ||
        Tab <- [acl,config,iq_response,local_config,node,route,s2s,
                      session,sm_session,sql_pool]].

Exit shell and start MongooseIM using `mongoosectl start/live`

### New  node

Start erlang shell  `-sname mongooseim@node2 -setcookie ejabberd`

    mnesia:start().
    OtherNode = 'mongooseim@node1'.
    {ok, [OtherNode]} = mnesia:change_config(extra_db_nodes, [OtherNode]),
    mnesia:change_table_copy_type(schema, node(), disc_copies).
    [mnesia:add_table_copy(Tab, node(), ram_copies) ||
        Tab <- [acl,config,iq_response,local_config,node,route,s2s,
                      session,sm_session,sql_pool]].

Exit shell and start MongooseIM using `mongoosectl start/live`

### Remove node

To remove a node, connect to a different one and use `mongoosectl debug`

    DeadNode = 'mongooseim@node2'.
    mnesia:del_table_copy(schema, DeadNode).


### Verification

`mongooseimctl mnesia info` should print

    running db nodes   = [mongooseim@node1, mongooseim@node2]

### Notes

Mnesia table list (passed to add_table_copy) depends on the configuration - especially on the modules used. 


Logs
---

It is a good idea to store logs in one centralized place when working in a clustered environment.
MongooseIM uses Lager - the logging framework. Its backend can be easy replaced.
Some of the recommended backends are:

- https://github.com/basho/lager_syslog to use syslog and 
- https://github.com/mhald/lager_logstash_backend for logstash (http://logstash.net/).

To change the backend you have to edit `rel/files/app.config`. Before that you need
to add the backend to deps in `rebar.config` file:

    {lager_syslog, ".*", {git, "git://github.com/basho/lager_syslog.git"}},

and execute:

    ./rebar get-deps

The following entry to rel/reltool.config has to be added

    {app, lager_syslog, [{incl_cond, include}]},


Monitoring
---

### graphite-collectd


To monitor MongooseIM during load testing we recommend the following open source applications:

- Graphite (http://graphite.wikidot.com/) is used for data presentation 
- collectd (http://collectd.org/) is a daemon running on monitored nodes capturing data related to CPU and Memory usage, IO etc. 

### mod_metrics

It provides REST interface for Mongoose's metrics, so it can be easily integrated
with other services.

You can read more about it here:

https://github.com/esl/MongooseIM/wiki/REST-interface-to-folsom-metrics

### Wombat OAM

WombatOAM is an operations and maintenance framework for Erlang based systems. Its Web Dashboard displays this data in an aggregated manner and provides interfaces to feed the data to other OAM tools such as Graphite, Nagios or Zabbix.
For more information see:
https://www.erlang-solutions.com/products/wombat

## Debugging