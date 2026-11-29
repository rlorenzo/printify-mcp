# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-11-28

### Changed
- `create_order` requires `confirm: true`: a shop with automatic order
  approval sends the order to production and charges the account by itself.
- A `PRINTIFY_SHOP_ID` the API key cannot access no longer falls back to the
  first shop; no shop is selected until it is fixed or `switch_shop` is used.
- Explicit `width`/`height` are sent to Flux 1.1 Pro as a custom aspect ratio
  and rejected for Flux 1.1 Pro Ultra, which does not accept them.
- Image uploads no longer need a selected shop.

### Fixed
- The Docker image installs Sharp's native binary, and the Compose service
  no longer allocates a TTY that mixed logs into the MCP stream.
- Product and catalog ids are validated before they reach a request path.
- `publish_product` sends its publish flags when `publishDetails` is omitted.
- Flat-map `update_product` keeps print-area backgrounds and stays on one
  shop when `switch_shop` runs mid-update.
- `generate_image` no longer truncates a file before confirming it is inside
  `ALLOWED_FILE_DIR`, and a named pipe as an upload path no longer hangs the
  server.
- `ReplicateClient.generateImage` honours its `modelId` argument and the
  stored `outputFormat` default.
- On Linux, confined files are opened directory by directory without
  following symlinks, so a directory swapped mid-open cannot redirect a read
  or write outside `ALLOWED_FILE_DIR`.

## [0.2.0] - 2026-09-28

### Added
- `set_publish_succeeded`, `set_publish_failed` and `notify_unpublished`
  report publishing results for custom (API) sales channels, so products do
  not stay locked as "publishing".
- `list_uploads`, `get_upload` and `archive_upload` find, inspect and archive
  images in the account's upload library.
- `list_orders` and `get_order` read the current shop's orders. Lists leave
  out street addresses and contact details; `get_order` returns them for one
  order.
- `calculate_order_shipping` quotes shipping per method for prospective
  items and a destination, without placing an order.
- `create_order` creates an order on hold; `send_order_to_production`
  (which requires `confirm: true`, since it charges the account) prints it,
  and `cancel_order` cancels one that is on hold or awaiting payment.
- An `orders` topic for `how_to_use`.
- `list_all_print_providers` and `get_print_provider` browse the catalog's
  print providers directly, not only through a blueprint.
- `get_shipping` reports a blueprint's shipping costs and handling time from a
  provider, optionally for one country.
- `get_variants` takes `showOutOfStock` to include variants the API hides
  because they are out of stock.

### Fixed
- Defaults changed with `set_default` for `outputFormat`, `safetyTolerance`,
  `numInferenceSteps`, `guidanceScale` and `negativePrompt` are now applied;
  schema-level defaults previously overrode them on every generation.

### Changed
- Condensed the README and the `how_to_use` guides; removed the outdated
  `docs/*.ts.md` pages.
- Internal cleanup: shared service/tool wrappers, fewer duplicate logs, and the
  Replicate client is ready before Printify finishes connecting.

## [0.1.1] - 2025-05-15

### Fixed
- Fixed documentation files not being included in the npm package
- Added build step to copy documentation files to the dist directory

## [0.1.0] - 2025-05-15

### Added
- Enhanced defaults management system with `set_default` and `get_defaults` tools
- Support for setting and using aspect ratio in image generation
- Improved response formatting to show actual parameters used for generation

### Fixed
- Fixed bug where aspect ratio settings weren't properly applied
- Fixed conflict between width/height and aspect ratio parameters
- Improved handling of default parameters in image generation

## [0.0.1] - 2025-05-01

### Added
- Initial release of the Printify MCP server
- Comprehensive integration with Printify API using the official SDK
- Shop management tools (list shops, switch shops, get status)
- Product management tools (create, list, update, delete, publish)
- Blueprint and variant management tools
- Image upload and management
- AI image generation using Replicate's Flux 1.1 Pro model
- Combined workflow for generating and uploading images
- Detailed documentation and examples
