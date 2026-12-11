# 2. Goldbach Sanısı (1742 — Klasik Açık Problem) — Bağımsız Teknik Doğrulama Raporu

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
- Tam sayı (exact integer) aritmetiği (`int` ve `set`), kayan nokta hatası `0`.
- Tarama aralığı: `4 ≤ n ≤ 20.000` (toplam `9.999` çift tam sayı).
- Ayrıştırma sayımı (`r_2(n)`): `p ≤ n/2` koşuluyla sırasız `(p, n-p)` asal çifti sayısı.

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Tam Tarama):** `4` ile `20.000` arasındaki her çift sayı için `n = p + q` olacak şekilde en az bir asal çifti arar (`0` karşı-örnek şartı).
- **Adım B (Ayrıştırma Sayımı):** `n ∈ {100, 1.000, 10.000, 20.000}` için tüm benzersiz `p ≤ n/2` çözümlerini sayar.
- **Adım C (Bağımsız Doğrulama):** Bulunan ilk çiftleri ve örnek ayrıştırmaları `sympy.isprime` ile bağımsız olarak yeniden test eder; `n = 100` ve `n = 1000` için kaba kuvvet (`O(n)`) ikinci bir fonksiyonla `r_2(n)` sayımını çapraz doğrular.

## 5. Çalıştırılabilir Kaynak Kod
```python
import time
import sympy as sp

def independent_r2_bruteforce(n):
    return sum(1 for p in range(2, n // 2 + 1) if sp.isprime(p) and sp.isprime(n - p))

def mathematical_verifier(checked_count, counterexamples, sample_counts):
    c1 = (checked_count == 9999)
    c2 = (counterexamples == 0)
    c3 = all(sample_counts[k] == independent_r2_bruteforce(k) for k in [100, 1000])
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, c1, c2, c3

t0 = time.perf_counter()
primes = list(sp.primerange(2, 20001))
pset = set(primes)
targets = {100, 1000, 10000, 20000}
sample_counts = {}
sample_first = {}
checked = 0
counterexamples = 0

for even in range(4, 20001, 2):
    checked += 1
    cnt = 0
    first_pair = None
    for p in primes:
        if p > even // 2:
            break
        if (even - p) in pset:
            if first_pair is None:
                first_pair = (p, even - p)
            cnt += 1
    if cnt == 0:
        counterexamples += 1
    if even in targets:
        sample_counts[even] = cnt
        sample_first[even] = first_pair

verdict, c1, c2, c3 = mathematical_verifier(checked, counterexamples, sample_counts)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"primes_count={len(primes)}, checked_evens={checked}, counterexamples={counterexamples}")
for k in sorted(targets):
    p, q = sample_first[k]
    print(f"n={k}: r2={sample_counts[k]}, first=({p}+{q}), isprime_check={sp.isprime(p) and sp.isprime(q)}")
print(f"independent_bruteforce_100={independent_r2_bruteforce(100)}, independent_bruteforce_1000={independent_r2_bruteforce(1000)}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
primes_count=2262, checked_evens=9999, counterexamples=0
n=100: r2=6, first=(3+97), isprime_check=True
n=1000: r2=28, first=(3+997), isprime_check=True
n=10000: r2=127, first=(59+9941), isprime_check=True
n=20000: r2=231, first=(3+19997), isprime_check=True
independent_bruteforce_100=6, independent_bruteforce_1000=28
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True | time=488.70 ms
```

### Detaylı Teknik Açıklama
**1. `20.000`'e kadar `9.999` çift sayı:** `4, 6, 8, ..., 20000` dizisi `(20000 - 4)/2 + 1 = 9.999` adet çift sayı içerir. Eratosthenes kalburu ile `2.262` asal üretilmiş ve her çift sayı için `p + q = n` sağlayan en az bir çift bulunmuştur (`0` karşı-örnek).

**2. `100, 1.000, 10.000, 20.000` için ayrıştırma sayıları (`r_2(n)`):**
- `n = 100`: `6` farklı yol (`3+97, 11+89, 17+83, 29+71, 41+59, 47+53`)
- `n = 1.000`: `28` farklı yol (en küçük asalla ilk: `3+997`)
- `n = 10.000`: `127` farklı yol (ilk: `59+9941`)
- `n = 20.000`: `231` farklı yol (ilk: `3+19997`)

`n` büyüdükçe `r_2(n)` değerinin artması Goldbach kuyruklu yıldızı (Goldbach's comet) davranışıyla uyumludur; ancak elek teorisindeki parite engeli nedeniyle tüm sonsuz çift tam sayılar için genel ispat **AÇIK** kalmaktadır.
