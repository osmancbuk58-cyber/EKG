# EKG · Cep

Pediatrik EKG değerlendirme aracı. **Küçük kare girişli** — sahada elle ölçen klinisyen için.

## 5 modül

1. **Hız** — RR küçük karesi → HR (bpm). Yaşa göre normal aralık; bradi/taşikardi yorumu; SVT eşikleri (infant >220, çocuk >180).
2. **İletim** — PR ve QRS küçük karesi → ms. Yaşa göre normaller. PR uzun (1° AV blok), kısa (WPW), QRS geniş (>120 ms uyarısı).
3. **QT/QTc** — QT küçük karesi → Bazett + Fridericia. **HR >100 ise Fridericia tercih** (Bazett taşikardide yanlış yüksek). 480/500 eşik uyarıları. QT uzatan ilaç refleksi.
4. **Eksen** — DI ve aVF net işaret seçimi → kadran. Yenidoğan sağ aksis normal, persistan sağ patolojik. Sol aksis → AV septal defekt (Down!) kırmızı bayrak.
5. **Patern kontrolü** — Checkbox: sivri T (hiperK), düz T+U (hipoK), kısa PR + delta (WPW), Brugada, SVT, VT, AV blok. Her birinin acil yönetim notu otomatik.

## Yaşa göre normaller (Park's / Davignon)

| Yaş | HR | PR (üst) | QRS (üst) | Aksis |
| --- | --- | --- | --- | --- |
| 0–1 ay | 90–180 | 110 ms | 75 ms | +30 → +180° |
| 1–12 ay | 100–180 | 140 ms | 80 ms | +10 → +125° |
| 1–5 y | 70–150 | 150 ms | 90 ms | 0 → +110° |
| 5–12 y | 60–130 | 160 ms | 95 ms | +15 → +110° |
| 12+ y | 60–100 | 200 ms | 100 ms | +15 → +110° |

## Hesap mantığı

- 25 mm/s'de **1 küçük kare = 40 ms** (50 mm/s seçilirse 20 ms)
- HR = 60000 / RR(ms)
- QTc Bazett = QT / √(RR sn)
- QTc Fridericia = QT / ∛(RR sn)

## Otomatik refleksler

- **HR > eşik** (yaş bazlı) → SVT şüphesi
- **HR > 100** → QTc için Fridericia kullan
- **QTc ≥ 500** → torsade riski, K+Mg replase, ilaç kes
- **Sol aksis** (pediatride) → AV septal defekt kırmızı bayrak
- **Yenidoğan dışı persistan sağ aksis** → RVH, Fallot, pulmoner HT
- **Sivri T** → hiperkalemi yönetim notu
- **Brugada paterni** → ateş tetikleyici uyarı + pediatri kardiyoloji

## Kaynaklar

- Park MK. Park's Pediatric Cardiology for Practitioners
- Davignon A et al. Normal ECG standards for infants and children. Pediatr Cardiol 1979/1980
- Schwartz PJ et al. Long QT Syndrome Schwartz Score

## Sorumluluk

Karar destek aracı. EKG yorumu klinik bağlam + uzman onayı gerektirir. Hayati aritmilerde önce hasta, sonra hesap.
