### Image
<img src="https://github.com/Dosugamea/l-api-tips/blob/master/Images/footer.jpg?raw=true" width="300px">

### Example
    client = LINE(token="INPUT_YOUR_TOKEN")
    footer = {
        "AGENT_ICON": "Icon_link",
        "AGENT_NAME": "Title",
        "AGENT_LINK": "URL"
    }
    client.sendMessage(sendto, text, contentMetadata=footer)