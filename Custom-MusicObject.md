### Image
TODO: take a screenshot

### Example
	client = LINE(token="INPUT_YOUR_TOKEN")
	sendto = "gid or mid"
	contentMetadata = {
		'text': 'songTitle',
		'subText': 'artistName',
		'id': 'mt000000000a6b79f9',
		'previewUrl': 'Thumbnail to be displayed',
		'linkUri': 'Other Link to be opened',
		'i-linkUri': 'iPhone Link to be opened',
		'a-linkUri': 'Android Link to be opened',
		'i-installUrl': 'iPhone LINE_Music AppInstall_Link',
		'a-installUrl': 'Android LINE_Music AppInstall_Link',
		'a-packageName': 'jp.linecorp.linemusic.android',
		'type': 'mt',
		'countryCode': 'JP',
		'ORGCONTP': 'MUSIC'
	}
	client.sendMessage(sendto, '', contentMetadata, 19)

### Note
Add to linepy/talk.py if you frequently use, this is useful.
	@loggedIn
	def sendMusic(self, to, musicid, title, artist, thumblink, link):
		contentMetadata = {
			'text': title,
			'subText': artist,
			'id': musicid,
			'previewUrl': thumblink,
			'linkUri': link,
			'i-linkUri': link,
			'a-linkUri': link,
			'i-installUrl': link,
			'a-installUrl': link,
			'a-packageName': 'jp.linecorp.linemusic.android',
			'type': 'mt',
			'countryCode': 'JP',
			'ORGCONTP': 'MUSIC'
		}
		return self.sendMessage(to, '', contentMetadata, 19)