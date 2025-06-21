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

| Property              | Description                                    |
| --------------------- | ---------------------------------------------- |
| name                  | Display name for the service.                  |
| [routes](#routes)     | Tuple containing all routes objects.           |
| [defaults](#defaults) | Default values for all routes and the service. |
| [cors](#cors)         | CORS configuration.                            |
| [cache](#cache)       | Cache configuration.                           |
| variables             | Variables for all route handlers.              |
| services              | Services for all route handlers.               |

## Routes

Routes are how endpoints are made available in the gateway to be called using HTTP requests. A route can be declared following a regular type or the `Http.Route` contract, and there's no difference between them.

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

| Property   | Description                                            |
| ---------- | ------------------------------------------------------ |
| path       | Route path following the format `HTTP-VERB /path`.     |
| handler    | Function invoked to handle route requests.             |
| authorizer | Function invoked to authorize route requests.          |
| listener   | Function invoked for the route life-cycle events.      |
| timeout    | Maximum execution time for the API and lambda handler. |
| memory     | Maximum memory allocated for the lambda.               |
| variables  | Variables associated with the route.                   |
| httpErrors | Map of status codes for known exceptions.              |
| cors       | A flag indicating the route is allowed on CORS.        |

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

| Property     | Description                                                 |
| ------------ | ----------------------------------------------------------- |
| listener     | Default function invoked for route life-cycle events.       |
| timeout      | Default maximum execution time for the API and the lambdas. |
| memory       | Default maximum memory allocated for the lambdas.           |
| httpErrors   | Default map of status codes for known exceptions.           |
| logRetention | Default number of days for log retention.                   |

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

| Property         | Description                                                      |
| ---------------- | ---------------------------------------------------------------- |
| allowOrigins     | List of allowed origins.                                         |
| allowMethods     | List of allowed methods (HTTP Verbs).                            |
| allowCredentials | Determines whether or not requests can be made with credentials. |
| allowHeaders     | List of allowed headers.                                         |
| exposeHeaders    | List of exposed headers.                                         |
| maxAge           | Determines how long the preflight result can be cached.          |

## Cache

Use this top-level property to specify how the authorization cache will behave in the service. For a more well-structured caching behavior, consider using the Distribution service in front of your API.

```ts
import type { Http } from '@ez4/gateway';

export declare class MyApiService extends Http.Service {
  // Cache configuration.
  cache: {
    authorizerTTL: 10; // Don't invoke the authorization lambda 
                       // in subsequent requests for the same "user" 
                       // for 10 seconds.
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

| Property      | Description                                   |
| ------------- | --------------------------------------------- |
| authorizerTTL | TTL (in seconds) for the authorization cache. |
