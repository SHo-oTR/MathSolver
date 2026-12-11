# 3. Collatz (3n + 1) Sanısı (1937 — Erdős Ödüllü) — Bağımsız Teknik Doğrulama Raporu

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
- Keyfi uzunlukta tam sayı (Python arbitrary-precision `int`), taşma (overflow) riski `0`.
- Tarama aralığı: `1 ≤ n ≤ 20.000`.
- Adım sayımı: `n` değerinden `1`'e ulaşana dek uygulanan her `n/2` veya `3n+1` geçişi `1` adım sayılır.

## 4. MathematicalVerifier Algoritması ve Kabul/Red Kriterleri
- **Adım A (Tam Yakınsama):** `1 ≤ n ≤ 20.000` içindeki her sayının `10.000` adım sınırından önce `1`'e ulaştığını doğrular.
- **Adım B (Rekor Doğrulama):** En uzun durma süresine sahip `n = 17.647` (`278` adım) ve en yüksek tepe değerine sahip `n = 9.663` (`27.114.424`) sayılarını izole eder.
- **Adım C (Bağımsız Çapraz Kontrol):** `17.647` ve `9.663` için özyinelemeli bağımsız bir `collatz_trace` fonksiyonu çalıştırıp adım sayısını, tepe değerini ve son `4 -> 2 -> 1` kuyruğunu teyit eder.

## 5. Çalıştırılabilir Kaynak Kod
```python
import time

def independent_trace(n):
    seq = [n]
    cur = n
    while cur != 1:
        cur = cur // 2 if cur % 2 == 0 else 3 * cur + 1
        seq.append(cur)
    return len(seq) - 1, max(seq), seq[-3:]

def mathematical_verifier(converged_all, max_n, max_steps, peak_n, peak_val):
    s_17647, p_17647, tail1 = independent_trace(17647)
    s_9663, p_9663, tail2 = independent_trace(9663)
    c1 = converged_all
    c2 = (max_n == 17647 and max_steps == 278 and s_17647 == 278)
    c3 = (peak_n == 9663 and peak_val == 27114424 and p_9663 == 27114424)
    c4 = (tail1 == [4, 2, 1] and tail2 == [4, 2, 1])
    verdict = "KABUL (Sonlu Dogrulama) / STATU: ACIK" if (c1 and c2 and c3 and c4) else "RED"
    return verdict, c1, c2, c3, c4

t0 = time.perf_counter()
max_steps, max_n = 0, 1
max_peak, max_peak_n = 1, 1
converged_all = True

for start in range(1, 20001):
    cur, steps, peak = start, 0, start
    while cur != 1:
        cur = cur // 2 if cur % 2 == 0 else 3 * cur + 1
        steps += 1
        if cur > peak:
            peak = cur
        if steps > 10000:
            converged_all = False
            break
    if steps > max_steps:
        max_steps, max_n = steps, start
    if peak > max_peak:
        max_peak, max_peak_n = peak, start

verdict, c1, c2, c3, c4 = mathematical_verifier(converged_all, max_n, max_steps, max_peak_n, max_peak)
elapsed_ms = (time.perf_counter() - t0) * 1000

print(f"range=1..20000, converged_all={converged_all}")
print(f"longest_orbit: n={max_n}, steps={max_steps}")
print(f"highest_peak: n={max_peak_n}, peak={max_peak}")
print(f"independent_n27: {independent_trace(27)}")
print(f"VERIFIER: {verdict} | c1={c1}, c2={c2}, c3={c3}, c4={c4} | time={elapsed_ms:.2f} ms")
```

## 6. Ham Çıktı, Bağımsız Doğrulama Sonuçları ve Detaylı Açıklama

### Ham Yürütme Çıktısı (`stdout`)
```text
range=1..20000, converged_all=True
longest_orbit: n=17647, steps=278
highest_peak: n=9663, peak=27114424
independent_n27: (111, 9232, [4, 2, 1])
VERIFIER: KABUL (Sonlu Dogrulama) / STATU: ACIK | c1=True, c2=True, c3=True, c4=True | time=174.63 ms
```

### Detaylı Teknik Açıklama
**1. En uzun yörünge (`17.647` için `278` adım):** `1` ile `20.000` arasındaki tüm tam sayılar memoization kullanılmadan ham olarak simüle edildiğinde, `1`'e ulaşması en uzun süren başlangıç değeri `17.647`'dir ve toplam `278` geçiş sonunda `1`'e iner (yörünge başlangıcı: `17647 -> 52942 -> 26471 -> 79414 -> ... -> 4 -> 2 -> 1`).

**2. En yüksek tepe (`9.663` için `27.114.424`):** Aynı aralıkta yörünge boyunca ulaşılan en büyük ara sayı `9.663` başlangıç değerinden çıkar ve `27.114.424` değerine sıçrar (toplam `184` adımda `1`'e iner). Ayrıca klasik `n = 27` testi `111` adım ve `9.232` tepe noktasıyla doğrulanmıştır. İlk 20.000 sayı `%100` yakınsamış olsa da tüm $\mathbb{Z}_{\ge 1}$ için ıraksayan yörünge veya başka bir döngü olmadığını kanıtlamak **AÇIK** problemdir.
