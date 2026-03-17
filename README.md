
# Getting Started with Reporting: Settlement Research API

## Introduction

API used to search and retrieve settled transactions. This API is used to search settled transactions and retrieve individual transaction details based on card types.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install wp-apimatic-sdk@1.0.1
```

For additional package details, see the [Npm page for the wp-apimatic-sdk@1.0.1 npm](https://www.npmjs.com/package/wp-apimatic-sdk/v/1.0.1).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| customHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/auth/custom-header-signature.md) | The credential object for customHeaderAuthentication |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, LogLevel } from 'wp-apimatic-sdk';

const client = new Client({
  customHeaderAuthenticationCredentials: {
    'Authorization': 'Authorization'
  },
  timeout: 0,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'wp-apimatic-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'wp-apimatic-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/environment-based-client-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`api_key (Custom Header Signature)`](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/auth/custom-header-signature.md)

## List of APIs

* [Settlement Errors](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/controllers/settlement-errors.md)
* [Settlement Daily Totals](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/controllers/settlement-daily-totals.md)
* [Settlement Batches](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/controllers/settlement-batches.md)
* [Transaction Type](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/controllers/transaction-type.md)
* [Transaction Status](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/controllers/transaction-status.md)
* [Settlements](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/controllers/settlements.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/wp-js-sdk/tree/1.0.1/doc/api-error.md)

