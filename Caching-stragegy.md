## Caching for the UI project

### Asset files

* JS files
  * build.js (compiled application): URL hash (`build.js?v={hash}` with a long cache expire date)
  * dependencies: concatenate into a single file, then URL hash
* CSS
  * own CSS files: concatenate, then URL hash
  * CSS files of dependencies: concatenate, then URL hash
* i18n files for Angular: URL hash?
* Angular template cache file: URL hash?

### Pages filled on the client-side

Pages that request the data from the API on the client-side via XHR requests (e.g. the listing, edit pages).

Set `Last-Modified` or `ETAG` header depending on last Git ref?

### Pages filled on the server-side

Pages that request the data from the API on the server-side (e.g. the detail, history pages).

Set `ETAG` header retrieved from API.

## Caching for the API project