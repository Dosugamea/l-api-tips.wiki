### Image
<img src="https://github.com/Dosugamea/l-api-tips/blob/master/Images/gift.jpg?raw=true" width="300px">

### Example
	client = LINE(token="INPUT_YOUR_TOKEN")
	sendto = "gid or mid"
	productId = '1131ccc5-2a34-4c5a-9536-73041f72767f'
	client.sendGift(sendto,productId)

### Note
This can send Gift for specific place.  
productId can be got from LINE GIFT object (actually have to buy gift)  
Used product's Id can be sent, but can't get actually.  
This productId is Koala’s March(コアラのマーチ)(Japanese snack)