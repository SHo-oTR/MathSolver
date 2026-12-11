# 13. Brocard Problemi (n! + 1 = m² — Brown Sayıları) — Bağımsız Teknik Doğrulama Raporu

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
- Keyfi uzunlukta tam sayı (`int`) ve `math.isqrt` tam kare testi, yuvarlama hatası `0`.
- Tarama aralığı: `1 ≤ n ≤ 1.000` (`1000!` ≈ `2.568` basamaklı tam sayı).

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Tam Kare Taraması):** `1 ≤ n ≤ 1.000` için `n! + 1` değerinin tam kare olup olmadığını `math.isqrt` ile sınar.
- **Adım B (Bilinen Çözümler):** Yalnızca `n ∈ {4, 5, 7}` (`m ∈ {5, 11, 71}`) çözümlerinin çıktığını doğrular.
- **Adım C (Bağımsız Doğrulama):** Bulunan çözümleri `sympy.factorial` ve `sympy.sqrt` ile bağımsız olarak yeniden teyit eder.

## 5. Çalıştırılabilir Kaynak Kod
```python
import math
import time
import sympy as sp

def mathematical_verifier(found):
    c1 = (found == [(4, 5), (5, 11), (7, 71)])
    c2 = all(int(sp.factorial(n)) + 1 == m * m for n, m in found)
    c3 = all(sp.sqrt(sp.factorial(n) + 1) == m for n, m in found)
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, c1, c2, c3

t0 = time.perf_counter()
found = []
fact = 1
for n in range(1, 1001):
    fact *= n
    val = fact + 1
    root = math.isqrt(val)
    if root * root == val:
        found.append((n, root))

verdict, c1, c2, c3 = mathematical_verifier(found)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"range=1..1000, brown_pairs={found}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
range=1..1000, brown_pairs=[(4, 5), (5, 11), (7, 71)]
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True | time=11.94 ms
```

### Detaylı Teknik Açıklama
`1` ile `1.000` arasındaki tüm faktöriyeller tam aritmetikle taranmış; yalnızca klasik Brown sayıları `(4, 5)`, `(5, 11)` ve `(7, 71)` (`4!+1=25`, `5!+1=121`, `7!+1=5041`) elde edilmiştir. `n > 7` için başka çözüm olup olmadığı (ABC sanısı doğruysa sonlu sayıda olduğu bilinse de) **AÇIK**tır.
