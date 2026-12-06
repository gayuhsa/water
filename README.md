## WATER (Wireless AI Tank and Efficiency Regulation)
Smart Water Tank Berbasis ESP32 dengan Integrasi Machine Learning untuk Deteksi Dini Kebocoran dan Pemborosan Air

### Branch
- baseline: Kondisi awal sistem sebelum dilakukan optimasi.
- optimized: Kondisi akhir sistem setelah dilakukan optimasi.

### Load Testing dengan k6 (Containerized)
Pastikan working directory berada pada project root, kemudian jalankan command ini:
```bash
podman run --rm -p 8082:8082 -v "$PWD/test/test.js:/test.js:ro,Z" -e K6_WEB_DASHBOARD=true -e K6_WEB_DASHBOARD_HOST=0.0.0.0 -e K6_WEB_DASHBOARD_PORT=8082 docker.io/grafana/k6 run /test.js
```
Akses website k6 di `http://localhost:8082` untuk melihat dan export hasil benchmark.

### Hasil Benchmark Dashboard
| Alat Uji | Metrik | Baseline | Optimized | Perubahan (%) |
| :--- | :--- | :--- | :--- | :--- |
| Lighthouse | Performance | 67 | 83 | +23.88% |
| Lighthouse | Accessibility | 95 | 95 | 0% |
| Lighthouse | Best Practices | 96 | 96 | 0% |
| Lighthouse | SEO | 82 | 82 | 0% |
| Lighthouse | First Contentful Paint | 2.8 s | 3.5 s | +25% |
| Lighthouse | Total Blocking Time | 940 ms | 0 ms | -100% |
| Lighthouse | Speed Index | 3.0 s | 3.5 s | +16,67% |
| Lighthouse | Largest Contentful Paint | 3.3 s | 3.5 s | +6,06% |
| Lighthouse | Cumulative Layout Shift | 0 | 0.016 | N/A |
| k6 | checks (rate>0.99) | 100% | 100% | 0% |
| k6 | http_req_duration (p(95)<500) | 136.67 ms | 127.11 ms | -6.99% |
| k6 | http_req_duration (p(99)<1000) | 260.3 ms | 186.11 ms | -28,5% |
| k6 | http_req_failed (rate<0.01) | 0.00% | 0.00% | 0% |

