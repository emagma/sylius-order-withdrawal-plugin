# Upgrade guide

Breaking changes and the steps they need, newest first.

For the list of what changed in each release, see [CHANGELOG.md](CHANGELOG.md).

## Unreleased: Sylius 2.0 and 2.1 are no longer supported

The plugin now requires Sylius `~2.2.0 || ~2.3.0`. On Sylius 2.0 or 2.1, stay on plugin `2.1.x`,
or upgrade Sylius first: every 2.0.x and 2.1.x release is affected by open security advisories.

On Sylius 2.2 and later nothing changes, except that the template
`shop/footer/_withdrawal_request.html.twig` is gone. It was only rendered before Sylius 2.2. If
you override it under `templates/bundles/EmagmaSyliusOrderWithdrawalPlugin/`, delete the override,
and move any change to `shop/footer/_withdrawal_request_link.html.twig`. Hook configuration on
`sylius_shop.base.footer.content` for `emagma_withdrawal_request` no longer does anything; use
`sylius_shop.base.footer.content.menu.help_links`.


## Moving between Sylius lines

The Sylius 1 and Sylius 2 lines have separate branches and separate release series: `1.0.x-dev`
for Sylius `^1.14.0`, `main` for the whole Sylius 2 line — see
[Branching](CONTRIBUTING.md#branching). Upgrading your shop from Sylius 1.14 to 2.x means moving
from this plugin's `1.x` series to its `2.x` series in the same step.

The two lines are originally the same plugin, but only they may differ with time since effort and features will target latests Sylius versions.
