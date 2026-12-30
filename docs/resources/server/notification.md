# Server Notification Resource

## Notification

Notifications are a feature in Geometry Dash where you can receive alerts about events such as your levels reaching a certain amount of downloads, or one of your friends/people you follow getting a rated level.

A typical notification server response is structured with a `key:value:key:value` pairing and is then split with a `|`.
<!-- tabs:start -->

#### **Notification Example Response**
```md
1:238513:2:15:3:epic:4:RXBpYyE=:5:PGNnPnJvYWRraWxsZXI8L2M-J3MgbGV2ZWwgPGN5PmtpbGxlZDwvYz4gaXMgbm93IDxjbz5FcGljPC9jPiE=:6:1 week:7:0:8:1:9:149867590:10::11:0:12:0:13:0:14:0:15:2171511:16:roadkiller
```
<!-- tabs:end -->

Each `key` is tied to a component within the client and the `value` sets data for the specific component.
A list of all known keys can be found in the table below.

### Notification Structure

| Key | Name/Value | Type | Description |
| --- | ---------- | ---- | ----------- |
| 1   | notificationID  | **Integer** | The notification ID
| 2   | type  | **Integer** | The notification's type, see [Notification Types](#notification-types) below
| 3   | emoteIcon   | **String** | The name of the emote used as the icon, see [Emotes](#emotes) below
| 4   | title      | **String** | The title encoded in [Base64](/topics/encryption/base64.md)
| 5   | description | **String** | The description of the notification encoded in [Base64](/topics/encryption/base64.md), may contain [color tags](/topics/tags.md)
| 6   | age   | **String** | How old the notification is. The format depends on the server, with the official servers using relative times (e.g. "1 week")
| 7   | isNew		   | **Bool** | Whether you are seeing the notification for the first time. Adds a green circle to the top left of the notification's icon in-game
| 8	  | hasLevel	   | **Integer** | 1 if a level is attached to this notification, 2 if a list is attached, 0 otherwise
| 9	  | levelID	   | **Integer** | The level or list ID for this notification, if it has one. 0 otherwise
| 10  | achievement	   | **String** | The achievement given by this notification
| 11   | unknown		   | **Integer** | Seems to always be 0
| 12  | unknown		   | **Integer** | Seems to always be 0
| 13  | hasChest		 | **Bool** | Whether the notification has a chest
| 14  | chestType		 | **Integer** | 0 if chest isn't present, otherwise a value from 1 to 9 indicating the texture the chest will use
| 15  | accountID		 | **Integer** | The account ID of the account associated with this notification, if applicable. 0 otherwise
| 16  | username   	 | **String** | The username of the account associated with this notification, if applicable

Keys 11-14 are only sent by the official servers. Some server implementations omit them entirely, which the client handles without issue.

### Notification Types

| Type | Name | Description | Recipient(s) |
| ---- | ---- | ----------- | ------------ |
| `2` | Daily Level | When a level becomes the new daily level | The level creator's friends and followers |
| `3` | Weekly Demon | When a level becomes the new weekly demon | The level creator's friends and followers |
| `6` | Hyped | When a level ends up in the Hyped tab | The level creator |
| `10` | New Level/List | When a new level/list is uploaded (depending on the toggles set for the notify setting on a new level/list upload) | The uploader's friends and/or followers |
| `11` | Downloads | When a level reaches a [download milestone](#milestones) | The level creator |
| `13` | Followers | When a user reaches a [follower milestone](#milestones) | The user who gained the followers |
| `14` | Friend Accept | When a friend request is accepted | The sender of the friend request (not the person who accepted it) |
| `15` | Friend Rate | When a friend's level gets rated | The level creator's friends |

Notifications of types `2`, `3`, `6`, `11` and `13` are only ever sent once per event; for example, a download milestone notification is sent the first time your level reaches that amount of downloads, but never again. The other types can be sent multiple times.

Which of these types you receive is controlled by a per-account [bit mask](/endpoints/socials/getGJNotifications.md#bit-mask).

*Please note that this list isn't complete; it only contains currently known types.*

#### Daily Level/Weekly Demon (types 2 & 3)

- **Title:** `Daily Level!`/`Weekly Demon!`
- **Description:** `<cg>{creator}</c>'s level <cy>{level}</c> is the <cc>Daily Level</c>!`/`<cg>{creator}</c>'s level <cy>{level}</c> is the <cr>Weekly Demon</c>!`
- **Emote:** `royal`/`extremedemon`

Keys [`8` (hasLevel)](#notification-structure) & [`9` (levelID)](#notification-structure) are present and populated (with the level ID of the daily/weekly level).

#### Hyped (type 6)

- **Title:** `Hyped!`
- **Description:** `Your level <cg>{level}</c> was <ct>Hyped</c>!`
- **Emote:** `hyped`

Keys [`8` (hasLevel)](#notification-structure) & [`9` (levelID)](#notification-structure) are present and populated (with the level ID of the Hyped level).

#### New Level/New List (type 10)

- **Title:** `New Level!`/`New List!`
- **Description:** `<cg>{uploader}</c> uploaded <cy>{level/list}</c>!`
- **Emote:** `cube`

Keys [`8` (hasLevel)](#notification-structure) & [`9` (levelID)](#notification-structure) are present and populated (with the new level's/list's ID).

#### Downloads (type 11)

- **Title:** `{downloads} Downloads!`
- **Description:** `Your level <cg>{level}</c> reached <cy>{downloads}</c> downloads!`
- **Emote:** `download`

Keys [`8` (hasLevel)](#notification-structure) & [`9` (levelID)](#notification-structure) are present and populated (with the level ID for the reached milestone).

#### Followers (type 13)

- **Title:** `First Follower!` when the count is 1, otherwise `{followers} Followers!`
- **Description:** `Someone is now <cy>following</c> you!` when the count is 1, otherwise `You now have <cy>{followers}</c> followers!`
- **Emote:** `party`
- **Achievement:** reaching 1 follower also gives the achievement `geometry.ach.follower01`, sent in key 10

#### Friend Accept (type 14)

- **Title:** `New Friend!`
- **Description:** `<cg>{username}</c> accepted your friend request!`
- **Emote:** `handshake`

The account associated with the notification (keys 15 and 16) is the account that accepted the request.

#### Level Rate (type 15)

- **Title:** `Rated!`/`Featured!`/`Epic!`/`Legendary!`/`Mythic!`
- **Description:** `<cg>{creator}</c>'s level <cy>{level}</c> is now <co>{rate}</c>!`
- **Emote:** `star` for rated levels, otherwise the lowercase rate name (`featured`, `epic`, `legendary`, `mythic`)

Keys [`8` (hasLevel)](#notification-structure) & [`9` (levelID)](#notification-structure) are present and populated (with the level ID of the newly rated level).

### Milestones

Download notifications (type 11) are sent when a level reaches any of the following amounts of downloads: `100`, `250`, `500`, `1,000`, `5,000`, `10,000`, `50,000`, `100,000`, `500,000` (the rest is currently unknown)

Follower notifications (type 13) are sent when your account reaches any of the following amounts of followers: `1`, `10`. (the rest is currently unknown)

### Emotes

The following emotes are used as notification icons:

| Emote | Used by |
| ----- | ------- |
| `royal` | Daily level (2) |
| `extremedemon` | Weekly demon (3) |
| `hyped` | Hyped levels (6) |
| `cube` | New level/list uploads (10) |
| `download` | Download milestones (11) |
| `party` | Follower milestones (13) |
| `handshake` | Friend accepts (14) |
| `star` | Rated levels (15) |
| `featured` | Featured levels (15) |
| `epic` | Epic levels (15) |
| `legendary` | Legendary levels (15) |
| `mythic` | Mythic levels (15) |
