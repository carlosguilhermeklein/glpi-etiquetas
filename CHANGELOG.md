# Changelog

## 1.2.2

Content Security Policy readiness (LOW finding of the catalogue review, #1).

- No inline event handlers: the template selector of the review page and the delete
  confirmation of the template form use listeners bound in the plugin scripts. The
  confirmation is the plugin's own, so it also works on GLPI releases without `data-glpi-confirm`.
- The plugin declares `csp_compliant`.
- Template add/update keeps only an explicit list of GLPI flags (`_add`, `_update`,
  `_no_history`, `_no_message`, `_no_message_link`) instead of every `_` key.

## 1.2.1

Security fix (stored XSS reported in the pre-publication review of the GLPI plugin catalogue).

- Template text lines are never taken as-is from the request: they are rebuilt from the form
  fields, and lines whose field is not in the allowed list are dropped when saving and when reading.
- The field name is escaped in the input names of the review page.
- Template add/update only accepts the template settings; the logo file name is set only by the
  upload and the dates are managed by GLPI.
- Uploaded logos are limited to 2000 x 2000 pixels and 2 MB.
- The help of `plugins:etiquetas:generate-pdf` states that it runs without rights checks.

## 1.2.0

First public release.

- English source strings with Brazilian Portuguese translation.
- Generic default template (entity name, inventory number, description and user; QR code with the asset link).
- Template data uses English keys; installations of 1.1 are migrated automatically.
- Uninstall also removes the uploaded logos.
- Command line renamed to `plugins:etiquetas:generate-pdf`.

## 1.1.0

- Label templates: size, columns, margins, resolution, QR code or Code 128 barcode,
  logo upload and configurable text lines.
- Template selection on the review page.

## 1.0.0

- *Print labels* massive action, review page and PDF for 50 x 20 mm rolls with 2 labels per row.
