# SG Theme (`sg_theme`)

Custom Drupal 11 theme for https://drupal.sheldongeorge.me, generated from Drupal core's
Starterkit (`starterkit_theme:11.4.14`).

## How it gets onto the site

The site's Docker image (Coolify, Docker Compose `dockerfile_inline`) pulls this repository at
build time:

```dockerfile
ADD https://github.com/blade911/drupal-sg-theme.git#main web/themes/custom/sg_theme
```

So the workflow is:

1. Edit and commit here, then `git push`.
2. In Coolify, **Restart** the Drupal service: the image is rebuilt and picks up the latest `main`.
3. In the drupal container: `drush cr`.

Never upload or edit theme files on the server: they live in the image and are replaced on every build.

## Layout

- `sg_theme.info.yml` â€“ theme definition, libraries, regions (defaults until overridden)
- `sg_theme.libraries.yml` â€“ CSS/JS
- `templates/` â€“ Twig templates (copy from core and edit; turn on Twig debugging under
  *Configuration â†’ Development settings* to see which template renders what)
- `css/`, `images/`, `logo.svg`, `screenshot.png`

## Useful commands (drupal container)

```
drush theme:enable sg_theme
drush config:set system.theme default sg_theme -y
drush cr
```
