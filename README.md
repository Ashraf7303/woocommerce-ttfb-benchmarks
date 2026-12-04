# WooCommerce TTFB Benchmarks

Reproducible, cache-busted Time to First Byte (TTFB) measurements for WooCommerce origin servers—focused on uncached `/checkout/` and `/?wc-ajax=get_refreshed_fragments` paths where page caching does not apply.

## Why This Exists

Standard synthetic speed tests hit cached HTML pages (homepage / product pages behind Cloudflare or WP Rocket). Real WooCommerce revenue depends on **uncached dynamic PHP + MySQL execution** during cart updates and checkout.

## 5-Host TTFB Benchmark Summary

Measurements from FutureStack's Jan–Aug 2026 benchmark set (`data/ttfb-benchmarks.json`):

| Host | Plan | Category | Cache-Busted TTFB | Basis |
| :--- | :--- | :--- | :--- | :--- |
| **InterServer** | Standard Shared | Shared | **162 ms** | 50+ measurement runs, Jan–Aug 2026 |
| **Hostinger** | Premium Shared | Shared | **210 ms** | Independent standardized test |
| **SiteGround** | StartUp Shared | Shared | **263 ms** | Independent standardized test |
| **Bluehost** | Starter Shared | Shared | **499 ms** | Independent standardized test |
| **GoDaddy** | Shared | Shared | **719 ms** | Independent standardized test |

## Methodology

* **Protocol:** 3-sample averaged cache-busted HTTP `GET`.
* **Warm-up handling:** Sample 1 is discarded to eliminate cold DNS/TCP/TLS handshake variance; Samples 2 and 3 are averaged.
* **Caveats:** Measurements are point-in-time and network-dependent. They are directional research estimates, not SLA guarantees.

## Reproducible `curl` Diagnostic Commands

Test your own store's uncached `/checkout/` and cart-fragment endpoints directly from any terminal:

```bash
# 1. Test uncached /checkout/ TTFB (run 3x, discard sample 1, average samples 2-3)
for i in 1 2 3; do
  curl -s -o /dev/null -w "Sample $i - TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" \
    "https://yourstore.com/checkout/?nocache=$(date +%s)-$i"
done

# 2. Test uncached WooCommerce cart-fragments AJAX endpoint
for i in 1 2 3; do
  curl -s -o /dev/null -w "Sample $i - TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" \
    "https://yourstore.com/?wc-ajax=get_refreshed_fragments&nocache=$(date +%s)-$i"
done
```

## Tools & Full Research

* **Raw Benchmark JSON:** https://futurestk.online/data/ttfb-benchmarks.json
* **Interactive Revenue Leak Calculator:** https://futurestk.online/revenue-leak-detector.html?utm_source=github&utm_medium=referral&utm_campaign=dec2026_recovery
* **3-Year Hosting Renewal Math:** https://futurestk.online/hosting-renewal-prices.html?utm_source=github&utm_medium=referral&utm_campaign=dec2026_recovery
* **Full WooCommerce Performance Guides:** https://futurestk.online/blog/?utm_source=github&utm_medium=referral&utm_campaign=dec2026_recovery

## License

MIT
