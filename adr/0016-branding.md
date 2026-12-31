# ADR-0016: branding through configuration

Status: accepted (2026-12-31).

## Options
- Fork the frontend and rebuild the image: full control, but every upstream update needs a merge, and we own the build.
- Configure the upstream image: OpenMRS 3 supports brand colours, an implementation name and logos in its configuration.

## Decision
Configuration. `deploy/base/app/branding` holds the logo, favicon, web manifest and `medera.json` with the colours (`#2c3e8c`, darker `#1c2960`, lighter `#3d52b0`; white text has a contrast of at least 6.9:1 on each). An init container, which already copies the static files, also updates the title, favicon, manifest and theme colour in `index.html`. It fails if a replacement does not apply, so an upstream change stops the rollout instead of shipping a half-branded page.

Pages rendered by the server itself (setup progress, database update, startup errors) ignore that configuration. `brand-server.sh`, run by the backend init container, copies their templates out of the war in the signed image, changes the name, logo and colours, and Tomcat serves the copies in front of the originals (`PreResources` in `context.xml`). It also fails when a replacement does not apply.

The logo is a medical cross made of the letter M and its mirror image.

The init containers also replace the name in interface texts, the teal of the illustrations, the built-in logo sprites and the images of the older administration pages (`legacyui`). Texts of those pages and the application name come from configuration that the `initializer` module loads. The identifier type "OpenMRS ID" becomes "Medera ID" in `app-seed.sh`, after the demo patients exist, because the generator finds it by its upstream name.

## Cost
- No screen credits OpenMRS any more; the README of the `medera` repository does.
- The rewrite adds about 20 seconds to a frontend pod start, and browsers revalidate scripts instead of caching them for a year.
- URL paths, the database schema, API names and code identifiers still say `openmrs`.
- Service colours in the appointment calendar and the chart palette stay as they are.
