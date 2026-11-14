# BENCHMARK METHODOLOGY & MEASUREMENT SPECIFICATION

**Author:** FutureStack Performance Lab (`futurestk.online`)  
**Specification Version:** v2.1 (2026-11)  
**Live Tool:** [FutureStack Revenue Leak Detector](https://futurestk.online/revenue-leak-detector.html?src=github-methodology)

---

## 1. What is Time to First Byte (TTFB)?

Time to First Byte (TTFB) is the duration between the client sending an HTTP request and receiving the first byte of response data from the server. It comprises three primary phases:
1. **DNS Resolution & Network Latency:** Time to resolve the domain and complete the TCP/TLS handshake.
2. **Origin Processing Time:** The time required for the web server (Nginx/Apache), application runtime (PHP-FPM, Node.js, Python), and database (MySQL/PostgreSQL) to generate the response.
3. **Response Transfer:** Time for the first packet to return across the network.

---

## 2. Measurement Methodology

To ensure consistency, reproducibility, and freedom from local network bias, our standardized benchmarks adhere to the following protocol:

### A. Point-in-Time 3-Sample Averaging
- For every domain tested, three sequential HTTP/2 GET requests are executed.
- **Sample 1 Discarded:** The first request establishes the TCP connection, TLS session ticket, and warms any CDN edge cache. It is discarded to prevent cold handshake skew.
- **Samples 2 & 3 Averaged:** Samples 2 and 3 are executed over the established connection; their server response times are averaged to yield the recorded TTFB.

### B. Cache-Bust & Dynamic Session Emulation
- When measuring **e-commerce storefronts (WooCommerce / Shopify)**:
  - Testing the naked homepage measures only CDN edge cache hit latency (typically 100–300ms).
  - To measure actual application compute performance, tests simulate an active customer session by executing requests with standard e-commerce session headers (`woocommerce_items_in_cart=1`).
  - This forces the request to bypass edge caches (Varnish/Cloudflare/Fastly) and profile origin PHP and database query execution.

### C. Standardized Hardware Nodes
- All benchmark scans are initiated from standardized cloud compute nodes located in major Tier-1 internet hubs (US-East Virginia, EU-Central Frankfurt, AP-Southeast Singapore).

---

## 3. Financial Impact & Conversion Loss Model

FutureStack maps origin server latency directly to e-commerce conversion loss using empirical industry elasticity curves established by Akamai, Cloudflare, and Portent research:

- **Optimal Baseline:** `200 ms` dynamic TTFB.
- **Elasticity Formula:** Every `100 ms` of server delay past the 200 ms baseline reduces conversion rate by **0.4%** (`0.004` per 100ms increment), compounding up to a maximum modeled penalty of **40%**.
- **Bounce Rate Elasticity:** Every `100 ms` of delay increases immediate bounce rate by **1.0%** (`0.01` per 100ms increment), capping at **35%**.
- **Financial Calculation:**
  $$\text{Monthly Revenue Lost} = \text{Monthly GMV} \times \left( \frac{\text{Conversion Penalty}}{1 - \text{Conversion Penalty}} \right)$$

---

## 4. Reproducing Results

Any developer or store owner can independently reproduce any figure in this benchmark repository using standard `curl`:

```bash
# Measure TTFB in milliseconds using cURL
curl -s -w "DNS: %{time_namelookup}s | Connect: %{time_connect}s | TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" -o /dev/null "https://example.com"
```

Or run an automated scan using the web tool:
👉 [https://futurestk.online/revenue-leak-detector.html](https://futurestk.online/revenue-leak-detector.html?src=github-methodology)
