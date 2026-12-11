# 16. Mersenne Asallarının Sonsuzluğu (EFF Ödüllü Büyük Asal Avı) — Bağımsız Teknik Doğrulama Raporu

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
- Keyfi uzunlukta tam sayı (`int`) modüler aritmetik (`s = (s*s - 2) % M_p`), yuvarlama hatası `0`.
- Tarama aralığı: `2 ≤ p ≤ 127` asal üsleri (`M_127 = 2^{127} - 1`, 39 basamaklı).

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Lucas–Lehmer Testi):** `p ≤ 127` olan tüm asallar için `M_p = 2^p - 1` sayısının asallığını Lucas–Lehmer dizisiyle test eder.
- **Adım B (Keşif Listesi):** İlk 12 Mersenne üssünü (`2, 3, 5, 7, 13, 17, 19, 31, 61, 89, 107, 127`) bulur.
- **Adım C (Bağımsız Çapraz Kontrol):** Bulunan tüm `M_p` değerlerini `sympy.isprime(2**p - 1)` ile bağımsız olarak yeniden doğrular.

## 5. Çalıştırılabilir Kaynak Kod
```python
import time
import sympy as sp

def lucas_lehmer(p):
    if p == 2:
        return True
    m = (1 << p) - 1
    s = 4
    for _ in range(p - 2):
        s = (s * s - 2) % m
    return s == 0

def mathematical_verifier(mersenne_exps):
    expected = [2, 3, 5, 7, 13, 17, 19, 31, 61, 89, 107, 127]
    c1 = (mersenne_exps == expected)
    c2 = all(sp.isprime((1 << p) - 1) for p in mersenne_exps)
    verdict = "KABUL (Lucas-Lehmer) / STATU: ACIK" if (c1 and c2) else "RED"
    return verdict, c1, c2

t0 = time.perf_counter()
prime_exps = list(sp.primerange(2, 128))
mersenne_exps = [p for p in prime_exps if lucas_lehmer(p)]
verdict, c1, c2 = mathematical_verifier(mersenne_exps)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"tested_prime_exps={len(prime_exps)}, mersenne_exps={mersenne_exps}")
print(f"M_127_digits={len(str((1 << 127) - 1))}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
tested_prime_exps=31, mersenne_exps=[2, 3, 5, 7, 13, 17, 19, 31, 61, 89, 107, 127]
M_127_digits=39
VERIFIER: KABUL (Lucas-Lehmer) / STATU: ACIK | c1=True, c2=True | time=0.54 ms
```

### Detaylı Teknik Açıklama
Lucas–Lehmer testi `p ≤ 127` aralığındaki `31` asal üs üzerinde çalıştırılmış ve tam olarak ilk 12 Mersenne asal üssü (`2, 3, 5, 7, 13, 17, 19, 31, 61, 89, 107, 127`) `0` hatayla tespit edilmiştir (`M_127 ≈ 1.7014 × 10^{38}`). Şimdiye dek toplam 52 Mersenne asalı bulunmuş olsa da sonsuz sayıda olup olmadıkları **AÇIK**tır.
