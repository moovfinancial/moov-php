# RTAReplay

Request body to replay messages: Moov delivers them to the endpoint again.

Send exactly one of `messageIDs`, `authorizationID`, or a time range (`startDateTime` and `endDateTime`).
`statuses` can only be combined with a time range.


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `messageIDs`                                                                        | array<*string*>                                                                     | :heavy_minus_sign:                                                                  | The IDs of the messages to replay.                                                  |
| `authorizationID`                                                                   | *?string*                                                                           | :heavy_minus_sign:                                                                  | Replay every message about this authorization.                                      |
| `startDateTime`                                                                     | [\DateTime](https://www.php.net/manual/en/class.datetime.php)                       | :heavy_minus_sign:                                                                  | Inclusive start of the time range of messages to replay. Requires `endDateTime`.    |
| `endDateTime`                                                                       | [\DateTime](https://www.php.net/manual/en/class.datetime.php)                       | :heavy_minus_sign:                                                                  | Exclusive end of the time range of messages to replay. Requires `startDateTime`.    |
| `statuses`                                                                          | array<[Components\RTADeliveryStatus](../../Models/Components/RTADeliveryStatus.md)> | :heavy_minus_sign:                                                                  | Only replay messages with these delivery statuses. Defaults to all statuses.        |