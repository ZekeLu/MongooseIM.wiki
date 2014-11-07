##1.文字消息：
####1.1用户发送普通文字消息：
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
####1.2用户接收普通文字消息：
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
####1.3用户发送群组聊天文字消息：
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
####1.4用户接收群组文字消息：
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
##2.语音消息：
####2.1用户发送普通语音消息：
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
####2.2用户接收普通语音消息：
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
####2.4用户发送群组语音消息：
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
####2.4用户接收群组语音消息：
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
##3.视频消息：
####3.1用户发送普通的视频文件消息：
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
####3.2用户接收普通的视频文件消息：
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
####3.3用户发送群组视频文件信息：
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
####3.4用户接收群组视频文件信息：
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
##4.图片消息：
####4.1用户发送普通图片信息：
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
####4.2用户接受普通图片信息：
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
####4.3用户发送群组图片信息：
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
####4.4用户接收群组图片信息：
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
##5.位置消息：
####5.1用户发送普通的地理位置信息：
```xml
<message type="chat" to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
		</addMessageInfo>
	</body>
	<isGroupChat>0</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>4</messageType>	
</message>
```
####5.2用户接受普通的地理位置信息：
```xml
<message type="chat"  from=“2675f682760f4150a0124a8ac4ba0dd2@54.255.140.120” to="2675f682-760f4150a0124a8ac4ba0dd2@54.255.140.120">
	<body>
		<messageID>字符串</messageID>
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
		</addMessageInfo>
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
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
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
		<additionMessageInfo xmls=“http://kissnapp.com/message/AdditionMessage”>
			<latitude>70.123456</latitude>
			<longitude>70.123456</longitude>
			<chatRoomUserJid>123456789@localhost.com</chatRoomUserJid>
		</addMessageInfo>
	</body>
	<timestamp>世界标准UTC时间格式</timestamp> 
	<isGroupChat>1</isGroupChat>
	<isPrivate>0/1</isPrivate>
	<messageType>4</messageType>	
</message>
```