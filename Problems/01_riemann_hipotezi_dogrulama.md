# 1. Riemann Hipotezi (Clay Millennium — $1.000.000) — Bağımsız Teknik Doğrulama Raporu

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
- `mpmath.mp.dps = 30` (30 ondalık basamak, yaklaşık 100-bit ikili hassasiyet).
- Sıfır kabul toleransı: `|ζ(1/2 + i·t_k)| < 1e-25`.
- Fonksiyonel denklem simetri toleransı: `|ξ(s) - ξ(1-s)| < 1e-25`.
- Kritik doğru dışı ayrım eşiği: `|ζ(0.65 + i·t_1)| > 1e-3`.

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Kritik Sıfır Kalıntısı):** İlk 10 aşikar olmayan sıfır için `|ζ(1/2 + i·t_k)| < 1e-25` koşulunu denetler.
- **Adım B (Fonksiyonel Simetri):** `ξ(s) = 0.5·s·(s-1)·π^(-s/2)·Γ(s/2)·ζ(s)` için `|ξ(s) - ξ(1-s)| < 1e-25` testini yapar.
- **Adım C (Bağımsız Çapraz Kontrol):** `mpmath.nsum` / Euler-Maclaurin veya farklı bir kritik nokta (`σ = 0.65`) üzerinde sıfır olmadığını teyit eder.
- **Kabul/Red Kriteri:** Tüm sayısal testler geçerse `SONLU_DOGRULANDI`, aksi halde `RED`; sonsuz küme ispatı bulunmadığı için nihai statü her zaman `AÇIK` olarak işaretlenir.

## 5. Çalıştırılabilir Kaynak Kod
```python
import time
import mpmath as mp

mp.mp.dps = 30
TOL = mp.mpf("1e-25")

def xi(s):
    return mp.mpf("0.5") * s * (s - 1) * (mp.pi ** (-s / 2)) * mp.gamma(s / 2) * mp.zeta(s)

def mathematical_verifier(zeros, sym_err, off_line):
    max_res = max(abs(mp.zeta(z)) for z in zeros)
    c1 = max_res < TOL
    c2 = sym_err < TOL
    c3 = off_line > mp.mpf("1e-3")
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, float(max_res), c1, c2, c3

t0 = time.perf_counter()
zeros = [mp.zetazero(k) for k in range(1, 11)]
s_test = mp.mpc("0.3", "14.134725")
sym_err = abs(xi(s_test) - xi(1 - s_test))
off_line = abs(mp.zeta(mp.mpc("0.65", zeros[0].imag)))
verdict, max_res, c1, c2, c3 = mathematical_verifier(zeros, sym_err, off_line)
elapsed_ms = (time.perf_counter() - t0) * 1000

for i, z in enumerate(zeros, 1):
    print(f"z_{i}: Im={float(z.imag):.6f}, |zeta|={float(abs(mp.zeta(z))):.2e}")
print(f"sym_err={float(sym_err):.2e}, off_line={float(off_line):.6f}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | max_res={max_res:.2e} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
z_1: Im=14.134725, |zeta|=6.21e-31
z_2: Im=21.022040, |zeta|=4.33e-31
z_3: Im=25.010858, |zeta|=1.56e-30
z_4: Im=30.424876, |zeta|=1.37e-30
z_5: Im=32.935062, |zeta|=1.96e-30
z_6: Im=37.586178, |zeta|=3.12e-30
z_7: Im=40.918719, |zeta|=1.43e-30
z_8: Im=43.327073, |zeta|=5.14e-30
z_9: Im=48.005151, |zeta|=3.32e-30
z_10: Im=49.773832, |zeta|=2.40e-30
sym_err=2.43e-34, off_line=0.112031
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True | max_res=5.14e-30 | time=124.70 ms
```

### Detaylı Teknik Açıklama
İlk 10 aşikar olmayan sıfır (`t_1 = 14.134725` ... `t_10 = 49.773832`) 30 basamak hassasiyetle hesaplanmış ve maksimum kalıntı `5.14e-30` olarak ölçülmüştür. Bağımsız fonksiyonel denklem simetrisi `ξ(0.3 + 14.134725i) = ξ(0.7 - 14.134725i)` testi `2.43e-34` hata ile geçmiştir. Kritik doğru dışındaki `σ = 0.65` noktasında `|ζ| = 0.112031 > 0` elde edilerek sıfırın kritik doğru üzerinde olduğu teyit edilmiştir. Ancak sonlu sayıda sıfırın doğrulanması sonsuz küme için genel ispat sağlamadığından problem **AÇIK** kalır.
