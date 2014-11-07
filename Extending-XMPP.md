## Aft Groupchat API

### 1. 获取自己的所有群组

- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groups"></query>
</iq>
```

- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_groups">
[{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost"},
{"groupid":"3","groupname":"FirstGroup","master":"13412345678@localhost"},
{"groupid":"4","groupname":"FirstGroup","master":"13412345678@localhost"}]
</query>
</iq>
```

### 2. 根据群组 GroupId 获取群组所有成员
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="get" id="aad5ba">
    <query xmlns="aft:groupchat" query_type="get_members" groupid="1"></query>
</iq>
```
- Response
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
<query xmlns="aft:groupchat" query_type="get_members" groupid="1">
[{"userjid":"13411111111@localhost","nickname":"default"}]</query>
</iq>
```

### 3. 创建一个群组
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
    <query xmlns="aft:groupchat" query_type="create_group" groupname="FirstGroup"></query>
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

### 4. 向群组中添加成员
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
<message from="aftgroup_1@localhost" type="chat" push="true" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="1" groupname="FirstGroup" master="13412345678@localhost" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"add"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"add"}]</push>
</message>
```

### 5. 创建群组同时添加成员
- Request
```xml
<iq from="13412345678@localhost/caoyue-PC" id="2115763" type="set">
   <query xmlns="aft:groupchat" query_type="group_member" groupname="FirstGroup">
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

- Push
```xml
<message from="aftgroup_33@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="33" groupname="FirstGroup" master="13412345678@localhost"  type="groupmember">
[{"userjid":"13412345678@localhost","nickname":"gnick1","action":"add"},
{"userjid":"13422222222@localhost","nickname":"gnick2","action":"add"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"add"}]</push>
</message>
```


### 6. 修改群组名称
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
<message from="aftgroup_1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" type="groupinfo">
[{"groupid":"1","groupname":"groupname2","action":"rename"}]</body>
</message>
```

### 7. 解散群（群主）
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
<message from="aftgroup_1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" type="groupinfo">
[{"groupid":"1","groupname":"groupname2","action":"dismiss"}]</push>
</message>
```

### 8. 删除成员（包括删除其他成员和自己退出群）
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
<message from="aftgroup_1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="1" groupname="FirstGroup" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"remove"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"remove"}]</push>
</message>
```

### 9. 群组成员修改群内昵称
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
<message from="aftgroup_1@localhost" type="chat" xml:lang="en" to="13412345678@localhost">
     <push xmlns="aft:groupchat" groupid="1" groupname="FirstGroup" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"rename"},
{"userjid":"13411111111@localhost","nickname":"gnick3","action":"rename"}]</push>
</message>
```


### 10. 发送群组消息
- Push
```xml
<message from="13412345678@localhost" type="chat" xml:lang="en" to="aftgroup_1@localhost">
     <body>hello!</body>
</message>
```

# Messages
```xml
<message type="chat" to="2675f682-760f-4150-a012-4a8ac4ba0dd2@54.255.140.120" from=“2675f682-760f-4150-a012-4a8ac4ba0dd2@54.255.140.120”>
 <body>
  <messageTime>世界标准UTC时间格式</messageTime>     <!—这个消息回复时有,发送没有—>
  <messageType>0~9这样的数字</messageType> 
  <messageID>字符串</messageID>
  <isPrivate>0/1</isPrivate>
  <isChatRoomMessage>0/1</isChatRoomMessage>
  <additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
   <messageText>文本消息内容</messageText>
   <filePath>文件下载路径</filePath>
   <fileName>文件名称</fileName>
   <fileData>文件内容的base66编码</fileData>
   <latitude>70.123456</latitude>
   <longitude>70.123456</longitude>
   <chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
   <timeLength>1.000000001</timeLength>
   <aspectRatio>4.76092</aspectRatio>
   <messageTag>1/0</messageTag>
  </addMessageInfo>
 </body>
</message>
```