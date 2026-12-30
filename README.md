# Infrangible Hyvä Icons

Adds SVG icons in outline and solid style that Hyvä does not have, for the Infrangible Hyvä modules and for own
templates.

## How it works

- `Infrangible\HyvaIcons\ViewModel\OutlineIcons` and `Infrangible\HyvaIcons\ViewModel\SolidIcons` render the icons in
  templates:

```php
$icons = $viewModels->require(\Infrangible\HyvaIcons\ViewModel\OutlineIcons::class);

echo $icons->adjustmentsHorizontalHtml('', 24, 24, ['aria-hidden' => 'true']);
```

- In CMS content, the icon directive of Hyvä takes the prefixes `infrangible-outline` and `infrangible-solid`, for
  example `{{icon "infrangible-outline/adjustments-horizontal" width=24 height=24}}`.

Icons: `adjustments-horizontal`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer

## Installation

```bash
composer require infrangible/m2-hyva-icons
bin/magento module:enable Infrangible_HyvaIcons
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

## License

Infrangible Hyvä Icons is licensed under the MIT License - see the LICENSE file for details.
