## Caching for the UI project

### Asset files

* JS files
  * build.js (compiled application): URL hash (`build.js?v={hash}` with a long cache expire date set in the header)
  * dependencies: concatenate into a single file, then URL hash
* CSS
  * own CSS files: concatenate, then URL hash
  * CSS files of dependencies: concatenate, then URL hash
* i18n files for Angular: URL hash?
* Angular template cache file: URL hash?

### Pages filled on the client-side

Pages that request the data from the API on the client-side via XHR requests (e.g. the listing, edit pages).

* Set `Last-Modified` or `ETAG` header depending on last Git ref?
* Use [dogpile.cache](http://dogpilecache.readthedocs.io/en/latest/) to cache rendered pages.

### Pages filled on the server-side

Pages that request the data from the API on the server-side (e.g. the detail, history pages).

* Set `ETAG` header retrieved from API.
* Use dogpile.cache to cache rendered pages.

## Caching for the API project

### Services that return single documents

For example `/waypoints/123` returns a single waypoint (though data from other documents is included in the response, e.g. of associated documents).

* Set `ETAG` header which reflects the state/version of the document and all associated documents. The difficulty is to know the version of the documents, because the version of associated documents must also be taken into account.
* Use dogpile.cache to cache the response of the service.

### Services that return a list of documents

Services like the search or advanced search return a list of documents. It does not make sense to cache the whole list at is, because with filter parameters like the bbox or search terms there will be not many cache hits. But caching the individual documents contained in a result list makes sense. E.g. for the advanced search: The search request to ElasticSearch returns a list of document ids that should be included in the response. Now, each document is either retrieved from a cache or retrieved from the database (and then put into the cache).

* Set `no-cache` as header?
* Use dogpile.cache to cache individual documents. The list of documents is not cached though.