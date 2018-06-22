### Image
TODO: take a screenshot

### Example
    client = LINE(token="INPUT_YOUR_TOKEN")
    footer = {
        "AGENT_ICON": "Icon_link",
        "AGENT_NAME": "Title",
        "AGENT_LINK": "URL"
    }
    client.sendMessage(sendto, text, contentMetadata=footer)