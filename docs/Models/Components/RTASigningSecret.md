# RTASigningSecret

A secret Moov uses to sign real-time authorization messages (`X-Moov-Signature`).

Moov signs each message with the `primary` secret and, when one exists, the `secondary` secret, one signature for each.

A message is valid if any signature matches a non-retired secret you have, so you can deploy a new secret at any time after you generate it.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `signingSecretID`                                                                      | *string*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `status`                                                                               | [Components\RTASigningSecretStatus](../../Models/Components/RTASigningSecretStatus.md) | :heavy_check_mark:                                                                     | Where a signing secret is in its rotation.                                             |
| `createdOn`                                                                            | [\DateTime](https://www.php.net/manual/en/class.datetime.php)                          | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `retiredOn`                                                                            | [\DateTime](https://www.php.net/manual/en/class.datetime.php)                          | :heavy_minus_sign:                                                                     | N/A                                                                                    |