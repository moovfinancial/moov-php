# IssuingTransactions

## Overview

### Available Operations

* [createRTAConfig](#creatertaconfig) - Create the account's real-time authorization (RTA) configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [getRTAConfig](#getrtaconfig) - Retrieve the account's real-time authorization configuration, including Moov's defaults where applicable for unset values.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [updateRTAConfig](#updatertaconfig) - Update the account's real-time authorization configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [listRTADeliveryStates](#listrtadeliverystates) - List the delivery state of each of the account's endpoints. A delivery state shows whether Moov is sending messages to the endpoint or has paused after repeated failures.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [listRTAMessages](#listrtamessages) - List the account's real-time authorization (RTA) messages, oldest first, with their delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [getRTAMessage](#getrtamessage) - Retrieve a real-time authorization (RTA) message with its delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.
* [replayRTAMessages](#replayrtamessages) - Replay real-time authorization (RTA) messages. Moov delivers them to the endpoint again with the same `messageID`.

Moov may deliver a replayed message more than once, so use the `messageID` to ignore duplicates.

Requires an existing configuration with `notificationsEnabled` set to `true`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.write` scope.
* [createRTASigningSecret](#creatertasigningsecret) - Generate a new primary signing secret. The previous primary secret becomes the secondary secret, and any
earlier secondary secret is retired. The response is the only time Moov returns the secret value.

Requires an existing configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [listRTASigningSecrets](#listrtasigningsecrets) - List the account's signing secrets. Secret values are not returned.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [retireRTASigningSecret](#retirertasigningsecret) - Retire a secondary signing secret after you stop using it to verify messages, so Moov stops signing with it.

If you do not retire it, Moov retires it when you generate the next secret.

You cannot retire the primary secret. Generate a new one instead.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.
* [listActivity](#listactivity) - List issued card activity associated with a Moov account.

Activity includes authorizations and settlements in a single list.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [getActivity](#getactivity) - Retrieve a single issued card activity associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [listAuthorizations](#listauthorizations) - List issued card authorizations associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [getAuthorization](#getauthorization) - Retrieves details of an authorization associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [listAuthorizationEvents](#listauthorizationevents) - List card network and Moov platform events that affect the authorization and its hold on a wallet balance.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.
* [list](#list) - List issued card transactions associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

## createRTAConfig

Create the account's real-time authorization (RTA) configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="createRTAConfig" method="post" path="/issuing/real-time-authorization/{accountID}/config" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$createRTAConfig = new Components\CreateRTAConfig(
    notificationURL: 'https://royal-precedent.info',
);

$response = $sdk->issuingTransactions->createRTAConfig(
    accountID: '<id>',
    createRTAConfig: $createRTAConfig

);

if ($response->rtaConfig !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `accountID`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | The Moov account that receives real-time authorization (RTA) messages.   |
| `createRTAConfig`                                                        | [Components\CreateRTAConfig](../../Models/Components/CreateRTAConfig.md) | :heavy_check_mark:                                                       | N/A                                                                      |

### Response

**[?Operations\CreateRTAConfigResponse](../../Models/Operations/CreateRTAConfigResponse.md)**

### Errors

| Error Type            | Status Code           | Content Type          |
| --------------------- | --------------------- | --------------------- |
| Errors\GenericError   | 400, 409              | application/json      |
| Errors\RTAConfigError | 422                   | application/json      |
| Errors\APIException   | 4XX, 5XX              | \*/\*                 |

## getRTAConfig

Retrieve the account's real-time authorization configuration, including Moov's defaults where applicable for unset values.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="getRTAConfig" method="get" path="/issuing/real-time-authorization/{accountID}/config" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->getRTAConfig(
    accountID: '<id>'
);

if ($response->rtaConfig !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[?Operations\GetRTAConfigResponse](../../Models/Operations/GetRTAConfigResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## updateRTAConfig

Update the account's real-time authorization configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateRTAConfig" method="patch" path="/issuing/real-time-authorization/{accountID}/config" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$updateRTAConfig = new Components\UpdateRTAConfig();

$response = $sdk->issuingTransactions->updateRTAConfig(
    accountID: '<id>',
    updateRTAConfig: $updateRTAConfig

);

if ($response->rtaConfig !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `accountID`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | The Moov account that receives real-time authorization (RTA) messages.   |
| `updateRTAConfig`                                                        | [Components\UpdateRTAConfig](../../Models/Components/UpdateRTAConfig.md) | :heavy_check_mark:                                                       | N/A                                                                      |

### Response

**[?Operations\UpdateRTAConfigResponse](../../Models/Operations/UpdateRTAConfigResponse.md)**

### Errors

| Error Type            | Status Code           | Content Type          |
| --------------------- | --------------------- | --------------------- |
| Errors\GenericError   | 400, 409              | application/json      |
| Errors\RTAConfigError | 422                   | application/json      |
| Errors\APIException   | 4XX, 5XX              | \*/\*                 |

## listRTADeliveryStates

List the delivery state of each of the account's endpoints. A delivery state shows whether Moov is sending messages to the endpoint or has paused after repeated failures.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listRTADeliveryStates" method="get" path="/issuing/real-time-authorization/{accountID}/delivery-states" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->listRTADeliveryStates(
    accountID: '<id>'
);

if ($response->rtaDeliveryStates !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[?Operations\ListRTADeliveryStatesResponse](../../Models/Operations/ListRTADeliveryStatesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## listRTAMessages

List the account's real-time authorization (RTA) messages, oldest first, with their delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listRTAMessages" method="get" path="/issuing/real-time-authorization/{accountID}/messages" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;
use Moov\MoovPhp\Models\Operations;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$request = new Operations\ListRTAMessagesRequest(
    accountID: '<id>',
    count: 20,
);

$response = $sdk->issuingTransactions->listRTAMessages(
    request: $request
);

if ($response->rtaMessages !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `$request`                                                                             | [Operations\ListRTAMessagesRequest](../../Models/Operations/ListRTAMessagesRequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |

### Response

**[?Operations\ListRTAMessagesResponse](../../Models/Operations/ListRTAMessagesResponse.md)**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| Errors\GenericError         | 400                         | application/json            |
| Errors\ListRTAMessagesError | 422                         | application/json            |
| Errors\APIException         | 4XX, 5XX                    | \*/\*                       |

## getRTAMessage

Retrieve a real-time authorization (RTA) message with its delivery status.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="getRTAMessage" method="get" path="/issuing/real-time-authorization/{accountID}/messages/{messageID}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->getRTAMessage(
    accountID: '<id>',
    messageID: '<id>'

);

if ($response->rtaMessage !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `messageID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The ID of the message.                                                 |

### Response

**[?Operations\GetRTAMessageResponse](../../Models/Operations/GetRTAMessageResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## replayRTAMessages

Replay real-time authorization (RTA) messages. Moov delivers them to the endpoint again with the same `messageID`.

Moov may deliver a replayed message more than once, so use the `messageID` to ignore duplicates.

Requires an existing configuration with `notificationsEnabled` set to `true`.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/),
specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="replayRTAMessages" method="post" path="/issuing/real-time-authorization/{accountID}/replays" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$rtaReplay = new Components\RTAReplay();

$response = $sdk->issuingTransactions->replayRTAMessages(
    accountID: '<id>',
    rtaReplay: $rtaReplay

);

if ($response->rtaReplayResult !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `rtaReplay`                                                            | [Components\RTAReplay](../../Models/Components/RTAReplay.md)           | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[?Operations\ReplayRTAMessagesResponse](../../Models/Operations/ReplayRTAMessagesResponse.md)**

### Errors

| Error Type            | Status Code           | Content Type          |
| --------------------- | --------------------- | --------------------- |
| Errors\GenericError   | 400, 409              | application/json      |
| Errors\RTAReplayError | 422                   | application/json      |
| Errors\APIException   | 4XX, 5XX              | \*/\*                 |

## createRTASigningSecret

Generate a new primary signing secret. The previous primary secret becomes the secondary secret, and any
earlier secondary secret is retired. The response is the only time Moov returns the secret value.

Requires an existing configuration.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="createRTASigningSecret" method="post" path="/issuing/real-time-authorization/{accountID}/signing-secrets" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->createRTASigningSecret(
    accountID: '<id>'
);

if ($response->createdRTASigningSecret !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[?Operations\CreateRTASigningSecretResponse](../../Models/Operations/CreateRTASigningSecretResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\GenericError | 400, 409            | application/json    |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## listRTASigningSecrets

List the account's signing secrets. Secret values are not returned.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listRTASigningSecrets" method="get" path="/issuing/real-time-authorization/{accountID}/signing-secrets" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->listRTASigningSecrets(
    accountID: '<id>'
);

if ($response->rtaSigningSecrets !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |

### Response

**[?Operations\ListRTASigningSecretsResponse](../../Models/Operations/ListRTASigningSecretsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## retireRTASigningSecret

Retire a secondary signing secret after you stop using it to verify messages, so Moov stops signing with it.

If you do not retire it, Moov retires it when you generate the next secret.

You cannot retire the primary secret. Generate a new one instead.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="retireRTASigningSecret" method="delete" path="/issuing/real-time-authorization/{accountID}/signing-secrets/{signingSecretID}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->retireRTASigningSecret(
    accountID: '<id>',
    signingSecretID: '<id>'

);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | The Moov account that receives real-time authorization (RTA) messages. |
| `signingSecretID`                                                      | *string*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[?Operations\RetireRTASigningSecretResponse](../../Models/Operations/RetireRTASigningSecretResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\GenericError | 400, 409            | application/json    |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## listActivity

List issued card activity associated with a Moov account.

Activity includes authorizations and settlements in a single list.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listIssuedCardActivity" method="get" path="/issuing/{accountID}/activity" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;
use Moov\MoovPhp\Models\Operations;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$request = new Operations\ListIssuedCardActivityRequest(
    accountID: '<id>',
    skip: 60,
    count: 20,
);

$response = $sdk->issuingTransactions->listActivity(
    request: $request
);

if ($response->issuedCardActivities !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `$request`                                                                                           | [Operations\ListIssuedCardActivityRequest](../../Models/Operations/ListIssuedCardActivityRequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |

### Response

**[?Operations\ListIssuedCardActivityResponse](../../Models/Operations/ListIssuedCardActivityResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## getActivity

Retrieve a single issued card activity associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/)
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="getIssuedCardActivity" method="get" path="/issuing/{accountID}/activity/{id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->getActivity(
    accountID: '<id>',
    id: '<id>'

);

if ($response->issuedCardActivity !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `accountID`                                                                        | *string*                                                                           | :heavy_check_mark:                                                                 | The Moov business account for which cards have been issued.                        |
| `id`                                                                               | *string*                                                                           | :heavy_check_mark:                                                                 | The identifier for the activity item, either authorizationID or cardTransactionID. |

### Response

**[?Operations\GetIssuedCardActivityResponse](../../Models/Operations/GetIssuedCardActivityResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## listAuthorizations

List issued card authorizations associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listIssuedCardAuthorizations" method="get" path="/issuing/{accountID}/authorizations" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;
use Moov\MoovPhp\Models\Operations;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$request = new Operations\ListIssuedCardAuthorizationsRequest(
    accountID: '6465d95a-e945-4a49-8983-d74faa135bb4',
    skip: 60,
    count: 20,
);

$response = $sdk->issuingTransactions->listAuthorizations(
    request: $request
);

if ($response->issuedCardAuthorizations !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                       | [Operations\ListIssuedCardAuthorizationsRequest](../../Models/Operations/ListIssuedCardAuthorizationsRequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |

### Response

**[?Operations\ListIssuedCardAuthorizationsResponse](../../Models/Operations/ListIssuedCardAuthorizationsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## getAuthorization

Retrieves details of an authorization associated with a specific Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="getIssuedCardAuthorization" method="get" path="/issuing/{accountID}/authorizations/{authorizationID}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->getAuthorization(
    accountID: '0ccac2cc-6692-44a9-b0d1-35a1892c2db2',
    authorizationID: 'd9ee8dde-b1eb-492f-bea1-d8e09bccbc52'

);

if ($response->issuedCardAuthorization !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                   | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `accountID`                                                 | *string*                                                    | :heavy_check_mark:                                          | The Moov business account for which cards have been issued. |
| `authorizationID`                                           | *string*                                                    | :heavy_check_mark:                                          | N/A                                                         |

### Response

**[?Operations\GetIssuedCardAuthorizationResponse](../../Models/Operations/GetIssuedCardAuthorizationResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## listAuthorizationEvents

List card network and Moov platform events that affect the authorization and its hold on a wallet balance.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listIssuedCardAuthorizationEvents" method="get" path="/issuing/{accountID}/authorizations/{authorizationID}/events" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();



$response = $sdk->issuingTransactions->listAuthorizationEvents(
    accountID: 'f30f8cb3-64d8-4a5f-a427-965317fa559a',
    authorizationID: 'e6a0946d-f3d8-451e-9b1c-5bc346a95dd6',
    skip: 60,
    count: 20

);

if ($response->issuedCardAuthorizationEvents !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                 | *string*                                                                                                    | :heavy_check_mark:                                                                                          | The Moov business account for which cards have been issued.                                                 |                                                                                                             |
| `authorizationID`                                                                                           | *string*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `skip`                                                                                                      | *?int*                                                                                                      | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *?int*                                                                                                      | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |

### Response

**[?Operations\ListIssuedCardAuthorizationEventsResponse](../../Models/Operations/ListIssuedCardAuthorizationEventsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## list

List issued card transactions associated with a Moov account.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/issued-cards.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listIssuedCardTransactions" method="get" path="/issuing/{accountID}/card-transactions" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;
use Moov\MoovPhp\Models\Operations;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$request = new Operations\ListIssuedCardTransactionsRequest(
    accountID: '4efcb497-f915-4b6e-b973-e5e5bcc1fd34',
    skip: 60,
    count: 20,
);

$response = $sdk->issuingTransactions->list(
    request: $request
);

if ($response->issuedCardTransactions !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `$request`                                                                                                   | [Operations\ListIssuedCardTransactionsRequest](../../Models/Operations/ListIssuedCardTransactionsRequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |

### Response

**[?Operations\ListIssuedCardTransactionsResponse](../../Models/Operations/ListIssuedCardTransactionsResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |