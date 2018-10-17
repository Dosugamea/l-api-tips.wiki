## 0:END_OF_OPERATION
Operation End (No parameters)
 
## 2:NOTIFIED_UPDATE_PROFILE
When Friend Profile Updated.

| Type | Value | Note |
|:---:|:-----:|:-----:|
|param1|'u2268852ba9a80e13dXXXXXXXXXXXXXXX'|mid|
|param2|'16'| Type(?)|
|param3|'{}' |?|

## 5:NOTIFIED_ADD_CONTACT
Happen when Add as Contact.
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'u2268852ba9a80e13dXXXXXXXXXXXXXXX'|mid(Added User)|
|param2|None||
|param3|None||

## 8:NOTIFIED_RECOMMEND_CONTACT
Happen when Add as Contact.
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'u2268852ba9a80e13dXXXXXXXXXXXXXXX'|mid(Added User)|
|param2|'0'|?|
|param3|None||

## 9:CREATE_GROUP
Happen when Create Group(by self)
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'cce853243eef0a1ebbaca26XXXXXXXXXX'|createdGroupId|
|param2|None||
|param3|None||

## 10:UPDATE_GROUP
Happen when Group Update(by self)
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'c1a2ac5e38fb50f9ad82dc2XXXXXXXXXX'|updatedGroupId|
|param2|'1'|updateType(1=Name,2=Picture,4=UrlPrevent)|
|param3|None||

## 11:NOTIFIED_UPDATE_GROUP
Happen when Group Updated
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'c1a2ac5e38fb50f9ad82dc2XXXXXXXXXX'|updatedGroupId|
|param2|'u406682701b0d659de02e00XXXXXXXXXX'|updatedUserMid|
|param3|'1'|updateType(1=Name,2=Picture,4=UrlPrevent)|

## 12:INVITE_INTO_GROUP
Happen when Invite anyone to group.(by self)

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 13:NOTIFIED_INVITE_INTO_GROUP
Happen when someone invited you to group.<br>
Or when someone invited other in Group that you joined.<br>
(自分が招待されたとき<br>
および 自分の参加しているグループの誰かが誰かをグループに招待したとき)
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'c1a2ac5e38fb50f9ad82dc2XXXXXXXXXX'|groupId|
|param2|'u406682701b0d659de02e00XXXXXXXXXX'|inviter(made invite)|
|param3|['uef4ba361792688e594dfc9XXXXXXXXXX']|invitee(got invite list)|

## 14:LEAVE_GROUP
Happen when you leave.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 15:NOTIFIED_LEAVE_GROUP
Happen when anyone leave from group that you joined.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'c1a2ac5e38fb50f9ad82dc2XXXXXXXXXX'|groupId|
|param2|'uef4ba361792688e594dfc9XXXXXXXXXX'|userMid|
|param3|||

## 16:ACCEPT_GROUP_INVITATION
Happen when you join to group.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 17:NOTIFIED_ACCEPT_GROUP_INVITATION
Happen when someone join to group that you joined.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 18:KICKOUT_FROM_GROUP
Happen when you kickout someone.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 19:NOTIFIED_KICKOUT_FROM_GROUP
Happen when someone kickouted in group that you joined.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'c1a2ac5e38fb50f9ad82dc2XXXXXXXXXX'|groupId|
|param2|'uef4ba361792688e594dfc9XXXXXXXXXX'|kickerMid|
|param3|'uef4ba361792688e594dfc8XXXXXXXXXX'|gotKickMid|

## 20:CREATE_ROOM
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 21:INVITE_INTO_ROOM
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 22:NOTIFIED_INVITE_INTO_ROOM
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 23:LEAVE_ROOM
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 24:NOTIFIED_LEAVE_ROOM
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 25:SEND_MESSAGE
Happen when Send Message.(by self)

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'0'|?|
|param2|None||
|param3|None||
|message|Message()||

## 26:RECEIVE_MESSAGE
Happen when Recieve Message.
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'0'|gid/mid|
|param2|None|AnnounceID|
|param3|None||
|message|Message()||

## 30:RECEIVE_ANNOUNCEMENT
Happen when Announce Changed.<br>
Not verified but sometimes delay(?).
 
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'u406682701b0d659deXXXXXXXXXXXXXXX'|gid/mid|
|param2|'219'|AnnounceID|
|param3|'c' |c="Created", d="Deleted"|

## 31:CANCEL_INVITATION_GROUP
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 32:NOTIFIED_CANCEL_INVITATION_GROUP
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 34:REJECT_GROUP_INVITATION
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 35:NOTIFIED_REJECT_GROUP_INVITATION
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 40:SEND_CHAT_CHECKED
Happen when you read message.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'u406682701b0d659deXXXXXXXXXXXXXXX'|gid/mid/roomid(Read at)|
|param2|'7649592103475'|LatestMessageID(Old Messages in same place be read too)|
|param3|'0' | ? |

## 41:SEND_CHAT_REMOVED
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 50:NOTIFIED_RECEIVED_CALL
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 51:CANCEL_CALL
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 55:NOTIFIED_READ_MESSAGE
Happen when someone read your message.

| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|'u406682701b0d659deXXXXXXXXXXXXXXX'|gid/mid/roomid(Read at)|
|param2|'u406682701b0d659deXXXXXXXXXXXXXXX'|mid(Read user)|
|param3|'7652603206585'| MessageID |

## 62:FRIEND_REQUEST_ACCEPTED
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 69:UPDATE_GROUPPREFERENCE
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||

## 88:NOTIFIED_FRIEND_REQUEST
| Type | Value | Note |
|:---:|:-------:|:------:|
|param1|||
|param2|||
|param3|||