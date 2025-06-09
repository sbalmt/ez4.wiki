# Gateway

## Service

Use the `Http.Service` contract to declare how your API Gateway service will be deployed.

```ts
export declare class MyApiService extends Http.Service {
  name: 'Display Name';

  routes: [];
}
```

### Service Properties

| Property  | Description                                    |
| --------- | ---------------------------------------------- |
| name      | Display name for the service.                  |
| routes    | Tuple containing all route objects.            |
| defaults  | Default values for all routes and the service. |
| cors      | CORS configuration.                            |
| cache     | Cache configuration.                           |
| variables | Variables for all route handlers.              |
| services  | Services for all route handlers.               |

## Routes

A route can be declared following a regular type or the contract `Http.Route`, and there's no difference between them.

```ts
declare class MyApiRoute implements Http.Route {
  path: 'GET /my-route';

  handler: typeof myHandlerFunction;
}

export declare class MyApiService extends Http.Service {
  name: 'Display Name';

  routes: [
    MyApiRoute,
    {
      path: 'GET /my-route-2';
      handler: typeof myHandlerFunction2;
    },
  ];
}
```

### Route Properties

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
| cors       | A flag indicating this route is allowed on CORS.       |

### Installation

```sh
npm i @ez4/gateway -D
```
