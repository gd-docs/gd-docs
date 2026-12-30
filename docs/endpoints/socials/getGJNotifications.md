# getGJNotifications.php

Fetches your notifications.

## Parameters

| Parameter       | Explanation | Required |
| --------------- | ----------- | -------- |
| `accountID`     | <ParamDesc name="accountID"/> | Yes |
| `gjp2`          | <ParamDesc name="gjp2"/> | Yes |
| `secret`        | <ParamDesc name="secret" type="common"/> | Yes |
| `mask`          | Bit mask for enabled/disabled notification types, see below for details. Defaults to `65535` (all enabled) if left out |  |
| `page`          | Which page of notifications you want, starting at 0. Defaults to the first if left out |  |
| `total`         | The amount of notifications to fetch, defaults to 10. Seemingly has no upper boundary |  |
| `gameVersion`   | <ParamDesc name="gameVersion"/> |  |
| `binaryVersion` | <ParamDesc name="binaryVersion"/> |  |
| `udid`          | <ParamDesc name="udid"/> |  |
| `uuid`          | <ParamDesc name="uuid"/> |  |
| `dvs`           | <ParamDesc name="dvs"/> |  |

## Bit Mask

The `mask` parameter is a bit field of the notification types you have enabled: a set bit means enabled, a cleared bit means disabled.

| Bit | Value | Setting | [Notification types](/resources/server/notification.md#notification-types) |
| --- | ----- | ---------------- | --------------- |
| 0   | `1`   | Friend Uploads   | `2`, `3`, `10`  |
| 1   | `2`   | Followed Uploads | `2`, `3`, `10`  |
| 2   | `4`   | Downloads        | `11`            |
| 4   | `16`  | Followers        | `13`            |
| 5   | `32`  | Friend Accepts   | `14`            |
| 6   | `64`  | Friend Rates     | `15`            |

Type `6` (Hyped) has no toggle and is always included.

To build the mask, start at `65535` and subtract the value of each disabled setting:
- Everything enabled: `65535`
- Downloads disabled: `65535 - 4 = 65531`
- Followers and Friend Rates disabled: `65535 - 16 - 64 = 65455`
- Everything disabled: `65416`

## Response

The [Notification Objects](/resources/server/notification.md), separated by pipes `|`, ordered from newest to oldest. After that, a `#` separates the page info, which is in the format `total:offset:amount` where total is the total number of notifications for the query, offset is the offset from which the current page starts and amount is the number of notifications per page.

All notifications returned by this request are marked as read, so their `isNew` key (key 7) will be `0` the next time they are fetched.

## Example Response

`1:238895:2:15:3:star:4:UmF0ZWQh:5:PGNnPjFNYWRKYWNrMTwvYz4ncyBsZXZlbCA8Y3k-U0hVU0g8L2M-IGlzIG5vdyA8Y3M-UmF0ZWQ8L2M-IQ==:6:1 week:7:0:8:1:9:149626560:10::11:0:12:0:13:0:14:0:15:14452988:16:1MadJack1|1:238513:2:15:3:epic:4:RXBpYyE=:5:PGNnPnJvYWRraWxsZXI8L2M-J3MgbGV2ZWwgPGN5PmtpbGxlZDwvYz4gaXMgbm93IDxjbz5FcGljPC9jPiE=:6:1 week:7:0:8:1:9:149867590:10::11:0:12:0:13:0:14:0:15:2171511:16:roadkiller#2:0:10`

