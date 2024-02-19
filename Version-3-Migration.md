## WP CLI Tools
The stubs for the `wp-cli/php-cli-tools` used to contain a patch version in the file name. This required updating the phpstan config every time a new patch version was available. Going forward the file will be set a minor version so patch version updates are received automatically.

```yaml
# Previous
scanFiles:
  - %rootDir%/../../lipemat/phpstan-wordpress/stubs/wp-cli/php-cli-tools-0.11.11.php

# New
scanFiles:
  - %rootDir%/../../lipemat/phpstan-wordpress/stubs/wp-cli/php-cli-tools-0.11.php
```