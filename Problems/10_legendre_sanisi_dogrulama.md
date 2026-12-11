# 10. Legendre Sanısı (Landau'nun 4. Problemi) — Bağımsız Teknik Doğrulama Raporu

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
- Tam sayı (`int`) asal sayımı, yuvarlama hatası `0`.
- Tarama aralığı: `1 ≤ n ≤ 2.000` (üst sınır `2001² = 4.004.001`).

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (İki İşaretçili Sayım):** `1 ≤ n ≤ 2.000` için `(n², (n+1)²)` açık aralığındaki tüm asalları sayar; boş aralık olmamasını (`min_cnt ≥ 1`) denetler.
- **Adım B (Minimum/Maksimum Kaydı):** `n = 1` için minimum `2` asal (`2, 3`) ve `n = 2.000` için sayımı kaydeder.
- **Adım C (Bağımsız Çapraz Kontrol):** `sp.nextprime(n²)` fonksiyonunu kullanarak ilk `100` ve son `100` aralıkta (`n=1..100` ve `n=1901..2000`) `nextprime(n²) < (n+1)²` koşulunu tamamen bağımsız bir algoritmayla teyit eder.

## 5. Çalıştırılabilir Kaynak Kod
```python
import math
import time
import sympy as sp

def independent_nextprime_check(n_list):
    for n in n_list:
        if sp.nextprime(n * n) >= (n + 1) * (n + 1):
            return False
    return True

def mathematical_verifier(total_intervals, empty_intervals, min_cnt, min_n):
    c1 = (total_intervals == 2000 and empty_intervals == 0)
    c2 = (min_cnt == 2 and min_n == 1)
    c3 = independent_nextprime_check(list(range(1, 101)) + list(range(1901, 2001)))
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, c1, c2, c3

t0 = time.perf_counter()
p_leg = list(sp.primerange(2, 2001 * 2001 + 1))
min_cnt, min_n = 10**9, None
max_cnt, max_n = 0, None
empty_intervals = 0
p_idx, n_primes = 0, len(p_leg)
cnt_2000 = 0

for nv in range(1, 2001):
    lo, hi = nv * nv, (nv + 1) * (nv + 1)
    while p_idx < n_primes and p_leg[p_idx] <= lo:
        p_idx += 1
    cnt, j = 0, p_idx
    while j < n_primes and p_leg[j] < hi:
        cnt += 1
        j += 1
    p_idx = j
    if cnt == 0:
        empty_intervals += 1
    if cnt < min_cnt:
        min_cnt, min_n = cnt, nv
    if cnt > max_cnt:
        max_cnt, max_n = cnt, nv
    if nv == 2000:
        cnt_2000 = cnt

verdict, c1, c2, c3 = mathematical_verifier(2000, empty_intervals, min_cnt, min_n)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"intervals=2000, empty={empty_intervals}, min_cnt={min_cnt} (at n={min_n}), max_cnt={max_cnt} (at n={max_n})")
print(f"n=2000_cnt={cnt_2000}, PNT_est={2000/math.log(2000):.1f}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
intervals=2000, empty=0, min_cnt=2 (at n=1), max_cnt=282 (at n=1953)
n=2000_cnt=267, PNT_est=263.1
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True | time=1762.93 ms
```

### Detaylı Teknik Açıklama
**`1–2.000` arasındaki `2.000` aralıkta en az `2` asal:** `n = 1` için `(1, 4)` aralığında `2` ve `3` olmak üzere `2` asal bulunur (`min_cnt = 2`). `n` büyüdükçe asal sayısı artar (`n = 2000` için `267` asal; Asal Sayı Teoremi tahmini `2000 / ln(2000) ≈ 263,1`). Tüm `2.000` aralıkta boş aralık sayısı `0` olarak doğrulanmıştır. Analitik asal boşluk sınırı `x^{0.525}` ile `x^{0.5}` arasındaki fark nedeniyle genel ispat **AÇIK**tır.
