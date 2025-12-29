# QuantumScalpVortex v1.00 🌪️

**Professional 3-Layer Scalping System untuk MetaTrader 5**  
*Order Flow + Momentum Convergence + Market Microstructure*

*(Visual di atas adalah contoh chart MT5 scalping premium dengan arrows, zones, Vortex lines, dan dashboard pro – tampilan QuantumScalpVortex bakal mirip banget, lengkap dengan liquidity zones biru/merah, micro trendlines, dan panel risk management!)*

### Deskripsi
**QuantumScalpVortex** adalah indikator scalping ultra-cepat yang menggabungkan **tiga layer konfirmasi** untuk entry presisi tinggi:

1. **Order Flow Layer** → Estimasi imbalance bid/ask + volume spike detection
2. **Momentum Convergence** → Vortex Indicator + ultra-fast RSI(3) + Volume-Weighted MACD
3. **Market Microstructure** → Liquidity pool detection (round numbers) + stop hunt pattern + micro trendlines

Sinyal hanya muncul saat **multi-konfirmasi** (vortex direction, RSI extreme, volume explosion, liquidity touch, spread/session optimal). Cocok banget buat scalping agresif di M1-M5 pada pair major, gold, atau indices selama session aktif.

### Fitur Killer
- **Vortex Lines** (VI+ DodgerBlue • VI- OrangeRed) untuk micro trend
- **High-Probability Arrows** (Lime/Red diamond) dengan strength label (%)
- **Liquidity Zones** (semi-transparent rectangles + labels) di round numbers terdekat
- **Micro Trendlines** otomatis dari swing points
- **Stop Hunt Detection** untuk reversal setelah fakeout
- **Professional Dashboard** (dark theme):
  - Market Microstructure (price, spread ✓/✗, session)
  - Signal Matrix dengan strength bar & confirmation checklist
  - Liquidity Levels (support/resistance strength)
  - Risk Management: Auto lot calc, SL/TP levels, RR ratio
- Filter spread & session untuk hindari choppy market

### Cara Generate Sinyal
**BUY Signal** 🟢  
- VI+ > VI- (micro uptrend)  
- RSI(3) cross up dari oversold atau <30  
- Volume spike > threshold  
- Price touch support liquidity atau stop hunt bullish  
- Spread & session OK  

**SELL Signal** 🔴  
- VI- > VI+ (micro downtrend)  
- RSI(3) cross down dari overbought atau >70  
- Volume spike > threshold  
- Price touch resistance liquidity atau stop hunt bearish  
- Spread & session OK  

Strength dihitung dari jumlah konfirmasi (max 100%).

### Parameter yang Bisa Di-Tune
| Group | Parameter | Default | Keterangan |
|-------|-----------|---------|------------|
| **Core** | RSI Period | 3 | Super fast momentum |
| | Volume Spike (%) | 200 | Minimal kenaikan volume |
| | Vortex Period | 14 | Micro trend sensitivity |
| | Liquidity Zone (pips) | 5 | Lebar zone round number |
| **Filters** | Max Spread (pips) | 3 | Hindari high spread |
| | Session Hours (GMT) | 8-16 | London/NY overlap |
| | RSI Levels | 20/80/25/75 | Oversold/overbought thresholds |
| **Risk** | SL/TP Pips | 15/15/30 | Default levels |
| | Risk % | 1.0 | Auto lot calculation |
| **Visual** | Show Zones/Trendlines/Dashboard | true | Toggle elemen |

### Instalasi
1. Download `QuantumScalpVortex.mq5`
2. Copy ke folder `MQL5/Indicators`
3. Restart MT5 atau refresh Navigator
4. Drag ke chart M1/M5
5. Atur parameter & nikmati scalping presisi!

### Disclaimer
Indikator ini untuk edukasi & analisis teknikal.  
**Tidak ada jaminan profit**. Scalping berisiko tinggi – gunakan money management ketat, backtest dulu, dan trade hanya di akun demo sampai profitable.

### Author
© 2025 M4DI~UciH4 | Elite Algorithm Architect  
GitHub: [@RizkyEvory](https://github.com/RizkyEvory)

Kasih **Star** ⭐ kalau suka bro!  
Feedback atau request fitur? Buka Issue aja!

**Scalp Fast, Win Big! ⚡💰**
