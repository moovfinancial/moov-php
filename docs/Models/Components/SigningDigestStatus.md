# SigningDigestStatus

Registration status of a signing digest.

- `pending`: In production, MyPinPad (MPP) has not confirmed the digest yet. Moov confirms digests with MPP manually.
- `registered`: MPP confirmed the digest, or the application is in sandbox, where no confirmation applies. Sandbox digests are registered immediately at creation and when added.


## Values

| Name         | Value        |
| ------------ | ------------ |
| `Undefined`  | undefined    |
| `Pending`    | pending      |
| `Registered` | registered   |