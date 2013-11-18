## Introduction

Commit d1cb990882e5befa52ff571b67c01f4ab308b72d introduces system metrics management by boundary/folsom together with a small REST interface handled by extend/cowboy.

To enable this feature one must include ```{mod_metrics, [{port, PortNumber}]}``` in ejabberd.cfg to enable metrics management together with http listener at port ```PortNumber```.

Please note that ```{port, PortNumber}``` tuple is optional, however if omitted cowboy listener won't start at all.

## collectd integration
The interface is compatible with collectd curl_json plugin.
Data fetched by collectd may be later visualized by tools like Graphite.

An example collectd configuration entry may be as follows. It will fetch all available metrics for a given host.
```
LoadPlugin curl_json
...
<Plugin curl_json>
    <URL "http://<MONGOOSEIM HOST>:<MONGOOSEIM HTTP LISTENER PORT>/metrics/host/<XMPP HOST>">
        Instance "mongooseim"
        <Key "metrics/sessionCount">
            Type "absolute"
        </Key>
        <Key "metrics/*/count">
            Type "absolute"
        </Key>
        <Key "metrics/*/one">
            Type "absolute"
        </Key>
    </URL>
</Plugin>
```


## Response format

Currently web-services responses are composed in JSON format with root element containing one or more attributes as response elements.

Example response:

    {
        "hosts": [
            "localhost"
        ],
        "metrics": [
            "xmppErrorIq",
            "xmppPresenceReceived",
            "xmppMessageBounced",
            "xmppPresenceSent",
            "modRegisterCount",
            "xmppIqReceived",
            "modPrivacyStanzaBlocked",
            "modPrivacySetsDefault",
            "xmppStanzaCount",
            "xmppStanzaSent",
            "xmppStanzaDropped",
            "xmppStanzaReceived",
            "xmppMessageSent",
            "xmppIqSent",
            "xmppMessageReceived",
            "xmppErrorBadRequest",
            "sessionCount",
            "modUnregisterCount",
            "xmppIqTimeouts",
            "sessionAuthAnonymous",
            "modPresenceSubscriptions",
            "modRosterGets",
            "sessionSuccessfulLogins",
            "modPresenceUnsubscriptions",
            "sessionLogouts",
            "modPrivacyGets",
            "modRosterSets",
            "modPrivacySets",
            "sessionAuthFails",
            "modPrivacyStanzaAll",
            "xmppErrorTotal",
            "xmppErrorMessage",
            "xmppErrorPresence",
            "modPrivacySetsActive",
            "modPrivacyPush",
            "modRosterPush"
        ]
    }

## Services

### GET /metrics

Returns ```200 OK`` and two elements:

* "hosts" containing list of XMPP available on the server
* "metrics" containing list of metrics available on the server.

### GET /metrics/m

Returns ```200 OK``` and an element:

* "metrics" containing list of metrics where values are summed for all server hosts

### GET /metrics/m/:metric

Returns ```200 OK``` and an element on success:

* "metric" containing metric :metric value that is summed for all server hosts.

Returns ```404 Not Found``` when metric :metric couldn't been found.

### GET /metrics/host/:host

Returns ```200 OK``` and an element on success:

* "metrics" containing list of metrics values for host :host.

Returns ```404 Not Found``` when host :host couldn't been found.

### GET /metrics/host/:host/:metric

Returns ```200 OK``` and an element on success:

* "metric" containing metric :metric value for host :host.

Returns ```404 Not Found``` when pair (host :host, metric :metric) couldn't been found.