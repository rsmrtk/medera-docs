# ADR-0016: branding through configuration

Status: accepted (2026-12-31).

## Options
- Fork the frontend and rebuild the image: full control, but every upstream update needs a merge, and we own the build.
- Configure the upstream image: OpenMRS 3 supports brand colours, an implementation name and logos in its configuration.

## Decision
Configuration. `deploy/base/app/branding` holds the logo, favicon, web manifest and `medera.json` with the colours (`#2c3e8c`, darker `#1c2960`, lighter `#3d52b0`; white text has a contrast of at least 6.9:1 on each). An init container, which already copies the static files, also updates the title, favicon, manifest and theme colour in `index.html`. It fails if a replacement does not apply, so an upstream change stops the rollout instead of shipping a half-branded page.

Pages rendered by the server itself (setup progress, database update, startup errors) ignore that configuration. `brand-server.sh`, run by the backend init container, copies their templates out of the war in the signed image, changes the name, logo and colours, and Tomcat serves the copies in front of the originals (`PreResources` in `context.xml`). It also fails when a replacement does not apply.

The logo is a medical cross made of the letter M and its mirror image.

## Cost
- Illustrations inside the application keep the OpenMRS colours.
- The login page keeps the "Built with OpenMRS" note, which credits the upstream project.
- URL paths, the database schema and API names still say `openmrs`.
