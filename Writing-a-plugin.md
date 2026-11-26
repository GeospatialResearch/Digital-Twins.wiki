An EDDIE plugin is a Python package that adds a domain (flood modelling, sea ice, pollutant runoff, ...) to the EDDIE core.
The core finds every installed plugin at start-up and loads what it contributes.

## Packaging

* Name the distribution `eddie-<name>` and the import package `eddie_<name>` (convention only: EDDIE finds plugins through the entry point below, not the name). Package names must be unique, so two plugins can be installed together.
* The plugin is pip-installed next to EDDIE (`pip install -e .` in development). Never import through `src.`: import `eddie.` for the core and your own package for the plugin.
* Declare the plugin in its `pyproject.toml`:
    ```toml
    [project.entry-points."eddie.plugins"]
    otakaro = "eddie_otakaro"
    ```
    The value is the plugin's top-level package, not a submodule and not `module:attr`.
    If two entry points use the same name for different packages, EDDIE refuses to start.

**Deprecated:** finding plugins by their `eddie_` name prefix. Packages named `eddie_*` without an entry point are still
found for one release, with a warning; after that only the entry point counts. The `eddie_<name>` naming convention itself stays.

## What the core owns

* The Flask app (`eddie.app:app`) and the Celery app (`eddie.tasks:app`). A plugin never creates its own.
* The single PyWPS `Service`, mounted at `/wps`. A plugin never creates its own `Service` and never defines a `/wps` route.
* CORS, for `/wps` and every route, set by the deployment's `EDDIE_CORS_ORIGINS`. A plugin never calls `CORS()`.
* The `/api` prefix. In production the backend sits behind `/api`, so write routes without it (`/my-route`).

## Optional contributions

These are the pieces a plugin can give the core. **Optional** means each plugin provides only the ones it needs: a
plugin with no web endpoints has no `blueprint`, a plugin with no background jobs has no `tasks`. At start-up the core
uses whatever a plugin provides and skips the rest.

| You provide | What it is | What the core does with it | 
|---|---|---|
| `blueprint` | The plugin's own web endpoints (URLs), grouped in a Flask `Blueprint`. | Adds them to the core web app, next to the core's own endpoints. | 
| `tasks` | The plugin's background jobs (long-running work such as a model run), written as Celery tasks. | Loads them into the core worker, so the worker can run them. | 
| `processes` | A list of `pywps.Process` instances, one per WPS process the plugin exposes. | Collects every plugin's `processes` into one PyWPS `Service` at `/wps`. See [WPS processes](#wps-processes) below. | 
| `catalog()` | A function returning a list of Terria catalog groups. | Adds them to `/terria-catalog.json` before the GeoServer workspace groups. See [Terria catalog](#terria-catalog) below. |

## WPS processes

* Write each process as a normal `pywps.Process`, identified the way you'd identify it within your own plugin (e.g. `medusa`), and list the instances in a `processes` list in your plugin's `processes.py`. The core imports it only when it builds the `Service`.
* **Do not namespace the identifier yourself.** The core renames every process to `<plugin>.<identifier>` (e.g. `otakaro.medusa`) when it builds the shared `Service`, using the same short name as your entry point. This namespaced string is also what's used as the cache `process_id`, so it's the one you'll see in logs and cache entries, not the bare name you wrote.
* Core refuses to start if two plugins would end up with the same namespaced identifier (it shouldn't happen unless a plugin's entry point name collides with another's).
* The WPS service speaks **WPS 1.0.0**
* `pywps.cfg` is shared: the core ships it and fills in the backend's address at start-up. Plugins don't ship their own.

### Opting into spatial containment caching

If your process's results for a larger query area can be reused to answer a smaller, spatially-contained query (see `eddie.digitaltwin.caching.cache_common`), set `supports_spatial_containment = True` on your `Process` instance:

```python
my_process = MyProcess(...)
my_process.supports_spatial_containment = True
```

The core reads this flag while building the shared service and registers the process's namespaced `process_id` with the cache layer. You don't need to touch any core/global registry yourself — the opt-in lives on the process, next to the process's own logic.

## Terria catalog

Define `catalog()` in the plugin's `__init__.py` or in its own `catalog.py` file.

```python
def catalog() -> list[dict]:
    return [{"type": "group", "name": "Otakaro", "members": [
        {"type": "wms", "name": "OpenStreetMap", "url": "https://ows.terrestris.de/osm/service", "layers": "OSM-WMS"},
    ]}]
```

* It runs on every request to `/terria-catalog.json`, so keep it fast. The JSON is served as-is, so build URLs in Python from `EnvVariable.EDDIE_PUBLIC_URL` (`<url>/api`, `<url>/geoserver`), or `BACKEND_HOST:BACKEND_PORT` when it is empty.
* If `catalog()` raises an error, the whole catalog request fails.
* Plugin groups are always shown, above the GeoServer groups. `EDDIE_AUTOSERVE_CATALOG` only affects the GeoServer groups.
* Proxy domains go in the deployment's `TERRIA_ALLOW_PROXY_FOR` (comma-separated). The home camera and basemaps go in the deployment's `terriajs/catalog.json`.

## Running a twin on a public web address

Set `EDDIE_PUBLIC_URL=https://twin.example.org` in `.env` (map at `/`, backend at `/api`, GeoServer at `/geoserver`).
If the map runs on another address, such as `http://localhost:3001` in development, list it in `EDDIE_CORS_ORIGINS`.
