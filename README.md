# شارت ومختبر المؤشرات — Binance USDT-M

صفحة واحدة (`index.html`) بدون أي بناء، تعرض شموع **عقود Binance USDT-M الدائمة (Perpetual Futures)** مباشرة من `fapi.binance.com` داخل المتصفح، مع 5 مؤشرات وباك تست فوري. واجهة عربية (RTL) تناسب الجوال.

- العملات: BTC, ETH, BNB, SOL, XRP, LINK, ADA, DOGE, DOT, LTC (مقابل USDT)
- المؤشرات: SuperTrend (ATR 10 · 4.0) · VWAP MeanRev (±2σ) · UT Bot (Key 2 · ATR 10) · Pivot ST (3 · 3.0 · ATR 10) · Hull Suite (HMA 55)
- الفواصل: 5m, 15m, 30m, 1h, 2h, 4h, 1d
- الاتجاه: الكل / لونق فقط / شورت فقط · العمولة: 0.05% / 0.02% / 0%
- النطاق: آخر 1000 شمعة (مباشر) أو آخر 90 يوم (جلب متعدد الصفحات)
- الباك تست: ATR بطريقة Wilder (RMA)، بدون نظر للمستقبل، الدخول/الخروج على افتتاح الشمعة التالية، الشمعة غير المغلقة لا تدخل في الحساب.
- الرسم: [TradingView Lightweight Charts](https://github.com/tradingview/lightweight-charts) v4.2.3

> أداة تعليمية وليست نصيحة مالية. إذا حجبت شبكتك أو الـ VPN الموقع `fapi.binance.com` ستظهر رسالة خطأ مع زر إعادة المحاولة.
