# Aft Groupchat

## 获取自己的所有群组
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5ba">
	<query xmlns="aft:iq:groupchat" query_type="aft_get_groups"></query>
 </iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
<query xmlns="aft:iq:groupchat" query_type="aft_get_groups">
[{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost"},{"groupid":"3","groupname":"FirstGroup","master":"13412345678@localhost"},{"groupid":"4","groupname":"FirstGroup","master":"13412345678@localhost"}]
</query>
</iq>
```
## 根据群组 GroupId 获取群组所有成员
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5ba">
	<query xmlns="aft:iq:groupchat" query_type="aft_get_members" groupid="1"></query>
 </iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5ba">
<query xmlns="aft:iq:groupchat" query_type="aft_get_members" groupid="1">[{"userjid":"13411111111@localhost","nickname":"default"}]</query>
</iq>
```
## 创建一个群组
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
	<query xmlns="aft:iq:groupchat" query_type="aft_create_group" groupname="FirstGroup"></query>
 </iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:iq:groupchat">
{"groupid":"2","groupname":"FirstGroup","master":"13412345678@localhost"}
</query>
</iq>
```
## 向群组中添加成员
```xml
<iq from="13412345678@localhost/caoyue-PC" id="aad5a" type="set">
   <query xmlns="aft:iq:groupchat" groupid="3" query_type="aft_add_member">["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:iq:groupchat" query_type="aft_add_member" groupid="1">[{"userjid":"13411111111@localhost","nickname":"张三"},{"userjid":"13422222222@localhost","nickname":"李四"}]
</query>
</iq>
```
### 推送消息
```xml
<message from="aftgroup_1@localhost" type="aft_groupchat" push="true" xml:lang="en" to="13412345678@localhost">
 	<body groupid="1" groupname="FirstGroup" master="13412345678@localhost" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"add"},{"userjid":"13411111111@localhost","nickname":"gnick3","action":"add"}]</body>
</message>
```
## 创建群组同时添加成员
```xml
<iq from="13412345678@localhost/caoyue-PC" id="2115763" type="set">
   <query xmlns="aft:iq:groupchat" query_type="aft_group_member" groupname="FirstGroup">["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="2115763">
<query xmlns="aft:iq:groupchat" master="13412345678@localhost" query_type="aft_group_member" groupid="33" groupname="FirstGroup">
[{"userjid":"13422222222@localhost","nickname":"n2"},{"userjid":"13411111111@localhost","nickname":"n1"}]</query>
</iq>
```

### 推送消息:
```xml
<message from="aftgroup_33@localhost" type="aft_groupchat" push="true" xml:lang="en" to="13412345678@localhost">
 	<body groupid="33" groupname="FirstGroup" master="13412345678@localhost"  type="groupmember">
[{"userjid":"13412345678@localhost","nickname":"gnick1","action":"add"},{"userjid":"13422222222@localhost","nickname":"gnick2","action":"add"},{"userjid":"13411111111@localhost","nickname":"gnick3","action":"add"}]</body>
</message>
```
## 发送群组消息
```xml
<message from="13412345678@localhost" xml:lang="en" to="aftgroup_1@localhost">
 	<body>adfadfadf</body>
</message>
```
## 修改群组名称
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
	<query xmlns="aft:iq:groupchat" query_type="aft_set_groupname" groupid="3" groupname="group3"></query>
 </iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:iq:groupchat" groupid="3" groupname="group3"/>
</iq>
```

### 推送消息
```xml
<message from="aftgroup_1@localhost" type="aft_groupchat" push="true" xml:lang="en" to="13412345678@localhost">
 	<body type="groupinfo">
[{"groupid":"1","groupname":"groupname2","action":"rename"}]</body>
</message>
```
## 解散群（群主）
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
	<query xmlns="aft:iq:groupchat" query_type="aft_dismiss_group" groupid="1"></query>
 </iq>
```
```xml
<iq from="1341234578@localhost" type="result" to="1341234578@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:iq:groupchat" query_type="aft_dismiss_group" groupid="1"></query>
</iq>
```
### 推送消息
```xml
<message from="aftgroup_1@localhost" type="aft_groupchat" push="true" xml:lang="en" to="13412345678@localhost">
 	<body type="groupinfo">
[{"groupid":"1","groupname":"groupname2","action":"dismiss"}]</body>
</message>
```

## 删除成员（包括删除其他成员和自己退出群）
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
	<query xmlns="aft:iq:groupchat" query_type="aft_remove_members" groupid="1">["13411111111@localhost","13422222222@localhost"]</query>
 </iq>
```
```xml
<iq from="1341234578@localhost" type="result" to="1341234578@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:iq:groupchat" query_type="aft_remove_members" groupid="1">
["13411111111@localhost","13422222222@localhost"]</query>
</iq>
```
### 推送消息
```xml
<message from="aftgroup_1@localhost" type="aft_groupchat" push="true" xml:lang="en" to="13412345678@localhost">
 	<body groupid="1" groupname="FirstGroup" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"remove"},{"userjid":"13411111111@localhost","nickname":"gnick3","action":"remove"}]</body>
</message>
```
## 群组成员修改群内昵称
```xml
<iq from="13412345678@localhost/caoyue-PC" type="set" id="aad5a">
	<query xmlns="aft:iq:groupchat" query_type="aft_set_nickname" groupid="3" nickname="testnick" userjid="13412345678@localhost"></query>
 </iq>
```
```xml
<iq from="13412345678@localhost" type="result" to="13412345678@localhost/caoyue-PC" id="aad5a">
<query xmlns="aft:iq:groupchat" query_type="aft_set_nickname" groupid="3" nickname="testnick" userjid="13412345678@localhost"/>
</iq>
```
### 推送消息
```xml
<message from="aftgroup_1@localhost" type="aft_groupchat" push="true" xml:lang="en" to="13412345678@localhost">
 	<body groupid="1" groupname="FirstGroup" type="groupmember">
[{"userjid":"13422222222@localhost","nickname":"gnick2","action":"rename"},{"userjid":"13411111111@localhost","nickname":"gnick3","action":"rename"}]</body>
</message>
```