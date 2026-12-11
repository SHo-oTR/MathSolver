# 19. Mükemmel Küboid Problemi (Perfect Cuboid) — Bağımsız Teknik Doğrulama Raporu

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
- Tam sayı (`int`) Pisagor kare kontrolü (`math.isqrt`), yuvarlama hatası `0`.
- Tarama aralığı: `1 ≤ a < b < c ≤ 300`.

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Euler Tuğlası Taraması):** Üç yüz köşegeni (`√(a²+b²), √(b²+c²), √(a²+c²)`) tam sayı olan tüm Euler tuğlalarını bulur.
- **Adım B (Cisim Köşegeni Testi):** Bulunan her Euler tuğlası için `a² + b² + c²` toplamının tam kare olup olmadığını sınar (`0` mükemmel küboid).
- **Adım C (Bağımsız Çapraz Kontrol):** En küçük Euler tuğlası `(44, 117, 240)` için tüm yüz köşegenlerini ve cisim köşegenini `sympy.sqrt` ile bağımsız olarak doğrular.

## 5. Çalıştırılabilir Kaynak Kod
```python
import math
import time
import sympy as sp

def is_sq(v):
    r = math.isqrt(v)
    return r * r == v, r

def mathematical_verifier(euler_bricks, perfect_cuboids):
    c1 = (44, 117, 240) in euler_bricks
    c2 = (len(perfect_cuboids) == 0)
    a, b, c = 44, 117, 240
    c3 = (sp.sqrt(a*a + b*b) == 125 and sp.sqrt(b*b + c*c) == 267 and sp.sqrt(a*a + c*c) == 244 and not sp.sqrt(a*a+b*b+c*c).is_Integer)
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, c1, c2, c3

t0 = time.perf_counter()
LIMIT = 300
euler_bricks = []
perfect_cuboids = []
for a in range(1, LIMIT + 1):
    for b in range(a + 1, LIMIT + 1):
        ok_ab, _ = is_sq(a * a + b * b)
        if not ok_ab:
            continue
        for c in range(b + 1, LIMIT + 1):
            ok_bc, _ = is_sq(b * b + c * c)
            if not ok_bc:
                continue
            ok_ac, _ = is_sq(a * a + c * c)
            if ok_ac:
                euler_bricks.append((a, b, c))
                ok_g, _ = is_sq(a * a + b * b + c * c)
                if ok_g:
                    perfect_cuboids.append((a, b, c))

verdict, c1, c2, c3 = mathematical_verifier(euler_bricks, perfect_cuboids)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"euler_bricks_found={len(euler_bricks)}: {euler_bricks}")
print(f"perfect_cuboids_found={len(perfect_cuboids)}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
euler_bricks_found=2: [(44, 117, 240), (240, 252, 275)]
perfect_cuboids_found=0
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True | time=11.81 ms
```

### Detaylı Teknik Açıklama
`a < b < c ≤ 300` aralığında ilk Euler tuğlası `(44, 117, 240)` (yüz köşegenleri `125, 244, 267`) ve onun katları bulunmuştur; ancak `44² + 117² + 240² = 73225` tam kare değildir (`√73225 = 5√2929 ≈ 270.601`). Bu aralıkta `0` mükemmel küboid çıkmıştır; problemin genel varlık/yokluk ispatı **AÇIK**tır.
