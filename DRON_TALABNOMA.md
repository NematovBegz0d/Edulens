# ICHKI ISHLAR AKADEMIYASI LITSEYI
## DRON (FPV) YO'NALISHI BO'YICHA O'QUV XONASINI JIHOZLASH UCHUN ZARUR USKUNA, JIHOZ VA MATERIALLAR RO'YXATI

**Maqsad:** «TECHNO DRIVE — 2026» ochiq musobaqasining **Drone racing** (dronlar poygasi) va **Drone darts** yo'nalishlarida ishtirok etish hamda litseyda dron uchirish bo'yicha doimiy o'quv jarayonini yo'lga qo'yish.

**O'quvchilar soni:** 10 nafar o'quvchi + 1 nafar o'qituvchi

**Ta'lim shakli:** Nazariy + Kompyuter simulyatsiyasi + Amaliy mashg'ulot

---

## 1. UMUMIY YONDASHUV (NEGA AYNAN SHUNDAY?)

Dron uchirishni o'rgatishda eng to'g'ri va tejamkor yo'l — **3 bosqichli tizim**:

1. **Nazariy bosqich** — dron tuzilishi, aerodinamika, xavfsizlik qoidalari, musobaqa reglamenti.
2. **Simulyator bosqichi** — kompyuterda haqiqiy pult bilan uchirishni o'rganish. Bu bosqich **dronlarni sindirmasdan** o'quvchilarni tayyorlaydi (eng katta tejamkorlik shu yerda).
3. **Amaliy bosqich** — avval kichik (xona ichida xavfsiz) dronlar, keyin musobaqa darajasidagi 5 dyuymli va 7–10 dyuymli dronlar.

> ⚠️ Muhim: FPV dronlar tez-tez sinadi. Shuning uchun ro'yxatda **ehtiyot qismlar** va **ta'mirlash asboblari** alohida ko'zda tutilgan. Bularsiz o'quv jarayoni 1–2 haftada to'xtab qoladi.

---

## 2. NAZARIY MASHG'ULOTLAR UCHUN XONA JIHOZLARI

| № | Nomi | Soni | Izoh |
|---|------|------|------|
| 1 | Proyektor (yoki katta interaktiv ekran/TV 65"+) | 1 | Dars materiallari, video, reglamentni ko'rsatish uchun |
| 2 | Proyeksiya ekrani / doska | 1 | |
| 3 | Marker doska (flipchart) | 1 | Sxema va chizmalarni tushuntirish uchun |
| 4 | O'quvchi stollari | 6–10 | Har 1–2 o'quvchiga |
| 5 | Stullar | 12 | O'quvchi + o'qituvchi |
| 6 | Metall javon / shkaf (dron va batareyalarni saqlash) | 2 | Qulflanadigan bo'lishi shart |

---

## 3. KOMPYUTER (SIMULYATSIYA) BOSQICHI JIHOZLARI

**10 o'quvchi bir vaqtda** ishlashi kerak, shuning uchun **10 ta o'quvchi kompyuteri + 1 ta o'qituvchi kompyuteri = jami 11 ta** to'liq ish o'rni zarur.

FPV simulyatorlarida (Liftoff, Velocidrone, DRL Simulator, Uncrashed, TRYP FPV) eng muhim talab — **yuqori va barqaror kadrlar tezligi (FPS)** hamda **past kechikish (latency)**. Sababi: real FPV uchishda kechikish bo'lmaydi, simulyator ham o'quvchini shunga o'rgatishi kerak. Aks holda simulyatorda o'rgangan ko'nikma real uchishga mos kelmaydi.

### 3.1. Har bir kompyuterning to'liq tarkibi (1 ta ish o'rni)

| № | Komponent | Tavsiya etilgan parametr | Minimal parametr |
|---|-----------|--------------------------|------------------|
| 1 | **Protsessor (CPU)** | Intel Core i5-12400F / i5-13400F yoki AMD Ryzen 5 5600 (6 yadro / 12 oqim, 4.0+ GGs) | Core i5-10400F / Ryzen 5 3600 |
| 2 | **Protsessor sovutgichi** | Tower kuler (masalan, DeepCool AK400) | Stok (qutidagi) kuler |
| 3 | **Ona plata (Motherboard)** | Intel B660/B760 yoki AMD B550 (mos soket) | H610 / A520 |
| 4 | **Operativ xotira (RAM)** | 16 GB DDR4 3200 MHz (2×8 GB, dual channel) | 16 GB DDR4 2666 MHz |
| 5 | **Videokarta (GPU)** | NVIDIA GeForce RTX 4060 8 GB yoki RTX 3060 12 GB | RTX 3050 8 GB / GTX 1660 Super |
| 6 | **Disk (SSD)** | 1 TB NVMe M.2 SSD | 512 GB NVMe SSD |
| 7 | **Quvvat bloki (PSU)** | 650 W, 80+ Bronze sertifikatli | 550 W, 80+ |
| 8 | **Korpus (Case)** | ATX/mATX, yaxshi shamollatishli (2–3 ta kuler) | Standart ATX |
| 9 | **Operatsion tizim** | Windows 11 (64-bit) | Windows 10 (64-bit) |

> Bu konfiguratsiya 1080p (Full HD) ekranda FPV simulyatorlarini **120–144+ FPS** da yuqori grafika sozlamalarida muammosiz tortadi.

### 3.2. Monitor va periferiya (har bir ish o'rniga)

| № | Komponent | Tavsiya etilgan parametr | Izoh |
|---|-----------|--------------------------|------|
| 1 | **Monitor** | 24", Full HD (1920×1080), **144 Gs (Hz)**, IPS/Fast-VA, 1 ms | FPV uchun yuqori Gs **majburiy** — silliq va kechikishsiz tasvir |
| 2 | **Klaviatura + sichqoncha** | Oddiy simli to'plam | Menyu boshqaruvi uchun |
| 3 | **Quloqchin (garnitura)** | Mikrofonli | Dvigatel/parvoz tovushi orqali boshqaruvni his qilish; guruhda xalal bermaslik |
| 4 | **Stol + kreslo (kompyuter uchun)** | Mustahkam | Agar nazariy xona stollari mos kelmasa |

### 3.3. Boshqaruv va dastur

| № | Nomi | Soni | Izoh |
|---|------|------|------|
| 1 | **Radiopult (TX)** simulyatorga USB orqali ulanadi | 11 | 5-bo'limdagi pultlar ishlatiladi — alohida sim-pult olishga hojat yo'q |
| 2 | **Simulyator dasturi litsenziyasi** | 11 | Velocidrone / Liftoff / DRL Simulator — har bir kompyuterga 1 ta |

> 💡 **Tejamkorlik:** Amaliy uchish uchun olinadigan radiopult to'g'ridan-to'g'ri kompyuterga USB kabel orqali ulanib, simulyatorda ham ishlatiladi. Bitta pult ikkala maqsadga xizmat qiladi.

### 3.4. Tarmoq va qo'shimcha jihozlar (xona uchun, bittadan)

| № | Nomi | Soni | Izoh |
|---|------|------|------|
| 1 | Tarmoq kommutatori (switch, 16/24 portli) + internet | 1 | Dastur litsenziyasi va yangilanishlar uchun |
| 2 | Uzatma (setevoy filtr / UPS) | 11 | Elektr uzilishidan himoya |
| 3 | Tarmoq kabellari (RJ-45) | 11 | |

> ⚠️ **Elektr quvvati:** 11 ta gaming kompyuter + monitor bir vaqtda ishlaganda taxminan **3.5–4.5 kVt** quvvat sarflanadi. Xona elektr tarmog'i (rozetka liniyalari, avtomatlar) shu yukni ko'tarishi kerak — o'rnatishdan oldin elektrik bilan tekshiring.

### 3.5. SMETA — SIMULYATSIYA BOSQICHI (ANIQ RAQAMLAR)

> Narxlar — 2026-yil holatidagi **taxminiy bozor narxlari**. Kurs: **1 USD ≈ 13 000 so'm**. Yakuniy narx yetkazib beruvchi, brend va kursga qarab o'zgaradi.

#### A) Bitta kompyuter (sistemnik) tarkibi va narxi

| № | Komponent | Tavsiya model | Narxi (USD) | Narxi (so'm) |
|---|-----------|---------------|------------:|-------------:|
| 1 | Protsessor (CPU) | Intel Core i5-12400F | 145 | 1 885 000 |
| 2 | Sovutgich | DeepCool AK400 | 30 | 390 000 |
| 3 | Ona plata | B660 / B760 (mATX) | 120 | 1 560 000 |
| 4 | Operativ xotira | 16 GB DDR4 3200 (2×8) | 45 | 585 000 |
| 5 | Videokarta (GPU) | RTX 4060 8 GB | 320 | 4 160 000 |
| 6 | SSD | 1 TB NVMe M.2 | 65 | 845 000 |
| 7 | Quvvat bloki | 650 W 80+ Bronze | 60 | 780 000 |
| 8 | Korpus | ATX/mATX (shamollatishli) | 50 | 650 000 |
| 9 | Windows 11 (litsenziya) | 64-bit | 130 | 1 690 000 |
| | **JAMI (1 sistemnik)** | | **965** | **12 545 000** |

#### B) Bitta to'liq ish o'rni (workstation)

| № | Element | Narxi (USD) | Narxi (so'm) |
|---|---------|------------:|-------------:|
| 1 | Sistemnik (yuqoridagi A jadval) | 965 | 12 545 000 |
| 2 | Monitor 24" Full HD 144 Gs IPS | 150 | 1 950 000 |
| 3 | Klaviatura + sichqoncha (simli) | 22 | 286 000 |
| 4 | Quloqchin (mikrofonli) | 28 | 364 000 |
| 5 | UPS (uzluksiz quvvat manbai) | 70 | 910 000 |
| 6 | Radiopult (TX, ELRS) — sim + amaliyot | 70 | 910 000 |
| 7 | Simulyator litsenziyasi (Velocidrone/Liftoff) | 20 | 260 000 |
| | **JAMI (1 ish o'rni)** | **1 325** | **17 225 000** |

#### C) UMUMIY SMETA — 11 ta ish o'rni + umumiy jihozlar

| № | Nomi | Soni | Birlik narxi (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|-------------------:|-----------:|------------:|
| 1 | To'liq ish o'rni (B jadval) | 11 | 1 325 | 14 575 | 189 475 000 |
| 2 | Tarmoq kommutatori (switch, 16-port) | 1 | 60 | 60 | 780 000 |
| 3 | Tarmoq kabellari (RJ-45) | 11 | 3 | 33 | 429 000 |
| | **UMUMIY JAMI** | | | **≈ 14 668** | **≈ 190 684 000** |

> 💡 **Tejamkor variant:** Agar byudjet cheklangan bo'lsa, videokartani RTX 3050'ga (~$230), Windows'ni bepul Linux'ga, UPS'ni oddiy setevoy filtrga (~$12) almashtirib, har bir ish o'rni narxini **~$1 050 (≈ 13.6 mln so'm)** ga tushirish mumkin. Bunda 11 ta ish o'rni ≈ **$11 600 (≈ 150 mln so'm)** bo'ladi.

> ⚠️ Radiopult (6-qator) bir vaqtning o'zida amaliy uchish uchun ham ishlatiladi — alohida sotib olinmaydi, ya'ni bu xarajat ikki yo'nalishga umumiy.

---

## 4. AMALIY MASHG'ULOT — DRONLAR

> Narxlar — 2026-yil holatidagi **taxminiy bozor narxlari** (USD). Kurs: **1 USD ≈ 13 000 so'm**.

### 4.1. Boshlang'ich (xona ichida xavfsiz) dronlar — Tinywhoop

Xonada, yopiq joyda xavfsiz uchish va boshlang'ich ko'nikma uchun (kichik, yengil, shikast yetkazmaydigan).

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | Tinywhoop FPV dron (65–75 mm, himoya ramkali) | 6 | 100 | 600 | 7 800 000 |
| | **Bo'lim jami (4.1)** | | | **600** | **7 800 000** |

### 4.2. Musobaqa uchun — Drone Racing (5 dyuymli)

«Drone racing» yo'nalishi reglamentiga muvofiq **5 dyuymli** poyga dronlari.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | 5 dyuymli FPV poyga droni (yig'ilgan, BNF, analog) | 4 | 300 | 1 200 | 15 600 000 |
| 2 | 5 dyuymli zaxira ramka (frame) | 4 | 30 | 120 | 1 560 000 |
| | **Bo'lim jami (4.2)** | | | **1 320** | **17 160 000** |

### 4.3. Musobaqa uchun — Drone Darts (7–10 dyuymli)

«Drone darts» reglamentiga muvofiq **7–10 dyuymli** dron va yuk ilib oluvchi mexanizm.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | 7–10 dyuymli FPV dron (ko'taruvchanligi yuqori, BNF) | 2 | 450 | 900 | 11 700 000 |
| 2 | Yuk ilib olish mexanizmi (servo/elektromagnit ilgak) | 4 | 30 | 120 | 1 560 000 |
| 3 | Halqali yuk maketlari (mashq uchun) | 10 | 5 | 50 | 650 000 |
| | **Bo'lim jami (4.3)** | | | **1 070** | **13 910 000** |

> **DRONLAR JAMI (4.1 + 4.2 + 4.3): ≈ $2 990 ≈ 38 870 000 so'm**

---

## 5. BOSHQARUV VA KO'RISH JIHOZLARI (RADIOPULT VA KO'ZOYNAK)

> Narxlar — 2026-yil taxminiy bozor narxlari. Kurs: **1 USD ≈ 13 000 so'm**.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | Radiopult — TX (ELRS protokolli) | 11 | — | 0* | 0* |
| 2 | FPV ko'zoynagi (goggles) | 6 | 150 | 900 | 11 700 000 |
| 3 | FPV monitor (kuzatuv uchun) | 2 | 80 | 160 | 2 080 000 |
| 4 | Pult batareyalari + zaryadlagich (to'plam) | 1 | 30 | 30 | 390 000 |
| | **BO'LIM JAMI (5)** | | | **≈ 1 090** | **≈ 14 170 000** |

> \* **Radiopult** simulyatsiya smetasida (3.5-bo'lim, B jadval) hisoblangan — bitta pult ham simulyator, ham amaliy uchish uchun ishlatiladi, shuning uchun bu yerda takror sanalmaydi.

---

## 6. BATAREYA (AKKUMULYATOR) VA ZARYADLASH TIZIMI

FPV uchishda vaqtning ko'p qismi batareya zaryadlashga ketadi. Yetarli batareya bo'lmasa, mashg'ulot to'xtaydi.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | Tinywhoop batareya (1S, 300–450 mAh) | 30 | 3.5 | 105 | 1 365 000 |
| 2 | Tinywhoop zaryadlagich (1S, 6-portli) | 2 | 25 | 50 | 650 000 |
| 3 | LiPo batareya — 5" dron (6S, 1300 mAh) | 20 | 25 | 500 | 6 500 000 |
| 4 | LiPo batareya — 7–10" dron (6S, katta sig'im) | 8 | 48 | 384 | 4 992 000 |
| 5 | Ko'p kanalli LiPo zaryadlagich (charger) | 2 | 75 | 150 | 1 950 000 |
| 6 | Quvvat manbai (Power Supply, charger uchun) | 2 | 50 | 100 | 1 300 000 |
| 7 | LiPo xavfsizlik sumkasi (yong'inga chidamli) | 6 | 10 | 60 | 780 000 |
| 8 | Batareya tekshirgich (lipo checker/alarm) | 4 | 5 | 20 | 260 000 |
| | **BATAREYA TIZIMI JAMI** | | | **≈ 1 369** | **≈ 17 797 000** |

---

## 7. EHTIYOT QISMLAR (RASXOD MATERIALLARI)

> Bu eng muhim bo'limlardan biri — dronlar sinadi, qismlar almashtiriladi.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | Propeller (5", 4 donali to'plam) | 30 to'plam | 2.5 | 75 | 975 000 |
| 2 | Propeller (7–10", to'plam) | 15 to'plam | 5 | 75 | 975 000 |
| 3 | Motor (5" dron, 2207 sinf) | 8 | 20 | 160 | 2 080 000 |
| 4 | Motor (7–10" dron) | 4 | 28 | 112 | 1 456 000 |
| 5 | ESC (4-in-1 quvvat platasi) | 4 | 50 | 200 | 2 600 000 |
| 6 | Flight Controller (FC) | 4 | 50 | 200 | 2 600 000 |
| 7 | FPV kamera | 6 | 25 | 150 | 1 950 000 |
| 8 | VTX (video uzatgich) + antenna | 6 | 30 | 180 | 2 340 000 |
| 9 | Qabul qilgich (ELRS receiver) | 6 | 18 | 108 | 1 404 000 |
| 10 | Simlar, konnektorlar (XT60/XT30), termousadka (to'plam) | 1 | 50 | 50 | 650 000 |
| | **EHTIYOT QISMLAR JAMI** | | | **≈ 1 310** | **≈ 17 030 000** |

---

## 8. TA'MIRLASH VA YIG'ISH ASBOBLARI

> Narxlar — 2026-yil taxminiy bozor narxlari. Kurs: **1 USD ≈ 13 000 so'm**.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | Kavsharlash stansiyasi (soldering station) | 2 | 50 | 100 | 1 300 000 |
| 2 | Kavsharlash simi (qalay) va flyus (to'plam) | 1 | 20 | 20 | 260 000 |
| 3 | Otvyortkalar to'plami (precision, hex H1.5/H2/H2.5) | 4 | 15 | 60 | 780 000 |
| 4 | Kusachki, pintset, plyoskogubsi (to'plam) | 4 | 15 | 60 | 780 000 |
| 5 | Multimetr | 2 | 25 | 50 | 650 000 |
| 6 | "Uchinchi qo'l" (PCB ushlagich) + lupa | 2 | 15 | 30 | 390 000 |
| 7 | Termoyelim (hot glue) pistoleti | 2 | 10 | 20 | 260 000 |
| 8 | Smoke-stopper / USB-C kabellar (sozlash uchun) | 6 | 5 | 30 | 390 000 |
| | **ASBOBLAR JAMI** | | | **≈ 370** | **≈ 4 810 000** |

---

## 9. XAVFSIZLIK JIHOZLARI

> Narxlar — 2026-yil taxminiy bozor narxlari. Kurs: **1 USD ≈ 13 000 so'm**.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | Himoya to'ri (safety net) + ustunlar — amaliy maydon | 1 to'plam | 1 000 | 1 000 | 13 000 000 |
| 2 | Yong'in o'chirgich (LiPo uchun, sinfli) | 2 | 40 | 80 | 1 040 000 |
| 3 | Himoya ko'zoynaklari (jarohatdan) | 12 | 5 | 60 | 780 000 |
| 4 | Birinchi tibbiy yordam quticha (aptechka) | 1 | 30 | 30 | 390 000 |
| | **XAVFSIZLIK JAMI** | | | **≈ 1 170** | **≈ 15 210 000** |

> ⚠️ Himoya to'ri narxi maydon o'lchami (15×15×5 m taxminiy) va materialga qarab sezilarli o'zgaradi — aniq narx o'lchovdan keyin belgilanadi.

---

## 10. MUSOBAQA MASHQI UCHUN INVENTAR (TRASSA)

> Narxlar — 2026-yil taxminiy bozor narxlari. Kurs: **1 USD ≈ 13 000 so'm**.

| № | Nomi | Soni | Birlik (USD) | Jami (USD) | Jami (so'm) |
|---|------|-----:|------------:|-----------:|------------:|
| 1 | FPV poyga darvozalari (gates) | 6 | 40 | 240 | 3 120 000 |
| 2 | Poyga bayroqchalari / to'siqlar (flags) | 6 | 10 | 60 | 780 000 |
| 3 | Nishon maketi (Drone darts, R=10 m belgili) | 1 | 50 | 50 | 650 000 |
| | **TRASSA JAMI** | | | **≈ 350** | **≈ 4 550 000** |

---

## 11. AMALIY MASHG'ULOT JOYI (MUHIM MASALA)

Hozircha amaliy mashg'ulot uchun joy yo'qligi sababli quyidagi variantlardan biri tanlanishi kerak:

**A-variant (eng yaxshi): Yopiq himoya to'ri bilan o'ralgan maydon (FPV netting).**
- O'lchami: kamida 15 × 15 × 5 m (bo'sh zal, sport zali yoki angar).
- To'rt tomoni va usti himoya to'ri bilan o'raladi — dron tashqariga uchib chiqmaydi, atrofdagilarga xavf bo'lmaydi.
- Litseyning bo'sh sport zali yoki ombor xonasini moslashtirsa bo'ladi.

**B-variant: Ochiq maydon (hovli/stadion chekkasi).**
- Atrofda odam bo'lmagan, elektr simlaridan uzoq joy.
- Ob-havoga bog'liq, shamol va yomg'irda mashg'ulot bo'lmaydi.

> Tavsiya: Boshlang'ich mashg'ulotlar (Tinywhoop) **mavjud o'quv xonasida** o'tkazilishi mumkin. 5" va 7–10" dronlar uchun esa **A-variant** (himoya to'ri bilan o'ralgan zal) ajratilishini so'rash maqsadga muvofiq.

---

## 12. UMUMIY XULOSA VA YAKUNIY SMETA (BOSHLIQLAR UCHUN)

Litseyda dron yo'nalishini yo'lga qo'yish va «TECHNO DRIVE — 2026» musobaqasida ishtirok etish uchun barcha bo'limlar bo'yicha jamlangan yakuniy smeta:

| № | Bo'lim | Jami (USD) | Jami (so'm) |
|---|--------|-----------:|------------:|
| 2 | Nazariy xona jihozlari | **Mavjud (0)** | **Mavjud (0)** |
| 3 | Simulyatsiya — 11 ta ish o'rni (kompyuter + monitor + UPS + pult + dastur) | 14 668 | 190 684 000 |
| 4 | Dronlar (Tinywhoop, 5", 7–10" + ilgak) | 2 990 | 38 870 000 |
| 5 | Boshqaruv va ko'rish (FPV ko'zoynak, monitor) | 1 090 | 14 170 000 |
| 6 | Batareya va zaryadlash tizimi | 1 369 | 17 797 000 |
| 7 | Ehtiyot qismlar | 1 310 | 17 030 000 |
| 8 | Ta'mirlash va yig'ish asboblari | 370 | 4 810 000 |
| 9 | Xavfsizlik jihozlari (himoya to'ri va h.k.) | 1 170 | 15 210 000 |
| 10 | Musobaqa trassasi inventari | 350 | 4 550 000 |
| | **LOYIHA UMUMIY NARXI** | **≈ 23 317** | **≈ 303 121 000** |

> 💡 **Tejamkor variant:** Simulyatsiya kompyuterlarini arzonroq konfiguratsiyada (RTX 3050 + Linux + setevoy filtr) olib, loyiha umumiy narxini **≈ $20 300 (≈ 264 mln so'm)** ga tushirish mumkin.

### Loyihaning asosiy tarkibi qisqacha:
1. **Nazariy bosqich** — xona va jihozlar sizda mavjud (qo'shimcha xarajat yo'q).
2. **Simulyatsiya bosqichi** — 10 o'quvchi + 1 o'qituvchi uchun 11 ta to'liq ish o'rni.
3. **Amaliy bosqich** — 6 ta boshlang'ich (Tinywhoop), 4 ta 5" poyga, 2 ta 7–10" darts droni.
4. **Boshqaruv/ko'rish** — radiopult (sim bilan umumiy) va FPV ko'zoynaklar.
5. **Uzluksizlik** — batareya, zaryadlash, ehtiyot qismlar va ta'mirlash asboblari.
6. **Xavfsizlik** — himoya to'ri bilan o'ralgan amaliy maydon, yong'in xavfsizligi.
7. **Musobaqa tayyorgarligi** — poyga darvozalari va nishon maketi.

### Eslatma (narxlar haqida)
Barcha narxlar — 2026-yil holatidagi **taxminiy bozor narxlari** (kurs: 1 USD ≈ 13 000 so'm). Yakuniy narxlar yetkazib beruvchi, brend, model va valyuta kursiga qarab o'zgaradi. Boshliqlar ma'qullagach, har bir bo'lim bo'yicha **aniq tijorat taklifi (KP)** asosida rasmiy smeta tasdiqlanadi.

---

*Tayyorladi: ______________________ (dron yo'nalishi o'qituvchisi)*
*Sana: 2026-yil ____________*
