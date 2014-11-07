##文字消息：
####普通的用户发送：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<messageText>文本消息内容</messageText>
		</addMessageInfo>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>0</messageType>	
</message>
```
####普通接收：
```xml
<message type="chat"  from=“2675f682760f4150a0124a8ac4ba0dd2@54.255.140.120” to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<messageText>文本消息内容</messageText>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>0</messageType>	
</message>
```
####群组发消息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<messageText>文本消息内容</messageText>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>0</messageType>	
</message>
```
####群组接收消息：
```xml
<message type="chat"  from=“2675f682760f4150a0124a8ac4ba0dd2@54.255.140.120” to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<messageText>文本消息内容</messageText>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>0</messageType>	
</message>
```
##语音消息：
####普通发：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
		</addMessageInfo>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
####普通接：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
####群组发：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
####群组收：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120"  to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileData>文件内容的base64编码</fileData>
			<timeLength>1.000000001</timeLength>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>1</messageType>	
</message>
```
##视频消息：
####普通发：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
		</addMessageInfo>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
####普通接：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
####群组发：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
####群组收：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120"  to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<timeLength>1.000000001</timeLength>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>2</messageType>	
</message>
```
##图片消息：
####普通发：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
		</addMessageInfo>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
####普通接：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
####群组发：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```
####群组收：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120"  to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<fileName>文件名称</fileName>
			<filePath>文件下载路径</filePath>
			<aspectRatio>4.76092</aspectRatio>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>3</messageType>	
</message>
```