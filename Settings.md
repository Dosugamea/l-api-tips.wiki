## Base(getSettings)
|Key|Value|Note|
|:---|:---:|:---:|
|contactMyTicket|'NGS...'|str FriendLinkTicket|
|e2eeEnable|False|bool use_e2ee_or_not|
|preferenceLocale|'ja'|str locale|
|notificationDisabledWithSub|True|?|
|notificationEnable|True|bool about notify|
|notificationGroupInvitation|True|bool about notify|
|notificationIncomingCall|False|bool about notify|
|notificationMention|True|bool about notify|
|notificationMuteExpiration|-1|?|
|notificationNewMessage|True|bool about notify|
|notificationSoundGroup|None|str customSound(unconfirmed)|
|notificationSoundMessage|None|str customSound(unconfirmed)|
|notificationShowMessage|True|bool about notify|
|privacyAllowNearby|False|bool|
|privacyAllowSecondaryDeviceLogin|True|bool|
|privacyProfileImagePostToMyhome|False|bool|
|privacyProfileMusicPostToMyhome|True|bool|
|privacyReceiveMessagesFromNotFriend|True|bool|
|privacySearchByUserid|False|bool|
|privacySearchByEmail|False|bool|
|privacySearchByPhoneNumber|False|bool|
|privacySyncContacts|False|bool|
|customModes|{}|?|
|emailConfirmationStatus|3|?|
|identityProvider|1|int identityType|
|identityIdentifier|'ryu...'|(str mailAddress)|
|snsAccounts|{1: '1026...'}|dict connected snsAccounts|
|hitokotoBackupRequested|True|bool (unused old value)|
|phoneRegistration|False|int unixtime (unconfirmed)|
|botUseAgreementAcceptedAt|-1|?|
|agreementSquareTime|-1|int the time when you agreed square or openchat terms|
|agreementNearbyTime|-1|int the time when you agreed nearBy terms|

## Note
The settings are different per device.
You can't change other device's settings by one device token.