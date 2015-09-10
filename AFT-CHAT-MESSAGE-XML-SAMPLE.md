##1.文字消息：
####1.1用户发送普通文字消息：
```xml
<message type="chat" to="对方jid">
   <info xmlns="aft:message" id="3B74B811-C64A-495E-BD04-9EF94E5AD47F" type="0" groupChat="0">
      <text>文本内容</text>
   </info>
</message>
```
####1.2用户接收普通文字消息：
```xml

<message xmlns="jabber:client" from="发送方jid" to="接收方jid" lang="" type="chat">
   <info xmlns="aft:message" timestamp="2015-09-10T09:22:26Z(世界标准UTC时间格式)" id="98336B80-BE0A-4CBA-B9F6-94DB644F37F2" type="0" groupChat="0">
      <text>文本内容</text>
   </info>
</message>
```
####1.3用户发送群组聊天文字消息：
```xml
<message type="chat" to="群组id@host">
   <info xmlns="aft:message" id="A77F93E8-3578-4A88-8A1B-CD8CADDF1314" type="0" groupChat="1">
      <text>文本内容</text>
   </info>
</message>
```
####1.4用户接收群组文字消息：
```xml
<message xmlns="jabber:client" from="群组id@host" to="接收者jid" lang="" type="chat">
   <info xmlns="aft:message" timestamp="2015-09-10T09:27:36Z(世界标准UTC时间格式)" id="04D582AF-6F49-456A-97B2-9BE282ED81E1" type="0" groupChat="1">
      <text>文本内容</text>
      <sender>群组中发送这条消息的用户的jid</sender>
   </info>
</message>
```
##2.语音消息：
####2.1用户发送普通语音消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		< additionMessage xmls=“aft:message”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
		</additionMessage >
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
####2.2用户接收普通语音消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
####2.4用户发送群组语音消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
####2.4用户接收群组语音消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120"  to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
##3.视频消息：
####3.1用户发送普通的视频文件消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
		</additionMessage>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
####3.2用户接收普通的视频文件消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
####3.3用户发送群组视频文件信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage >
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
####3.4用户接收群组视频文件信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120"  to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
##4.图片消息：
####4.1用户发送普通图片信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
		</additionMessage>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
####4.2用户接收普通图片信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
####4.3用户发送群组图片信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
####4.4用户接收群组图片信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120"  to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
##5.位置消息：
####5.1用户发送普通的地理位置信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
		</additionMessage>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>4</messageType>	
</message>
```
####5.2用户接收普通的地理位置信息：
```xml
<message type="chat"  from=“2675f682760f4150a0124a8ac4ba0dd2@54.255.140.120” to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>4</messageType>	
</message>
```
####5.3用户发送群组地理位置信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>4</messageType>	
</message>
```
####5.4用户接收群组地理位置信息：
```xml
<message type="chat"  from=“2675f682760f4150a0124a8ac4ba0dd2@54.255.140.120” to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessage xmls=“aft:message”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
			<groupUserJid>123456789@localhost.com</groupUserJid>
		</additionMessage>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>4</messageType>	
</message>
```