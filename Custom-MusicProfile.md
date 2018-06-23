### Image
TODO: take a screenshot

### Example
	import json
	client = LINE(token="INPUT_YOUR_TOKEN")
	music = {
		"id": "Music ID",
		"name": "Music Title",
		"artistName": "Music SubTitle",
		"imageUrl": "Icon Image URL",
		"url": "URL to be opened when touching music",
		"type": "mt",
		"country": "JP"
	}
	profile = client.getProfile()
	profile.musicProfile = json.dumps(music)
	client.updateProfile(profile)
