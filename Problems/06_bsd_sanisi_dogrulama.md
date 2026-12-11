# 6. Birch ve Swinnerton-Dyer (BSD) Sanısı (Clay Millennium — $1.000.000) — Bağımsız Teknik Doğrulama Raporu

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
- Modüler tam sayı aritmetiği (`int` mod `p`), yuvarlama hatası `0`.
- Hasse sınırı kontrolü: `|a_p| ≤ 2·√p` (`float64` + tam kare eşitsizliği `a_p² ≤ 4p`).

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Sonlu Cisim Sayımı):** `E_1: y² = x³ - x` üzerinde 7 asal (`7..29`) için `#E_1(F_p)` ve `a_p = p + 1 - #E_1(F_p)` hesaplar.
- **Adım B (Hasse Sınırı):** Tam sayı eşitsizliği `a_p² ≤ 4p` koşulunu her asalda sınar.
- **Adım C (Rasyonel Nokta & Karmaşık Çarpım Kontrolü):** `p ≡ 3 (mod 4)` asalları için `y² = x³ - x` eğrisinin süpersingüler (`a_p = 0`) olma özelliğini bağımsız olarak doğrular ve `E_2: y² = x³ - 25x` üzerindeki `(-4, 6)` noktasını teyit eder.

## 5. Çalıştırılabilir Kaynak Kod
```python
import math
import time

def mathematical_verifier(records, e2_res):
    c1 = all(ap * ap <= 4 * p for p, _, ap in records)
    c2 = all((ap == 0) for p, _, ap in records if p % 4 == 3)
    c3 = (e2_res == 0)
    verdict = "KABUL (Sonlu Cisim & Hasse) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, c1, c2, c3

t0 = time.perf_counter()
primes = [7, 11, 13, 17, 19, 23, 29]
records = []
for p in primes:
    pts = sum(1 for x in range(p) for y in range(p) if (y * y) % p == (x**3 - x) % p) + 1
    ap = p + 1 - pts
    records.append((p, pts, ap))

e2_res = (6**2) - ((-4)**3 - 25 * (-4))
verdict, c1, c2, c3 = mathematical_verifier(records, e2_res)
elapsed_ms = (time.perf_counter() - t0) * 1000

for p, pts, ap in records:
    print(f"p={p}: #E(F_p)={pts}, a_p={ap}, hasse_bound={2*math.sqrt(p):.2f}")
print(f"E2_point_(-4,6)_residual={e2_res}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
p=7: #E(F_p)=8, a_p=0, hasse_bound=5.29
p=11: #E(F_p)=12, a_p=0, hasse_bound=6.63
p=13: #E(F_p)=8, a_p=6, hasse_bound=7.21
p=17: #E(F_p)=16, a_p=2, hasse_bound=8.25
p=19: #E(F_p)=20, a_p=0, hasse_bound=8.72
p=23: #E(F_p)=24, a_p=0, hasse_bound=9.59
p=29: #E(F_p)=40, a_p=-10, hasse_bound=10.77
E2_point_(-4,6)_residual=0
VERIFIER: KABUL (Sonlu Cisim & Hasse) / STATU: ACIK | c1=True, c2=True, c3=True | time=0.18 ms
```

### Detaylı Teknik Açıklama
`E_1: y² = x³ - x` eğrisi üzerinde `p = 7, 11, 19, 23` (`p ≡ 3 mod 4`) için `a_p = 0`, `p = 13, 17, 29` (`p ≡ 1 mod 4`) için `a_p ≠ 0` çıkmış ve tüm asallar Hasse sınırını (`a_p² ≤ 4p`) sağlamıştır. Rank 1 test eğrisi `E_2: y² = x³ - 25x` üzerinde `(-4, 6)` noktası tam denklemde `0` kalıntı vermiştir. Rank `≥ 2` durumu için genel L-fonksiyonu ispatı **AÇIK**tır.
