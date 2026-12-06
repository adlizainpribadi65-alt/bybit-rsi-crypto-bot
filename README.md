# Bybit & Binance Multi-Timeframe RSI/EMA Crypto Scanner Bot

Automated crypto market scanner berbasis **Python** dengan strategi **Triple EMA + RSI + Volume Surge Detection** dan notifikasi sinyal real-time ke **Telegram**.

---

## ✨ Fitur Utama

- **Multi-Timeframe Scanner:** Memantau 3 mode strategi (`15m`, `1h`, `4h`) secara paralel menggunakan `ThreadPoolExecutor`.
- **Triple EMA + RSI Filter:** Mendeteksi *Golden Cross* / *Death Cross* antar EMA cepat (`EMA 5`, `EMA 13`, `EMA 34`) dengan batas aman `RSI` (`RSI_MAX_BUY` / `RSI_MIN_SHORT`).
- **Volume Anomaly Detection:** Memvalidasi sinyal beli dengan lonjakan volume di atas rata-rata (`VOLUME_MA_PERIOD`, `VOLUME_SURGE_MULTIPLIER`).
- **Target TP & Stop Loss Otomatis:** Menghitung level `Stop Loss`, `TP 1`, `TP 2`, dan `TP Max` di setiap sinyal.
- **Notifikasi Telegram Real-Time:** Mengirim format sinyal masuk dan keluar langsung ke chat Telegram.

---

## 🏗️ Struktur Proyek

```text
bybit-rsi-crypto-bot/
├── bot.py             # Loop pemindaian multi-koin, kalkulasi EMA/RSI, & notifikasi Telegram
├── config.py          # Daftar simbol koin, parameter strategi, EMA, RSI, dan volume
├── test_tg.py         # Pengujian koneksi notifikasi Telegram
├── requirements.txt   # Dependensi (pybit, python-dotenv)
├── .env.example       # Template variabel environment
└── .gitignore
```

---

## 🚀 Cara Menjalankan

1. **Install dependensi:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Pastikan `requests` juga terpasang apabila belum ikut terinstall melalui `pybit`.)*

2. **Siapkan file `.env`:**
   Salin `.env.example` menjadi `.env`, lalu isi kredensial Telegram (dan API Key Bybit jika diperlukan):
   ```bash
   cp .env.example .env
   ```

3. **Uji notifikasi Telegram (opsional):**
   ```bash
   python test_tg.py
   ```

4. **Jalankan bot:**
   ```bash
   python bot.py
   ```

---

## ⚠️ Catatan

- Kredensial disimpan di `.env` dan **tidak boleh** di-commit ke repositori publik.
- Skrip ini merupakan alat bantu analisis & notifikasi sinyal (bukan saran investasi).
