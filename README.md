# Swirl

Swirl is a small MVC web framework for Ube targeting WASI 0.2 components. It
provides HTTP/1.1 parsing and serialization, a generic router, middleware, model
validation, HTML views, controller helpers, an application dispatcher, a test
kit, and a Todo MVC example.

## Layout

```
_swirl/
  http/          Request/Response types, methods, codec helpers
  router/        Handler/Middleware traits, Context, generic Route[H]
  middleware/    Logger, CORS, security headers, bearer auth
  model/         Validation errors and rules
  view/          Template rendering and HTML escaping (package `views`)
  controller/    JSON/HTML response helpers and parameter parsing
  app/           Generic App[H, M] dispatcher and stdio HTTP loop
  testkit/       In-process request helpers
  json/          Vendored JSON implementation used by the framework
  examples/todo_mvc/
  swirl.ube
  ube.mod
```

## Quick start

```ube
let mut web = app::new[TodoController, AppMiddleware]()
web.use_middleware(AppMiddleware.Security(middleware::security_headers()))
web.get("/", TodoController{ action: TodoAction.HtmlIndex, items: seed_todos() })
let res = testkit::request[TodoController, AppMiddleware](mut web, http::Method.Get, "/", "")
```

Run from the repository root:

```sh
./bin/ube check _swirl/http
./bin/ube test _swirl/router
./bin/ube test _swirl/view
./bin/ube test _swirl/examples/todo_mvc
./bin/ube run _swirl/examples/todo_mvc
```

## Compiler adaptations

The current Ube compiler has a few limitations that shaped the API:

- `view` is reserved, so the view package is named `views`; its directory remains `view/`.
- Trait objects cannot be stored in slices or struct fields, so `Route`, `App`,
  `match_route`, and the test-kit helpers are generic over `H`/`M`.
- The example composes heterogeneous middleware in an `AppMiddleware` tagged
  enum and implements the middleware methods by delegation.
- Host console writes inside middleware hooks currently trip a Wasm codegen bug,
  so `Logger.after` does not print. Use `Logger.line(ctx, res)` to format a log
  entry and emit it outside the dispatch stack.
- The standard JSON package fails type checking under the current compiler, so a
  corrected copy is vendored under `_swirl/json`.

## Notes

Ube evaluates every operand of `&&` eagerly, so indexed reads must be guarded by
a separate `if` rather than combined with the length check in one expression.
This is handled in the template renderer and router pattern matcher.
