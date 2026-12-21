---
'@initlabs/vibekit': patch
---

vestigePlugin(baseUrl) keeps a path in the base URL, so a Vestige v4-compatible
API served under a prefix (https://host/prefix) resolves to
https://host/prefix/assets/price instead of https://host/assets/price. Bare
hosts resolve as before. get_asset_price_history asks for candle volume in the
denominating asset (USDC) through volume_in_denominating_asset, so volumeUsd
is in USD on APIs that honour it, rather than in the asset's own units.
