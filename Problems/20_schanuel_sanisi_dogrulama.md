# 20. Schanuel Sanısı (Aşkın Sayılar Teorisi) — Bağımsız Teknik Doğrulama Raporu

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
- `mpmath.mp.dps = 60` (60 ondalık basamak hassasiyet).
- PSLQ tam sayı bağıntısı arama toleransı: `tol = 1e-45`, maksimum katsayı normu `maxcoeff = 1000`.

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (PSLQ Cebirsel Bağımsızlık Testi):** Schanuel sanısının en ünlü sonucu olan `e` ve `π` sayılarının cebirsel bağımsızlığını test etmek için `4.` dereceye kadar tüm `(e^i · π^j)` tekterimlilerinde (`15` terim) `mpmath.pslq` çalıştırır.
- **Adım B (Euler Özdeşliği Tutarlılığı):** `|e^(iπ) + 1| < 1e-55` koşulunu doğrular.
- **Adım C (Bağımsız Çapraz Kontrol):** Bilinen cebirsel bağıntılı bir küme (`1, √2, (√2)^2 = 2`) üzerinde `pslq` algoritmasının `[-2, 0, 1]` ilişkisini yakaladığını test ederek algoritmanın doğruluğunu kanıtlar.

## 5. Çalıştırılabilir Kaynak Kod
```python
import time
import mpmath as mp

mp.mp.dps = 60

def mathematical_verifier(rel_e_pi, euler_err, ctrl_rel):
    c1 = (rel_e_pi is None)
    c2 = (euler_err < mp.mpf("1e-55"))
    c3 = (ctrl_rel == [-2, 0, 1] or ctrl_rel == [2, 0, -1])
    verdict = "KABUL (60-Basamak PSLQ) / STATU: ACIK" if (c1 and c2 and c3) else "RED"
    return verdict, c1, c2, c3

t0 = time.perf_counter()
e_val, pi_val = mp.e, mp.pi
monomials = [(e_val ** i) * (pi_val ** j) for d in range(5) for i in range(d + 1) for j in [d - i]]
rel_e_pi = mp.pslq(monomials, tol=mp.mpf("1e-45"), maxcoeff=1000)
euler_err = abs(mp.exp(mp.mpc(0, pi_val)) + 1)
ctrl_rel = mp.pslq([mp.mpf(1), mp.sqrt(2), mp.mpf(2)], tol=mp.mpf("1e-45"), maxcoeff=100)

verdict, c1, c2, c3 = mathematical_verifier(rel_e_pi, euler_err, ctrl_rel)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"monomials_tested={len(monomials)} (degree<=4 in e,pi), pslq_relation={rel_e_pi}")
print(f"euler_identity_err={float(euler_err):.2e}, control_pslq(1,sqrt2,2)={ctrl_rel}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
monomials_tested=15 (degree<=4 in e,pi), pslq_relation=None
euler_identity_err=1.14e-61, control_pslq(1,sqrt2,2)=[2, 0, -1]
VERIFIER: KABUL (60-Basamak PSLQ) / STATU: ACIK | c1=True, c2=True, c3=True | time=33.23 ms
```

### Detaylı Teknik Açıklama
60 basamak hassasiyette `e` ve `π` için `4.` dereceye kadar (`15` tekterimli) hiçbir küçük katsayılı tam sayı ilişkisi bulunamamıştır (`pslq` sonucu `None`); buna karşılık kontrol testi `1, √2, 2` üzerinde `[-2, 0, 1]` ilişkisini anında yakalamıştır. Schanuel sanısının tüm `z_1, ..., z_n` için genel ispatı **AÇIK**tır (hatta `e + π`'nin irrasyonel olup olmadığı bile hala açık bir sonuçtur).
