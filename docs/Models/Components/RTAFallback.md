# RTAFallback

What Moov does when an authorization request gets no valid decision.


## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `timeout`                                                                                                    | [Components\RTAFallbackAction](../../Models/Components/RTAFallbackAction.md)                                 | :heavy_check_mark:                                                                                           | Applies when no response arrives before the deadline or Moov cannot reach `decisionURL`.                     |
| `invalid`                                                                                                    | [Components\RTAFallbackAction](../../Models/Components/RTAFallbackAction.md)                                 | :heavy_check_mark:                                                                                           | Applies when a response is malformed, has no `decision`, or has an `approve` decision that fails validation. |