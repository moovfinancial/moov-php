# RTAAdvice

Details of a decision the card network made without asking Moov.


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `networkResponseCode`                                                           | *?string*                                                                       | :heavy_minus_sign:                                                              | The raw response code the card network returned.                                |
| `standIn`                                                                       | *bool*                                                                          | :heavy_check_mark:                                                              | Indicates whether the card network decided through its own stand-in processing. |