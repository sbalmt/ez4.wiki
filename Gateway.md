Use the `Http.Service` contract to declare how your API Gateway will be deployed.

### Declaration

```ts
export declare class MyApiService extends Http.Service {
  name: 'Display Name';

  routes: [];
}
```

### Properties

| Property  | Description                                           |
| --------- | ----------------------------------------------------- |
| name      | Display name for the service.                         |
| routes    | Tuple containing all route objects.                   |
| defaults  | Default values for all routes and the service itself. |
| cors      | CORS configuration.                                   |
| cache     | Cache CORS configuration.                             |
| variables | Variables associated to all route handlers.           |
| services  | Services injected to all route handlers.              |
