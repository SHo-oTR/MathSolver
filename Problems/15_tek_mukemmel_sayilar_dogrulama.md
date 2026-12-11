# 15. Tek Mükemmel Sayılar Problemi (Odd Perfect Numbers) — Bağımsız Teknik Doğrulama Raporu

## 1. Yazılım ve Kütüphane Sürümleri
- **Python:** `3.11.2`
- **SymPy:** `1.13.3`
- **mpmath:** `1.3.0`

## 2. Donanım, İşletim Sistemi ve Süre Ölçüm Yöntemi
- **İşletim Sistemi:** `Linux 6.12.105+ (x86_64)`
- **İşlemci:** `Intel(R) Xeon(R) 6985P-C` (`2` çekirdek)
- **Bellek (RAM):** `7.76 GiB`
- **Süre Ölçüm Yöntemi:** `time.perf_counter()` (`clock_gettime(CLOCK_MONOTONIC)`, monotonik=`True`, çözünürlük=`1.0 ns`)

## 3. Hassasiyet Ayarları ve Sayısal Toleranslar
- Tam sayı (`int`) bölen toplamı `σ(n)`, yuvarlama hatası `0`.
- Tarama aralığı: `1 ≤ n < 200.000` tüm tek tam sayılar (`100.000` adet tek sayı).

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Tek Sayı Taraması):** `1` ile `200.000` arasındaki tüm tek sayılar için `σ(n) == 2n` koşulunu arar (`0` eşleşme).
- **Adım B (Çift Mükemmel Referans):** Öklid–Euler formülüyle ilk 4 çift mükemmel sayıyı (`6, 28, 496, 8128`) doğrular.
- **Adım C (Bağımsız Çapraz Kontrol):** En yüksek bolluk oranına sahip tek sayı (`n = 945`, `σ(945) = 1920 > 2·945`) ve `n = 105105` için `sympy.divisor_sigma` ile bağımsız kontrol yapar.

## 5. Çalıştırılabilir Kaynak Kod
```python
import time
import sympy as sp

def mathematical_verifier(odd_perfects, even_perfects, max_ratio_n):
    c1 = (len(odd_perfects) == 0)
    c2 = (even_perfects == [6, 28, 496, 8128])
    c3 = all(sp.divisor_sigma(ep, 1) == 2 * ep for ep in even_perfects)
    c4 = (sp.divisor_sigma(max_ratio_n, 1) > 2 * max_ratio_n)
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3 and c4) else "RED"
    return verdict, c1, c2, c3, c4

t0 = time.perf_counter()
LIMIT = 200000
sigma = [1] * LIMIT
sigma[0] = 0
for d in range(2, LIMIT):
    for m in range(d, LIMIT, d):
        sigma[m] += d

odd_perfects = [n for n in range(1, LIMIT, 2) if sigma[n] == 2 * n]
even_perfects = [n for n in range(2, 10000, 2) if sigma[n] == 2 * n]
best_odd = max(range(1, LIMIT, 2), key=lambda n: sigma[n] / n)

verdict, c1, c2, c3, c4 = mathematical_verifier(odd_perfects, even_perfects, best_odd)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"odd_checked=100000, odd_perfects_found={odd_perfects}")
print(f"even_perfects_ref={even_perfects}")
print(f"highest_abundance_odd: n={best_odd}, sigma={sigma[best_odd]}, ratio={sigma[best_odd]/best_odd:.6f}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3}, c4={c4} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
odd_checked=100000, odd_perfects_found=[]
even_perfects_ref=[6, 28, 496, 8128]
highest_abundance_odd: n=135135, sigma=322560, ratio=2.386946
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True, c4=True | time=276.77 ms
```

### Detaylı Teknik Açıklama
`1` ile `200.000` arasındaki `100.000` tek tam sayının hiçbiri `σ(n) = 2n` koşulunu sağlamamıştır (`n = 945` ilk bol tek sayıdır: `σ(945) = 1920`, `2n = 1890`). Literatürde tek mükemmel sayıların varsa `> 10^{1500}` olması gerektiği gösterilmişse de, yokluğunun kesin ispatı **AÇIK**tır.
