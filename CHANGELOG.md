# @cronn/playwright-utils

## 1.0.1

### Patch Changes

- 3e0d11a: Fix `during` removing the interception before requests sent asynchronously by the action (e.g. on blur or after a debounce) were intercepted. `during` now waits until the interception has handled a matching request and rejects if none arrives within the `expect` timeout.

## 1.0.0

### Major Changes

- c3f9de3: Release version 1.0.0, the first stable release of `@cronn/playwright-utils`. From now on, breaking changes to the public API follow semantic versioning and will only ship in major releases.

## 0.11.1

### Patch Changes

- c3fe635: Fix `createFetchAdapter` throwing for responses with status `204`, `205` or `304`

## 0.11.0

### Minor Changes

- ae1d9d4: Recommend `Content-Security-Policy: frame-ancestors 'none'` for API responses in `responseHeadersReport`

## 0.10.1

### Patch Changes

- 22048ce: Rename `responseHeaderReport` to `responseHeadersReport`

## 0.10.0

### Minor Changes

- 892aa3c: Add `responseHeaderReport` to evaluate response headers against recommended security headers for HTML documents or API responses and render the result as a Markdown report for file snapshots.

## 0.9.0

### Minor Changes

- 1679dbb: Add `cspReport` to evaluate a `Content-Security-Policy` header against recommended directives and render the result as a Markdown report for file snapshots.

  Add `getCspHeader` to extract the `Content-Security-Policy` header from a page response, falling back to an empty string.

## 0.8.0

### Minor Changes

- 0f25119: Add `formFiller` to declaratively fill forms in page objects.
- 9113974: Add `extendLocator` to extend a `Locator` with custom properties and functions while retaining the `Locator` API.

## 0.7.0

### Minor Changes

- 6a7aef3: Add `CspCaptor` to collect a page's Content Security Policy violations, along with `cspFixtures` to report them automatically for every test.

## 0.6.0

### Minor Changes

- 90c35ec: Add `roleLocators` to create named locator helpers for every ARIA role with configurable default options.

## 0.5.0

### Minor Changes

- 1f406c3: Add `clearMessages` to `ConsoleCaptor` to remove all captured messages

## 0.4.0

### Minor Changes

- 52c25d7: Add `ConsoleCaptor` to collect the console messages of a page

### Patch Changes

- a1b1bbb: Suspended routes will now fallback to other previously registered routes when they are released.
- 5ff54be: Use version range for `package-directory` dependency

## 0.3.0

### Minor Changes

- f7c4e82: Add RouteInterceptor#waitForRequest and waitForResponse

## 0.2.0

### Minor Changes

- 4bc4055: Add features to intercept network requests for the duration of a callback

## 0.1.0

### Minor Changes

- f4eabb0: Rename `fetchAdapter` to `createFetchAdapter`
- f652438: Add `isCI` flag
- f652438: Add `resolveFromPackageRoot` function

## 0.0.1

### Patch Changes

- 63fd920: Initial release
