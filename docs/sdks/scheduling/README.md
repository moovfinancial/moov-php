# Scheduling

## Overview

### Available Operations

* [create](#create) - Describes the schedule to create or modify.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [list](#list) - Describes a list of schedules associated with an account. Append the `hydrate=accounts` query parameter to include partial account details in the response.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.
* [update](#update) - Describes the schedule to modify.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.
* [get](#get) - Describes a schedule associated with an account. Requires at least 1 occurrence or recurTransfer to be specified.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.
* [getOccurrence](#getoccurrence) - Gets a specific occurrence.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

## create

Describes the schedule to create or modify.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="createSchedule" method="post" path="/accounts/{accountID}/schedules" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;
use Moov\MoovPhp\Utils;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$upsertSchedule = new Components\UpsertSchedule(
    occurrences: [
        new Components\Occurrence(
            occurrenceID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            runOn: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
            runTransfer: new Components\CreateRunTransfer(
                amount: new Components\Amount(
                    currency: 'USD',
                    value: 1204,
                ),
                destination: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                source: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                description: 'sediment yahoo a rudely mmm massive helpful brr',
            ),
        ),
        new Components\Occurrence(
            occurrenceID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            runOn: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
            runTransfer: new Components\CreateRunTransfer(
                amount: new Components\Amount(
                    currency: 'USD',
                    value: 1204,
                ),
                destination: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                source: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                description: 'sediment yahoo a rudely mmm massive helpful brr',
            ),
        ),
    ],
    recur: new Components\Recur(
        recurrenceRule: '<value>',
        runTransfer: new Components\CreateRunTransfer(
            amount: new Components\Amount(
                currency: 'USD',
                value: 1204,
            ),
            salesTaxAmount: new Components\Amount(
                currency: 'USD',
                value: 1204,
            ),
            destination: new Components\SchedulePaymentMethod(
                paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                achDetails: new Components\AchDetails(
                    companyEntryDescription: 'Gym dues',
                    originatingCompanyName: 'Whole Body Fit',
                ),
                cardDetails: new Components\CardDetails(
                    dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                ),
            ),
            partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            source: new Components\SchedulePaymentMethod(
                paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                achDetails: new Components\AchDetails(
                    companyEntryDescription: 'Gym dues',
                    originatingCompanyName: 'Whole Body Fit',
                ),
                cardDetails: new Components\CardDetails(
                    dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                ),
            ),
            description: 'sediment yahoo a rudely mmm massive helpful brr',
            lineItems: new Components\CreateScheduledTransferLineItems(
                items: [],
            ),
        ),
        start: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
    ),
);

$response = $sdk->scheduling->create(
    accountID: '38fd6ae1-0e70-4162-9359-d64482d61854',
    upsertSchedule: $upsertSchedule

);

if ($response->scheduleResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | Account ID of the account that will run the transfer.                  |
| `upsertSchedule`                                                       | [Components\UpsertSchedule](../../Models/Components/UpsertSchedule.md) | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[?Operations\CreateScheduleResponse](../../Models/Operations/CreateScheduleResponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Errors\GenericError            | 400, 409                       | application/json               |
| Errors\ScheduleValidationError | 422                            | application/json               |
| Errors\APIException            | 4XX, 5XX                       | \*/\*                          |

## list

Describes a list of schedules associated with an account. Append the `hydrate=accounts` query parameter to include partial account details in the response.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="listSchedules" method="get" path="/accounts/{accountID}/schedules" -->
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



$response = $sdk->scheduling->list(
    accountID: 'b69f6366-984e-40f9-82a0-65335a43431d',
    skip: 60,
    count: 20

);

if ($response->scheduleListResponses !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 | Example                                                                                                     |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                 | *string*                                                                                                    | :heavy_check_mark:                                                                                          | N/A                                                                                                         |                                                                                                             |
| `skip`                                                                                                      | *?int*                                                                                                      | :heavy_minus_sign:                                                                                          | The number of entries to skip when paginating a large result set. When omitted, the server defaults to `0`. | 60                                                                                                          |
| `count`                                                                                                     | *?int*                                                                                                      | :heavy_minus_sign:                                                                                          | Maximum number of results to return per page. When omitted, the server defaults to `200`.                   | 20                                                                                                          |
| `hydrate`                                                                                                   | [?Operations\Hydrate](../../Models/Operations/Hydrate.md)                                                   | :heavy_minus_sign:                                                                                          | N/A                                                                                                         |                                                                                                             |

### Response

**[?Operations\ListSchedulesResponse](../../Models/Operations/ListSchedulesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## update

Describes the schedule to modify.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.write` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="updateSchedule" method="put" path="/accounts/{accountID}/schedules/{scheduleID}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Moov\MoovPhp;
use Moov\MoovPhp\Models\Components;
use Moov\MoovPhp\Utils;

$sdk = MoovPhp\Moov::builder()
    ->setSecurity(
        new Components\Security(
            username: '',
            password: '',
        )
    )
    ->build();

$upsertSchedule = new Components\UpsertSchedule(
    occurrences: [
        new Components\Occurrence(
            occurrenceID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            runOn: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
            runTransfer: new Components\CreateRunTransfer(
                amount: new Components\Amount(
                    currency: 'USD',
                    value: 1204,
                ),
                destination: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                source: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                description: 'er reasoning following veto oof fervently ha how till now',
            ),
        ),
        new Components\Occurrence(
            occurrenceID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            runOn: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
            runTransfer: new Components\CreateRunTransfer(
                amount: new Components\Amount(
                    currency: 'USD',
                    value: 1204,
                ),
                destination: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                source: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                description: 'er reasoning following veto oof fervently ha how till now',
            ),
        ),
        new Components\Occurrence(
            occurrenceID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            runOn: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
            runTransfer: new Components\CreateRunTransfer(
                amount: new Components\Amount(
                    currency: 'USD',
                    value: 1204,
                ),
                destination: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                source: new Components\SchedulePaymentMethod(
                    paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                    achDetails: new Components\AchDetails(
                        companyEntryDescription: 'Gym dues',
                        originatingCompanyName: 'Whole Body Fit',
                    ),
                    cardDetails: new Components\CardDetails(
                        dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                    ),
                ),
                description: 'er reasoning following veto oof fervently ha how till now',
            ),
        ),
    ],
    recur: new Components\Recur(
        recurrenceRule: '<value>',
        runTransfer: new Components\CreateRunTransfer(
            amount: new Components\Amount(
                currency: 'USD',
                value: 1204,
            ),
            salesTaxAmount: new Components\Amount(
                currency: 'USD',
                value: 1204,
            ),
            destination: new Components\SchedulePaymentMethod(
                paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                achDetails: new Components\AchDetails(
                    companyEntryDescription: 'Gym dues',
                    originatingCompanyName: 'Whole Body Fit',
                ),
                cardDetails: new Components\CardDetails(
                    dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                ),
            ),
            partnerAccountID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
            source: new Components\SchedulePaymentMethod(
                paymentMethodID: 'c520f1b9-0ba7-42f5-b977-248cdbe41c69',
                achDetails: new Components\AchDetails(
                    companyEntryDescription: 'Gym dues',
                    originatingCompanyName: 'Whole Body Fit',
                ),
                cardDetails: new Components\CardDetails(
                    dynamicDescriptor: 'WhlBdy *Yoga 11-12',
                ),
            ),
            description: 'er reasoning following veto oof fervently ha how till now',
            lineItems: new Components\CreateScheduledTransferLineItems(
                items: [
                    new Components\CreateScheduledTransferLineItem(
                        name: '<value>',
                        basePrice: new Components\AmountDecimal(
                            currency: 'USD',
                            valueDecimal: '12.987654321',
                        ),
                        quantity: 973458,
                        options: [
                            new Components\CreateScheduledTransferLineItemOption(
                                name: '<value>',
                                quantity: 221042,
                                priceModifier: new Components\AmountDecimal(
                                    currency: 'USD',
                                    valueDecimal: '12.987654321',
                                ),
                            ),
                        ],
                    ),
                ],
            ),
        ),
        start: Utils\Utils::parseDateTime('2009-11-10T23:00:00Z'),
    ),
);

$response = $sdk->scheduling->update(
    accountID: 'becca38e-c01f-4cfc-8f7c-187c7cf6a7a3',
    scheduleID: '1b29a8ad-60ee-4c90-90e7-fda62cd24154',
    upsertSchedule: $upsertSchedule

);

if ($response->scheduleResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `accountID`                                                            | *string*                                                               | :heavy_check_mark:                                                     | Account ID of the account that will run the transfer.                  |
| `scheduleID`                                                           | *string*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |
| `upsertSchedule`                                                       | [Components\UpsertSchedule](../../Models/Components/UpsertSchedule.md) | :heavy_check_mark:                                                     | N/A                                                                    |

### Response

**[?Operations\UpdateScheduleResponse](../../Models/Operations/UpdateScheduleResponse.md)**

### Errors

| Error Type                     | Status Code                    | Content Type                   |
| ------------------------------ | ------------------------------ | ------------------------------ |
| Errors\GenericError            | 400, 409                       | application/json               |
| Errors\ScheduleValidationError | 422                            | application/json               |
| Errors\APIException            | 4XX, 5XX                       | \*/\*                          |

## get

Describes a schedule associated with an account. Requires at least 1 occurrence or recurTransfer to be specified.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="getSchedules" method="get" path="/accounts/{accountID}/schedules/{scheduleID}" -->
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



$response = $sdk->scheduling->get(
    accountID: '31afd98b-eb55-41b3-8a4f-0ee8ea69e4e0',
    scheduleID: '55487e07-f3b7-44e8-b6f3-64fc85701c34'

);

if ($response->scheduleResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter          | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `accountID`        | *string*           | :heavy_check_mark: | N/A                |
| `scheduleID`       | *string*           | :heavy_check_mark: | N/A                |

### Response

**[?Operations\GetSchedulesResponse](../../Models/Operations/GetSchedulesResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |

## getOccurrence

Gets a specific occurrence.

To access this endpoint using an [access token](https://docs.moov.io/api/authentication/access-tokens/) 
you'll need to specify the `/accounts/{accountID}/transfers.read` scope.

### Example Usage

<!-- UsageSnippet language="php" operationID="getScheduledOccurrence" method="get" path="/accounts/{accountID}/schedules/{scheduleID}/occurrences/{occurrenceFilter}" -->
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



$response = $sdk->scheduling->getOccurrence(
    accountID: 'ea12b5d5-6249-4af2-ae48-6141a5251090',
    scheduleID: '289e94cd-66f1-4df5-999f-46d0f40b4ce9',
    occurrenceFilter: '<value>'

);

if ($response->occurrencesResponse !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                   | Type                                                                                                                                                                                                                                                                                        | Required                                                                                                                                                                                                                                                                                    | Description                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountID`                                                                                                                                                                                                                                                                                 | *string*                                                                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                                                                         |
| `scheduleID`                                                                                                                                                                                                                                                                                | *string*                                                                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                                                                          | N/A                                                                                                                                                                                                                                                                                         |
| `occurrenceFilter`                                                                                                                                                                                                                                                                          | *string*                                                                                                                                                                                                                                                                                    | :heavy_check_mark:                                                                                                                                                                                                                                                                          |   Allows the specification of additional filters beyond the string.<br/><br/>  Specifying a string returns the exact occurrence.<br/>  Specifying a RFC 3339 timestamp returns the latest occurrence at or before that timestamp.<br/>  Specifying `latest` returns the latest occurrence at or before now. |

### Response

**[?Operations\GetScheduledOccurrenceResponse](../../Models/Operations/GetScheduledOccurrenceResponse.md)**

### Errors

| Error Type          | Status Code         | Content Type        |
| ------------------- | ------------------- | ------------------- |
| Errors\APIException | 4XX, 5XX            | \*/\*               |