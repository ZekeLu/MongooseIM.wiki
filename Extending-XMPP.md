Index
-------------------
1. [Groupchat](#groupchat)

2. [Registration](#registration)

3. [Push Service](#push-token)

4. [File Library](#file-library)

5. [MMS](#mms)

6. [Project](#project)

7. [Camera](#camera)

8. [Bo Authorize](#bo-authorize)

----------------------------------


## Groupchat

### 1. Get all groups
status:
1. default
2. completed  

  leave `sinceid` blank to get the 1st page
- Request
```xml
<iq type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groups" sinceid="1" count="50"></query>
</iq>
```

- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groups" sinceid="1" count="50">
[{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost","avatar":"adfadfadf","project":"1","type":"1","status":"1"},
{"groupid":"3","groupname":"FirstGroup","master":"13412345678@localhost","avatar":"adfadfadf","project":"1","type":"1","status":"1"},
{"groupid":"4","groupname":"FirstGroup","master":"13412345678@localhost","avatar":"adfadfadf","project":"1","type":"1","status":"1"}]
</query>
</iq>
```

### 2. Get members of a group by groupdId
- Request  

  leave `sinceid` blank to get the 1st page
```xml
<iq type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_members" groupid="1" sinceid="1" count="50"></query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
<query xmlns="aft:groupchat" query_type="get_members" groupid="1" sinceid="1" count="50">
[{id:"1","userjid":"13411111111@localhost","nickname":"default"}]</query>
</iq>
```

### 3. Create a group
grouptype:  
1. normal  
2. task  
3. event  

- Request
```xml
<iq type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="create_group" groupname="FirstGroup" grouptype="1" project="1"></query>
</iq>
```
for project helper:
```xml
<iq type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="create_group" groupname="FirstGroup" grouptype="1" project="1" ></query>
</iq>
```

- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="create_group">
{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost"}
</query>
</iq>
```
for project helper:
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="create_group">
{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost","type":"1",project:"1","status":"1"}
</query>
</iq>
```
### 4. Add memebers to a group
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" id="aad5a" type="set">
   <query xmlns="aft:groupchat" groupid="3" query_type="add_member">
   ["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="add_member" groupid="1">
[{"userjid":"13411111111@localhost","nickname":"张三"},{"userjid":"13422222222@localhost","nickname":"李四"}]
</query>
</iq>
```
- Push
```xml
<message from="1@localhost" type="chat" push="true" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="1" groupname="FirstGroup" master="13412345678@localhost" type="groupmember" operator="adfadfadfadf@localhost">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"add"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"add"}]</push>
</message>
```

### 5. Create a group and add memebers to it
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" id="2115763" type="set">
   <query xmlns="aft:groupchat" query_type="group_member" groupname="FirstGroup" grouptype="1" project="1">
   ["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```

for project helper:
```xml
<iq from="13412345678@localhost/caoyue-PC" id="2115763" type="set">
   <query xmlns="aft:groupchat" query_type="group_member" groupname="FirstGroup" grouptype="1" project="1">
   ["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="2115763">
<query xmlns="aft:groupchat" master="13412345678@localhost" query_type="group_member" groupid="33" groupname="FirstGroup">
[{"userjid":"13422222222@localhost","nickname":"n2"},{"userjid":"13411111111@localhost","nickname":"n1"}]</query>
</iq>
```

for project helper:
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="2115763">
<query xmlns="aft:groupchat" master="13412345678@localhost" query_type="group_member" groupid="33" groupname="FirstGroup" grouptype="1" project="1">
[{"userjid":"13422222222@localhost","nickname":"n2"},{"userjid":"13411111111@localhost","nickname":"n1"}]</query>
</iq>
```

- Push
```xml
<message from="33@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="33" groupname="FirstGroup" master="13412345678@localhost"  type="groupmember" operator="adfadfadfadf@localhost">
[{"userjid":"13412345678@localhost","nickname":"gnick1","action":"add"},
{"userjid":"13422222222@localhost","nickname":"gnick2","action":"add"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"add"}]</push>
</message>
```


### 6. Modify group name
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="set_groupname" groupid="3" groupname="group3"></query>
 </iq>
```

- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="set_groupname" groupid="3" groupname="group3"/>
</iq>
```

- Push
```xml
<message from="1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" type="groupinfo">
[{"groupid":"1","groupname":"groupname2","action":"rename"}]</body>
</message>
```

### 7. Dismiss a group (by its owner)
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="dismiss_group" groupid="1"></query>
 </iq>
```
- Response
```xml
<iq from="1341234578@localhost" type="result" to="1341234578@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="dismiss_group" groupid="1"></query>
</iq>
```
- Push
```xml
<message from="1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" type="groupinfo">
[{"groupid":"1","groupname":"groupname2","action":"dismiss"}]</push>
</message>
```

### 8. Remove members from a group

It happens when a user quit a group or an owner remove members.

- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="remove_members" groupid="1">
    ["13411111111@localhost","13422222222@localhost"]</query>
 </iq>
```

- Response
```xml
<iq from="1341234578@localhost" type="result" to="1341234578@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="remove_members" groupid="1">
["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```

- Push
```xml
<message from="1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="1" groupname="FirstGroup" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"remove"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"remove"}]</push>
</message>
```

### 9. A memeber modify his group nickname
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="set_nickname" groupid="3" nickname="testnick"></query>
 </iq>
```

- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:groupchat" query_type="set_nickname" groupid="3" nickname="testnick"/>
</iq>
```

- Push
```xml
<message from="1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="1" groupname="FirstGroup" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"rename"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"rename"}]</push>
</message>
```

### 10. Get group info by groupid
- Request
```xml
<iq type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groupinfo" groupid="1"></query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groupinfo" groupid="1">
{"groupid":"1","groupname":"FirstGroup","master":"13412345678@localhost"}</query>
</iq>
```

for project helper:
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groupinfo" groupid="1">
{"groupid":"1","groupname":"FirstGroup","master":"13412345678@localhost","project":"1","grouptype":"1","status":"1"}</query>
</iq>
```

### project helper
#### set avatar for group
- Request
```xml
<iq type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="set_avatar" groupid="1" avatar="abasdna123b1b123b112b3"></query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="set_avatar" groupid="1" avatar="abasdna123b1b123b112b3"></query>
</iq>
```

#### complete task
- Request
```xml
<iq type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="complete_task" groupid="1"></query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost" id="aad5ba">
     <query xmlns="aft:groupchat" query_type="complete_task" groupid="1"></query>
</iq>
```

### 11. Send message to a group

Refer to [the **Messages** section](#messages)

## Messages

- Send
```xml
<message type="chat" to="receive-jid@server">
    <info xmlns="aft:message" type="0" id="message-id" groupChat="1">
        <text></text>
        <audio></audio>
        <video></video>
        <location></location>
        <picture></picture>
    </info>
</message>
```

- Receive
```xml
<message type="chat" from="sender-jid@server" to="receiver-jid@server">
    <info xmlns="aft:message" type="0" id="message-id" groupChat="1" timestamp="utc">
        <text></text>
        <audio></audio>
        <video></video>
        <location></location>
        <picture></picture>
        <sender></sender>
    </info>
</message>
```

### Notes

#### type

Specify the message type. The `<info/>` tag will contains only one coresponding element of that type.

 * 0: text message (default)
 * 1: audio message
 * 2: video message
 * 3: picture
 * 4: location

**Note:** extend subelements by attributes if possible to reduce the payload.

#### groupChat

 * 0: it's not a group chat message (default)
 * 1: it's a group chat message

When it's a group chat message, the `to` attribute of the sent out message is the group jid. The server MUST add a `<sender/>` element to the `<info/>` element. The client should not provide the `<sender/>` element; if it does, the server should overwrite this element.

#### timestamp

The time when the server receives this message. It MUST be expressed in UTC. The timestamp is added on the server and the client should not provide it.


## Get JID by phone.
* Request:
```xml
<iq from="base@54.255.140.120/res" id="5244001" type="get">
    <search xmlns="aft:search-phone" search_type="contact_phone_list">
        +8613837125213,+8613598032758,+8615041129527,...
    </search>
</iq>
```

* Response( if result is empty, json is {"people":[]} )
```xml
<iq xmlns="jabber:client" from="baseJID@54.255.140.120" to="baseJID@54.255.140.120/Res" type="result" id="5244001">
    <search xmlns="aft:search-phone" search_type="contact_phone_list">
        {"people":[{"+8613837125213":"uuid@54.255.140.120"},{"+8615041129527":"uuid@54.255.140.120"}]}
    </search>
</iq>
```


## Get jid, nickname, photo, phone by phone, nickname 
* Request( XEP-0055 )
```xml
<iq to="vjud.54.255.140.120" id="2224356" type="set">
    <query xmlns="jabber:iq:search">
        <x xmlns="jabber:x:data" search_ID_type="nick"/"phone" type="aft_submit">
           {"key":"xxx"}
        </x>
    </query>
</iq>
```

* Response
```xml
<iq to="vjud.54.255.140.120" id="2224356" type="result">
    <query xmlns="jabber:iq:search">
        <x xmlns="jabber:x:data" search_ID_type="nick"/"phone_2" type="aft_submit">
    [{"jid":"xxx", "nickname":"xxx", "photo":"xxx", "phone":"xxx"},
         {"jid":"xxx", "nickname":"xxx", "photo":"xxx", "phone":"xxx"}, ...]
        </x>
    </query>
</iq>
```

## Private Mode
- get private mode status
    + get user roster

        ```xml
        <iq from="9fc8be5b5da6405c95207c781fe82e8c@localhost" type="result" to="9fc8be5b5da6405c95207c781fe82e8c@localhost/caoyue-PC" id="aafca">
        <query xmlns="jabber:iq:roster">
        <item subscription="both" name="13412345678" jid="120118c38f7049f9a47b823c8a8521b8@localhost" private="1" />
        </query>
        </iq>
        ```
    + get_groups

        ```xml
        <iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
            <query xmlns="aft:groupchat" query_type="get_groups">
        [{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost","private","0"},
        {"groupid":"3","groupname":"FirstGroup","master":"13412345678@localhost","private","1"},
        {"groupid":"4","groupname":"FirstGroup","master":"13412345678@localhost","private","0"}]
        </query>
        </iq>
        ```
- set private mode status
    + set contact in roster

        - Request
            ```xml
            <iq type="set" id="aad5ba">
                <query xmlns="aft:privatemode" query_type="contact" subject="user@server" private="0"></query>
            </iq>
            ```

        - Response
            ```xml
            <iq type="result" id="aad5ba">
                <query xmlns="aft:privatemode" query_type="contact" subject="user@server" private="0"></query>
            </iq>
            ```
        - Push

           ```xml
            <message type="chat" xml:lang="en" to="9fc8be5b5da6405c95207c781fe82e8c@localhost">
                <push xmlns="aft:privatemode" type="privatemode" mode="contact" subject="120118c38f7049f9a47b823c8a8521b8@localhost" private="1"/>
            </message>
           ```

    + set group private

        - Request
        
            ```xml
            <iq type="set" id="aad5ba">
                <query xmlns="aft:privatemode" query_type="group" subject="1" private="0"></query>
            </iq>
            ```
        - Response

            ```xml
            <iq type="result" id="aad5ba">
                <query xmlns="aft:privatemode" query_type="group" subject="1" private="0"></query>
            </iq>
            ```
        - Push

           ```xml
            <message type="chat" xml:lang="en" to="9fc8be5b5da6405c95207c781fe82e8c@localhost">
                <push xmlns="aft:privatemode" type="privatemode" mode="group" subject="1" private="1"/>
            </message>
            ```

- set privatemode password
    * Request

        ```xml
        <iq type="set" id="asdf">
          <query xmlns="aft:privatemode" query_type="set_password">
            <oldpassword>old</oldpassword>
            <password>new</password>
          </query>
        </iq>
        ```

    * Response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/XXX' id='asdf' type='result'>
            <query xmlns='aft:privatemode' query_type='set_password'>
                <oldpassword>old</oldpassword>
                <password>new</password>
            </query>
        </iq>

        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'   to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/Gajim' id='asdf' type='error'>
        <query xmlns='aft:privatemode' query_type='set_password'>
            <oldpassword>old</oldpassword>
            <password>new</password>
          </query>
        <error>password incorrect</error>
        </iq>
        ```
- privatemode login
    * Request

        ```xml
        <iq type="get" id="asdfasdasd">
          <query xmlns="aft:privatemode" query_type="login">
            <password>password</password>
          </query>
        </iq>
        ```
    * Response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/XXX' id='asdfasdasd' type='result'>
        <query xmlns='aft:privatemode' query_type='login'>
            <password>password</password>
          </query>
        </iq>

        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/Gajim' id='asdfasdasd' type='error'>
        <query xmlns='aft:privatemode' query_type='login'>
            <password>password</password>
          </query>
        <error>password incorrect</error>
        </iq>
        ```

## Registration

It gets most of its ideas from [XEP-0077: In-Band Registration](http://xmpp.org/extensions/xep-0077.html#usecases-cancel).

### Register

* Request

```xml
<iq type='set' id='reg1'>
  <query xmlns='aft:register'>
    <phone>13456789</phone>
    <email>alice@wonderland.com</email>
    <password>R0m30</password>
    <nick>Alice</nick>
  </query>
</iq>
```

**Note**: At least one of the `phone` and `email` field is required.

* Response

```xml
<iq type='result' id='reg1'/>
```

### Unregister

* Request

```xml
<iq id='59bc3e2485f8151a795e87d377aee080' type='set'>
    <query xmlns='aft:register'><remove/></query>
</iq>
```

**Note**: The user is inferred from the session

* Response

```xml
<iq from='2e715a09100e46139ccc0100000379d6@localhost/escalus-default-resource' to='2e715a09100e46139ccc0100000379d6@localhost/escalus-default-resource' id='59bc3e2485f8151a795e87d377aee080' type='result'>
    <query xmlns='aft:register'><remove/></query>
</iq>
```

### Change password

* Request

```xml
<iq type='set' id='change1'>
  <query xmlns='aft:register'>
    <old_password>R0m30</old_password>
    <password>R0m30</password>
  </query>
</iq>
```

**Note**: The user is inferred from the session

* Response

```xml
<iq type='result' id='change1'/>
```

### Push Token
- add push token
    + Request

        ```xml
        <iq type="set" id="asdfasdasd">
          <query xmlns="aft:push_service" query_type="add">
            <token type="1">a48ad8f8asd8a8df</token>
          </query>
        </iq>
        ```

    + Response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/XXX' id='asdfasdasd' type='result'>
          <query xmlns="aft:push_service" query_type="add">
            <token type="1">a48ad8f8asd8a8df</token>
          </query>
        </iq>
        ```

- remove push token
    + Request

        ```xml
        <iq type="set" id="asdfasdasd">
          <query xmlns="aft:push_service" query_type="remove">
            <token type="1">a48ad8f8asd8a8df</token>
          </query>
        </iq>
        ```

    + Response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/XXX' id='asdfasdasd' type='result'>
          <query xmlns="aft:push_service" query_type="remove">
            <token type="1">a48ad8f8asd8a8df</token>
          </query>
        </iq>
        ```
        
### MMS
Move to [https://github.com/caoyue/mmserl/wiki/mmserl](https://github.com/caoyue/mmserl/wiki/mmserl)



## Project

### get template.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="get">
    <project xmlns="aft:project" type="list_template">
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.156/Gajim" id="5244001" type="result">
    <project xmlns="aft:project" type="list_template">
        {"template": [{"id":"xx", "name":"xxx"}, {"id":"xx", "name":"xxx"}]}
    </project>
```


### get structure.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="get">
    <project xmlns="aft:project" type="get_structure">
        {"template":"40"}
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.156/Gajim" id="5244001" type="result">
    <project xmlns="aft:project" type="get_structure">
        [{"id":"1", "name":"项目经理", "left":"1", "right":"20", "part":"领导班子"}, ... ,]
    </project>
```

**Note**: id '1' is job id.


### create project.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="set">
    <project xmlns="aft:project"  type="create">
      {"name": "星河丹堤", "template":"1", "job":"1"}
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft:project"  type="create">
      {"id":"project_id","name": "星河丹堤", "job":"1", "part":"领导班子"}
    </project>
</iq>
```

**Note**:project_id is generate by server.


### get project.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="get">
    <project xmlns="aft:project" type="list_project">
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.156/Gajim" id="5244001" type="result">
    <project xmlns="aft:project" type="list_project">
        [{"id":"xxx", "name":"xxx"}, {"id":"xxx", "name":"xxx"}]
    </project>
</iq>
```


### finish project.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="set">
    <project xmlns="aft:project"  type="finish">
      {"project": "40"}
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft:project"  type="finish">
       {"project": "40"}
    </project>
</iq>
```

### get job that can add by self.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="get">
    <project xmlns="aft:project"  type="list_children_jobs">
      {"project":"40"}
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft:project"  type="list_children_jobs">
      {"40":[{"job_id":"123", "job_name":"xxx"}, {"job_id":"356", "job_name":"xxx"} ]}
    </project>
</iq>
```

**Note**:"40" in response is project id.


### add custom job.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="set">
    <project xmlns="aft:project"  type="add_job">
       {"project":"40", "parent_job_id":"277", "job_name":"安装主任", "part":"领导班子"} 
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft:project"  type="add_job">
      {"project":"40", "parent_job_id":"277", "job_name":"安装主任", "part":"领导班子"}
    </project>
</iq>
```

* Push:(client should get new structure after receiving this message)
```xml
<message from="40@192.168.1.164" type="chat" xml:lang="en" to="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim">
     <sys xmlns="aft:project" projectid="40" type="add_job">
     </sys>
</message>
```

### add member.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="set">
    <project xmlns="aft:project"  type="add_member">
      {"40": [{"job_id":"123", "job_name":"生产经理", "jid":"xxx", "part":"领导班子"}, ... ] } 
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft:project"  type="add_member">
      {"40": [{"job_id":"123", "job_name":"生产经理", "jid":"xxx", "part":"领导班子"}, ... ] }
    </project>
</iq>
```

* Push:
```xml
<message from="40@192.168.1.164" type="chat" xml:lang="en" to="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim">
     <sys xmlns="aft:project" projectid="40" type="add_job">
         [{"job_id":"123", "job_name":"生产经理", "jid":"xxx", "part":"领导班子"}, ... ]
     </sys>
</message>
```

**Note**:"40" in request and response is project id.


### delete member.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="set">
    <project xmlns="aft:project"  type="delete_member">
      {"project":"40", "jid":"xxx"}
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft:project"  type="delete_member">
      {"project":"40", "jid":"xxx"}
    </project>
</iq>
```

* Push:
```xml
<message from="40@192.168.1.164" type="chat" xml:lang="en" to="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim">
     <sys xmlns="aft:project" projectid="40" type="delete_member">
    {"jid":"xxx", "jid":"xxx", ...}
     </sys>
</message>
```

**Note**:delete now only support one by one.


### get member.
* Request:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="get">
    <project xmlns="aft.project"  type="list_member">
      {"project":"40"}
    </project>
</iq>
```

* Response:
```xml
<iq from="2eef0b948af444ffb50223c485cae10b@192.168.1.162/Gajim" id="5244001" type="result">
    <project xmlns="aft.project"  type="get_member">
       {"40":[{"jid":"xxx", "job_id":"xxx", "job_name":"xxx", "part":"领导班子"}]}
    </project>
</iq>
```

**Note**:"40" in response is projec id.

### File Library
1. add folder
    - request

        ```xml
        <iq type="set" id="aad5ba">
            <query xmlns="aft:library" query_type="add_folder">
                <folder parent="1" name="test_name" description="test desc"></folder>
            </query>
        </iq>
        ```
    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/42898906971432804539156986' id='aad5ba' type='result'>
            <folder id='14' parent='1' name='test_name' description='test desc' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'/>
        </iq>
        ```

2. add root folder
    - request

        ```xml
        <iq type="set" id="aad5ba">
            <query xmlns="aft:library" query_type="add_root_folder">
                <folder project="1" name="test_name" description="test desc"></folder>
            </query>
        </iq>
        ```
    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/26117222891432807565688500' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='add_root_folder'>
                <folder id='16' project='1' name='test_nam1e' description='test desc' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'/>
            </query>
        </iq>
        ```
3. list folder (view)
    - request

        ```xml
        <iq type="get" id="aad5ba">
            <query xmlns="aft:library" query_type="list_folders_view">
                <folder project="1"></folder>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/10734687461432809428258229' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='list_folders_view'>
                <folder id='1' name='test1' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' created_at='1432664050'/>
                <folder id='2' name='test2' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' created_at='1432664540'/>
                <folder id='3' name='test3' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' created_at='1432664598'/>
            </query>
        </iq>
        ```

4. list folder (add)
    - request

        ```xml
        <iq type="get" id="aad5ba">
            <query xmlns="aft:library" query_type="list_folders_add">
                <folder project="1"></folder>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/10734687461432809428258229' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='list_folders_add'>
                <folder id='1' name='test1' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' created_at='1432664050'/>
                <folder id='2' name='test2' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' created_at='1432664540'/>
                <folder id='3' name='test3' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' created_at='1432664598'/>
            </query>
        </iq>
        ```

5. list files
    - request

        ```xml
        <iq type="get" id="aad5ba">
            <query xmlns="aft:library" query_type="list_files">
                <file folder="1"></file>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/5346767771432810259603853' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='list_files'>
                <file id='1' uid='adfadfadfa' name='test_file' version='1' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' uploaded_at='1432810387'/>
                <file id='2' uid='adfadfadfa' name='test_file2' version='1' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' uploaded_at='1432810409'/>
            </query>
        </iq>
        ```

6. add file
    - request

        ```xml
        <iq type="set" id="aad5ba">
            <query xmlns="aft:library" query_type="add_file">
                <file folder="1" uid="adfadfadf" name="test_file"></file>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/5488869681432883382786921' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='add_file'>
                <file id='5' uid='adfadfadf' folder='1' name='test_file' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'/>
            </query>
        </iq>
        ```
7. add file version
    - request

        ```xml
        <iq type="set" id="aad5ba">
            <query xmlns="aft:library" query_type="add_file_version">
                <file id="1" uid="adfadfadf" name="test_file"></file>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/5488869681432883382786921' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='add_file'>
                <file id='5' uid='adfadfadf' folder='1' name='test_file' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'/>
            </query>
        </iq>
        ```
8. list file version
    - request

        ```xml
        <iq type="get" id="aad5ba">
            <query xmlns="aft:library" query_type="list_file_version">
                <file id="1"></file>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/41493863881432887473210541' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='list_file_version'>
                <file id='1' uid='adfadfadfa' folder='1' name='test_file' version='1' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' uploaded_at='1432810409'/>
                <file id='1' uid='adfadfadf' folder='1' name='test_file' version='2' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' uploaded_at='1432810409'/>
                <file id='1' uid='adfadfadf' folder='1' name='test_file' version='3' uploaded_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' uploaded_at='1432810409'/>
            </query>
        </iq>
        ```
9. add permission
    - request

        ```xml
        <iq type="set" id="aad5ba">
            <query xmlns="aft:library" query_type="add_permission">
                <permission organization="5" folder="1"></permission>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/36834011491432890114298510' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='add_permission'>
                <permission id='1' folder='1' organization='5' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'/>
            </query>
        </iq>        
        ```
10. remove permission
    - request

        ```xml
        <iq type="set" id="aad5ba">
            <query xmlns="aft:library" query_type="remove_permission">
                <permission id="1"></permission>
            </query>
        </iq> 
        ```

    - response

        ```xml
        <iq from='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost' to='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost/36834011491432890114298510' id='aad5ba' type='result'>
            <query xmlns='aft:library' query_type='add_permission'>
                <permission id='1' folder='1' organization='5' created_by='4d3b9a253dfb4bf4ac316e08f76b08ff@localhost'/>
            </query>
        </iq>        
        ```

# Camera
- get camera list
    
    + request

        ```xml
        <iq type="get" id="aad5ba">
            <query xmlns="aft:camera" query_type="list" project="1">
            </query>
        </iq>
        ```

    + response

        ```xml
        <iq id='aad5ba' type='result'>
            <query xmlns='aft:camera' query_type='list' project='1'>
            [{
                "id": "1",
                "project_id": "1",
                "ip": "123.111.111.111",
                "port": "1234",
                "username": "abcde",
                "password": "abcdf",
                "description": ""
            }, {
                "id": "2",
                "project_id": "1",
                "ip": "124.111.111.111",
                "port": "1234",
                "username": "abcde",
                "password": "abcdf",
                "description": ""
            }]</query>
        </iq>
        ```

# Bo Authorize
+ get token
    - request

        ```xml
        <iq type="get" id="aad5ba">
            <query xmlns="aft:bo_authorize" query_type="get"></query>
        </iq>
        ```

    - response

        ```xml
        <iq id='aad5ba' type='result'>
            <query xmlns='aft:bo_authorize' query_type='get'>
                {
                    "token":"e2e6f5285adfc8d6e1c7cdeea55366",
                    "expired":"1461751932"
                }
            </query>
        </iq>
        ```