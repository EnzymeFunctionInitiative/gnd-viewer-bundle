# gnd-viewer-bundle

**gnd-viewer-bundle** is a Symfony bundle providing the Genome Neighborhood Diagram (GND) viewer user interface (Twig templates, Stimulus controllers via Symfony AssetMapper, and backend reader/export services).

This bundle depends on [`efi-gnd-lib`](https://github.com/enzymefunctioninitiative/efi-gnd-lib), a PHP library providing low-level access to GND SQLite and MySQL databases.

## Operating Modes

The bundle supports two modes:

1. **Full viewer mode:** A dedicated viewer page (`@EfiGndViewer/viewer.html.twig`) with search, gene window controls, family/Swiss-Prot filtering, pagination, and SVG/Gene Graphics export.
2. **Single mode:** Individual GND diagrams embedded directly into existing application pages (either via Twig or dynamically inserted into the DOM via Stimulus), paired with `@EfiGndViewer/components/info_popup.html.twig` on the page for hover and click protein metadata popups.

## Requirements

* PHP `>= 8.2`
* Symfony `^7.0` with `symfony/asset-mapper`, `symfony/twig-bundle`, and `symfony/stimulus-bundle` (`^2.0`)
* Frontend dependencies (via AssetMapper / importmap):
  * `@hotwired/stimulus` (`^3.2`)
  * `bootstrap` (`^5.3`, CSS and JS)
  * `bootstrap-icons` (`^1.11`, `bi-*` icon font CSS)

> **Note on tooltips:** Templates include `data-controller="tooltip"` attributes alongside Bootstrap's `data-bs-toggle="tooltip"`. The bundle does not ship a `tooltip` Stimulus controller; if you want interactive tooltips, register your own `tooltip` controller in the consuming application.

## Installation

1. **Add the GitHub VCS repositories** to your consuming application's `composer.json` (the bundle and `efi-gnd-lib` are not published on Packagist, and `efi-gnd-lib` is currently required at `@dev`):

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/enzymefunctioninitiative/efi-gnd-lib"
        },
        {
            "type": "vcs",
            "url": "https://github.com/enzymefunctioninitiative/gnd-viewer-bundle"
        }
    ]
}
```

2. **Install the bundle** from the Symfony application root (if your app uses `"minimum-stability": "stable"`, require `enzymefunctioninitiative/efi-gnd-lib:@dev` explicitly or configure `"prefer-stable": true` with `"minimum-stability": "dev"`):

```bash
composer require enzymefunctioninitiative/gnd-viewer-bundle:@dev
```

3. **Register the bundle** in `config/bundles.php` (if Symfony Flex did not add it automatically):

```php
Efi\GndViewerBundle\EfiGndViewerBundle::class => ['all' => true],
```

4. **Enable the Stimulus controllers** in `assets/controllers.json` in the consuming application (Symfony Flex automatically populates all controllers with `"enabled": false` on `composer require` / `composer update` and preserves your `"enabled"` choices on subsequent updates):

For **single mode** (embedding individual GND diagrams into pages):

```json
{
    "controllers": {
        "@enzymefunctioninitiative/gnd-viewer-bundle": {
            "gnd_app": { "fetch": "eager", "enabled": false, "autoimport": { "@enzymefunctioninitiative/gnd-viewer-bundle/styles/gnd.css": true } },
            "gnd_single_gnd": { "fetch": "eager", "enabled": true, "autoimport": { "@enzymefunctioninitiative/gnd-viewer-bundle/styles/gnd.css": true } },
            "gnd_filter": { "fetch": "eager", "enabled": false },
            "gnd_gene_window": { "fetch": "eager", "enabled": false },
            "gnd_info_popup": { "fetch": "eager", "enabled": true },
            "gnd_search_form": { "fetch": "eager", "enabled": false },
            "gnd_svg_canvas": { "fetch": "eager", "enabled": false },
            "gnd_export_svg": { "fetch": "eager", "enabled": false }
        }
    }
}
```

For **full viewer mode** (set `"gnd_single_gnd"` to `"enabled": true` as well if the app also embeds single diagrams):

```json
{
    "controllers": {
        "@enzymefunctioninitiative/gnd-viewer-bundle": {
            "gnd_app": { "fetch": "eager", "enabled": true, "autoimport": { "@enzymefunctioninitiative/gnd-viewer-bundle/styles/gnd.css": true } },
            "gnd_single_gnd": { "fetch": "eager", "enabled": false, "autoimport": { "@enzymefunctioninitiative/gnd-viewer-bundle/styles/gnd.css": true } },
            "gnd_filter": { "fetch": "eager", "enabled": true },
            "gnd_gene_window": { "fetch": "eager", "enabled": true },
            "gnd_info_popup": { "fetch": "eager", "enabled": true },
            "gnd_search_form": { "fetch": "eager", "enabled": true },
            "gnd_svg_canvas": { "fetch": "eager", "enabled": true },
            "gnd_export_svg": { "fetch": "eager", "enabled": true }
        }
    }
}
```

> **Note:** The bundle's `assets/package.json` configures `@enzymefunctioninitiative/gnd-viewer-bundle/styles/gnd.css` as an `autoimport` for `gnd_app` and `gnd_single_gnd`.

5. **Verify importmap dependencies** in the consuming application (`importmap.php`) include `@hotwired/stimulus`, `bootstrap` (JS and CSS), and `bootstrap-icons/font/bootstrap-icons.min.css`, and run `php bin/console importmap:install` if needed.

---

## Single Mode Usage

### 1. Configure `single_gnd` and the PDO Service

Define a `PDO` service in `config/services.yaml` and reference its service ID in `config/packages/efi_gnd_viewer.yaml`:

```yaml
# config/services.yaml
services:
    App\Service\GndMySQL:
        class: PDO
        public: false
        arguments:
            - '%env(GND_DATABASE_DSN)%'
            - '%env(GND_DATABASE_USER)%'
            - '%env(GND_DATABASE_PASSWORD)%'
            - { !php/const PDO::ATTR_ERRMODE: !php/const PDO::ERRMODE_EXCEPTION }
```

```yaml
# config/packages/efi_gnd_viewer.yaml
efi_gnd_viewer:
    single_gnd:
        enabled: true
        driver: mysql # or sqlite
        pdo: App\Service\GndMySQL
```

Enabling `single_gnd` registers:
* `Efi\Gnd\Interface\SingleGndServiceInterface` (autowirable in your application services)
* `Efi\GndViewerBundle\Controller\SingleDiagramController`

### 2. Include the Info Popup on the Host Page

In single mode, `@EfiGndViewer/components/info_popup.html.twig` is included once in the host Twig template to provide hover and click metadata popups for any single GND diagrams rendered on that page:

```twig
{% include '@EfiGndViewer/components/info_popup.html.twig' with { 'show_metadata_button': false } %}
```

Available template variables for `info_popup.html.twig`:
* `show_metadata_button` (bool, default `true`): shows/hides the "View Sequence Metadata" and "Open UniProt Page" action buttons. Set to `false` when the host page already displays sequence metadata or links to UniProt.
* `metadata_url` (string, default `""`): base URL for the "View Sequence Metadata" button.
* `uniprot_url` (string, default `'https://www.uniprot.org/uniprotkb/<ID>/entry'`): URL template for the "Open UniProt Page" button.

### 3. Retrieve and Embed Diagram Data

Inject `Efi\Gnd\Interface\SingleGndServiceInterface` in your backend service or controller to fetch diagram data for a sequence ID:

```php
use Efi\Gnd\Interface\SingleGndServiceInterface;

public function __construct(
    private readonly SingleGndServiceInterface $gndService,
) {
}

public function getGnd(string $id): array
{
    $results = ['data' => [$this->gndService->getNeighborhoodData($id)]];

    return [
        'diagram_stats' => [],
        'diagram_json' => $results,
    ];
}
```

You can then embed the diagram in either of two ways:

* **Dynamic client-side rendering (AJAX / JS):** Return `diagram_json` and `diagram_stats` from an application API endpoint, and insert an `<svg>` element into the DOM with the `gnd_single_gnd` Stimulus controller and escaped JSON values:

```html
<svg width="100%"
     data-controller="enzymefunctioninitiative--gnd-viewer-bundle--gnd-single-gnd"
     data-enzymefunctioninitiative--gnd-viewer-bundle--gnd-single-gnd-data-value="<!-- escaped JSON of diagram_json -->"
     data-enzymefunctioninitiative--gnd-viewer-bundle--gnd-single-gnd-stats-value="<!-- escaped JSON of diagram_stats -->"
     style="min-height: 90px; display: block;"
></svg>
```

* **Server-side Twig rendering:** Render `@EfiGndViewer/single_gnd_fragment.html.twig` with `diagram_json` and `diagram_stats`, or route directly to `Efi\GndViewerBundle\Controller\SingleDiagramController::index` (`string $id`, `?int $windowSize`).

---

## Full Viewer Mode Usage

The bundle does not register routes for the full viewer automatically. Your consuming application provides the page route and the JSON/export API routes, backed by the bundle's services.

### 1. Creating a `GndViewerService`

Inject either public factory:

* `Efi\GndViewerBundle\Service\GndViewerSQLiteFactory::createViewerForFile(string $filePath): GndViewerInterface`
* `Efi\GndViewerBundle\Service\GndViewerMySQLFactory::create(\PDO $pdo): GndViewerInterface`

### 2. Implementing `QueryInterface`

`GndViewerService` reads query parameters through `Efi\GndViewerBundle\Dto\QueryInterface` (`getInt(string $queryKey): ?int`, `has(string $queryKey): bool`, `get(string $queryKey, mixed $default = null): string|int|float|bool|null`). Wrap Symfony's `$request->query` (`InputBag`) in a small adapter:

```php
use Efi\GndViewerBundle\Dto\QueryInterface;
use Symfony\Component\HttpFoundation\InputBag;

class GNDQueryInterface implements QueryInterface
{
    public function __construct(
        private readonly InputBag $requestQuery,
    ) {
    }

    public function get(string $key, mixed $default = null): string|int|float|bool|null
    {
        return $this->requestQuery->get($key, $default);
    }

    public function getInt(string $key): ?int
    {
        return $this->requestQuery->getInt($key);
    }

    public function has(string $key): bool
    {
        return $this->requestQuery->has($key);
    }
}
```

Recognized query parameters: `window`, `scale-factor`, `seq-ver`, `uniref-id`, `query`.

### 3. Building `params` and Rendering the Host Template

Build the template parameters via `GndViewerService::getViewerParameters($viewer, $query, $jobId, $jobKey, $appParams)` and pass them as `params` to your page template:

Required keys in `$appParams`:
* `batch_size` (int): number of sets per batch (e.g. `10`)
* `set_size` (int): number of diagrams per HTTP request (e.g. `20`)
* `gene_graphics_url` (string): POST endpoint for Gene Graphics TSV export (generate this URL with `id` and `key` already included, as the client posts directly to it without appending query parameters)
* `download_db_url` (string): URL for downloading the SQLite GND database (generated with `id` and `key`)
* `tutorial_url` (string): URL for the tutorial link in the sidebar

Optional keys in `$appParams` (default to `''` if omitted):
* `api_gnd_search_url` (string): GET endpoint for search metadata/extents (generated without `id`/`key`; the client appends them)
* `api_gnd_record_url` (string): GET endpoint for batch diagram retrieval (generated without `id`/`key`; the client appends them)
* `metadata_url` (string): base URL for sequence metadata links
* `gnt_home_url` (string): GNT home URL

`@EfiGndViewer/viewer.html.twig` is a page-body fragment (not a full HTML document). Your host Twig template renders the outer `<html>`, `<head>` (loading Stimulus, Bootstrap JS/CSS, and Bootstrap Icons CSS via your `importmap(...)` entrypoint), an optional site `<header>`, and includes the bundle template:

```twig
<!DOCTYPE html>
<html>
    <head>
        <title>Genome Neighborhood Diagrams</title>
        {{ importmap('gnd_app_styles') }}
    </head>
    <body>
        {% include('gnd/header.html.twig') with { params } %}
        {% include('@EfiGndViewer/viewer.html.twig') with { params } %}
    </body>
</html>
```

If your host `<header>` displays job metadata, `getViewerParameters()` provides `params.gnt_home`, `params.gnd_job_name`, `params.gnd_cooccurrence`, `params.gnd_nb_size`, `params.base_sequence_version`, `params.current_sequence_version`, and `params.uniref_id`. Including an element with `id="base-sequence-version"` allows `gnd_app` to update the displayed sequence-version label dynamically when switching UniRef versions.

### 4. Implementing the Backend API Endpoints

The Stimulus frontend calls three endpoints configured via `$appParams`:

1. **`api_gnd_search_url` (`GET`):**
   * Query parameters sent by the client: `id`, `key`, `window`, `query` or `uniref-id`, and optionally `seq-ver`.
   * Wrap `$request->query` in your `QueryInterface` adapter, call `$viewer->processGndSearch($query)`, and return the array as `JsonResponse`.
2. **`api_gnd_record_url` (`GET`):**
   * Query parameters sent by the client: `id`, `key`, `range` (comma-separated `start-end` pairs), `window`, optionally `scale-factor`, `query` or `uniref-id`, and optionally `seq-ver`.
   * Wrap `$request->query` in your `QueryInterface` adapter, call `$viewer->retrieveGndData($query, $range)`, and return the array as `JsonResponse`.
3. **`gene_graphics_url` (`POST`):**
   * Query parameters (`id`, `key`) come from the generated URL; the request body is JSON: `{ "window": int, "sequenceVersion": string, "ranges": [[start, end], ...] }`.
   * Bind the payload directly with `#[MapRequestPayload] GndRequestParams $params` (requires `symfony/serializer` in the consuming app) or construct `Efi\GndViewerBundle\Dto\GndRequestParams`, then stream `new Efi\GndViewerBundle\Service\GeneGraphicsExporter($viewer, $params)` (an `\IteratorAggregate`) as a TSV attachment (`Content-Disposition: attachment; filename="..."`).
