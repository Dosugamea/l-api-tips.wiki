### Image
<img src="https://github.com/Dosugamea/l-api-tips/blob/master/Images/announce.jpg?raw=true" width="300px">

### Example
	client = LINE(token="INPUT_YOUR_TOKEN")
	sendto = "[Group] gid / [1_to_1] mid to talk"
	d_link = line://nv/chatMsg?chatId="+sendto+"&messageId=1919810"
	an = ChatRoomAnnouncementContents(
		displayFields=5,
		text="Hello world",
		link=d_link,
		thumbnail="image_link or None"
	)
	cl.createChatRoomAnnouncement(gid,type,an)

### Note
Very sadly, custom link can't use anymore.  
It returns TalkException(reason='Invalid message link ...')  
We have to use normal link or dummy like this.