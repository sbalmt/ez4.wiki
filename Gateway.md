## Installation

```sh
npm i @ez4/gateway -D
```

## Service

Use the `Http.Service` contract to declare how the gateway service will be deployed.

```ts
import type { Http } from '@ez4/gateway';

export declare class MyApiService extends Http.Service {
  name: 'My API';

  routes: [];

  // Other properties...
}
```

### Service properties

| Property                | Type   | Description                                    |
| ----------------------- | ------ | ---------------------------------------------- |
| name                    | string | Display name for the service.                  |
| [routes](#routes)       | tuple  | List containing all routes objects.            |
| [defaults](#defaults)   | object | Default values for all routes and the service. |
| [cors](#cors)           | object | CORS configuration.                            |
| [cache](#cache)         | object | Cache configuration.                           |
| [variables](#variables) | object | Variables for all route handlers.              |
| [services](#services)   | object | Services for all route handlers.               |

## Routes

Use this top-level property to specify how endpoints are made available in the gateway to be called using HTTP requests. A route can be declared following a regular type or the `Http.Route` contract, and there's no difference between them.

```ts
import type { Http } from '@ez4/gateway';

// Route using a contract type.
declare class MyApiRoute implements Http.Route {
  path: 'GET /my-route';
  handler: typeof myHandlerFunction;
}

// Route using a regular type.
type MyApiRoute2 = {
  path: 'GET /my-route-2';
  handler: typeof myHandlerFunction2;
};

export declare class MyApiService extends Http.Service {
  routes: [
    MyApiRoute,
    MyApiRoute2,
    // Route using a regular inline type.
    {
      path: 'GET /my-route-3';
      handler: typeof myHandlerFunction3;
    },
  ];
}
```

### Route properties

| Property     | Type     | Description                                            |
| ------------ | -------- | ------------------------------------------------------ |
| path         | string   | Route path following the format `HTTP-VERB /path`.     |
| handler      | function | Function invoked to handle route requests.             |
| authorizer   | function | Function invoked to authorize route requests.          |
| logRetention | integer  | Number of days for log retention.                      |
| httpErrors   | map      | Map of status codes for known exceptions.              |
| listener     | function | Function invoked for the route life-cycle events.      |
| timeout      | integer  | Maximum execution time for the API and lambda handler. |
| memory       | integer  | Maximum memory allocated for the lambda.               |
| variables    | object   | Variables associated with the route.                   |
| cors         | boolean  | A flag indicating the route is allowed on CORS.        |

## Defaults

Use this top-level property to specify all the default configurations to be used across the service and routes.

```ts
import type { Http } from '@ez4/gateway';

export declare class MyApiService extends Http.Service {
  // Default lambda configuration.
  defaults: {
    timeout: 90;
    memory: 256;
  };

  routes: [
    {
      path: 'GET /my-route';
      handler: typeof myHandlerFunction;
      timeout: 15; // Overwrite default timeout.
    },
  ];
}
```

### Defaults properties

| Property     | Type     | Description                                                 |
| ------------ | -------- | ----------------------------------------------------------- |
| httpErrors   | map      | Default map of status codes for known exceptions.           |
| logRetention | integer  | Default number of days for log retention.                   |
| listener     | function | Default function invoked for route life-cycle events.       |
| timeout      | integer  | Default maximum execution time for the API and the lambdas. |
| memory       | integer  | Default maximum memory allocated for the lambdas.           |

## CORS

Use this top-level property to specify how the cross-origin resource sharing (CORS) will behave in the service.

```ts
import type { Http } from '@ez4/gateway';

export declare class MyApiService extends Http.Service {
  // CORS configuration.
  cors: {
    allowOrigins: ['http://localhost'];
    allowMethods: ['POST'];
  };

  routes: [
    {
      path: 'GET /my-route';
      handler: typeof myHandlerFunction;
      cors: true; // Allow 'GET' method in the CORS.
    },
  ];
}
```

### CORS properties

| Property         | Type    | Description                                             |
| ---------------- | ------- | ------------------------------------------------------- |
| maxAge           | integer | Determines how long the preflight result can be cached. |
| allowCredentials | boolean | Determines requests can be made with credentials.       |
| allowMethods     | tuple   | List of allowed methods (HTTP Verbs).                   |
| allowOrigins     | tuple   | List of allowed origins.                                |
| allowHeaders     | tuple   | List of allowed headers.                                |
| exposeHeaders    | tuple   | List of exposed headers.                                |

## Cache

Use this top-level property to specify how the authorization cache will behave in the service. For a more well-structured caching behavior, consider using the Distribution service in front of the API.

```ts
import type { Http } from '@ez4/gateway';

export declare class MyApiService extends Http.Service {
  // Cache configuration.
  cache: {
    // Don't invoke the authorization lambda in subsequent requests
    // for the same "user" for 10 seconds.
    authorizerTTL: 10;
  };

  routes: [
    {
      path: 'GET /my-route';
      authorizer: typeof authWithApiKey;
      handler: typeof myHandlerFunction;
    },
  ];
}
```

### Cache properties

| Property      | Type    | Description                                   |
| ------------- | ------- | --------------------------------------------- |
| authorizerTTL | integer | TTL (in seconds) for the authorization cache. |

## Variables

Use this top-level property to specify all the environment variables shared across the service route handlers and the service route authorizers.

```ts
import type { Environment } from '@ez4/common';
import type { Http } from '@ez4/gateway';

export declare class MyApiService extends Http.Service {
  routes: [];

  variables: {
    STATIC_VALUE: 'static value...';
    ENVIRONMENT_VALUE: Environment.Variable<'ENV_VAR_NAME'>;
  };
}
```

## Services

Use this top-level property to specify the service consumers shared across the service route handlers.

```ts
import type { Environment } from '@ez4/common';
import type { Http } from '@ez4/gateway';

import type { AnotherService } './another-service.ts'

export declare class MyApiService extends Http.Service {
  routes: [];

  services: {
    anotherService: Environment.Service<AnotherService>;
  };
}
```

> `AnotherService` is the consumer client from another resource provisioned with **EZ4**.
