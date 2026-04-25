# AXBOROT XAVFSIZLIGI VA KIBERXAVFSIZLIK (Introduction)

## MUNDARIJA

1. [Kirish](#kirish)
2. [Axborot xavfsizligi](#1-axborot-xavfsizligi)
   - 1.1. Tushuncha va ta'rifi
   - 1.2. Axborotning ko'rinishlari va himoya ob'ektlari
   - 1.3. CIA triadasi — fundamental xususiyatlar
   - 1.4. Qo'shimcha xususiyatlar
3. [Kiberxavfsizlik](#2-kiberxavfsizlik)
   - 2.1. Tushuncha va ta'rifi
   - 2.2. Himoya ob'ektlari va kiberbo'shliq
   - 2.3. Asosiy tahdidlar
   - 2.4. Kiberxavfsizlikning yo'nalishlari
   - 2.5. Xalqaro standartlar va metodologiyalar
4. [Axborot xavfsizligi va kiberxavfsizlik o'rtasidagi farqlar](#3-axborot-xavfsizligi-va-kiberxavfsizlik-otasidagi-farqlar)
   - 3.1. Asosiy konseptual qoida
   - 3.2. Himoya ob'ekti bo'yicha farq
   - 3.3. Tahdidlar turi bo'yicha farq
   - 3.4. Qo'llaniladigan choralar bo'yicha farq
   - 3.5. Mas'uliyat sohalari bo'yicha farq
   - 3.6. Faoliyat tabiati bo'yicha farq
   - 3.7. Amaliy misollar
5. [Xulosa](#4-xulosa)

---

## KIRISH

Zamonaviy axborot jamiyatida axborot eng muhim resurslardan biriga aylangan. Davlat boshqaruvi, tijorat faoliyati, ilmiy tadqiqotlar, shaxsiy hayot — barchasi axborotni qayta ishlash, saqlash va uzatish jarayonlariga bog'liq. Shu sababli axborotni himoya qilish masalasi har qachongidan ham dolzarbroqdir.

Amaliyotda **"axborot xavfsizligi"** va **"kiberxavfsizlik"** atamalari ko'pincha bir xil ma'noda ishlatiladi. Ammo bu ikki tushuncha o'rtasida muhim metodologik va amaliy farqlar mavjud bo'lib, ularni tushunmaslik xavfsizlikni ta'minlashda jiddiy bo'shliqlarga olib kelishi mumkin.

Ushbu o'quv qo'llanmaning maqsadi — talabalar, mutaxassislar va keng kitobxonlar uchun bu ikki sohaning aniq ta'riflarini berish, ularning o'ziga xos xususiyatlarini ochib berish va o'rtasidagi farqlarni izchil tarzda tushuntirib berishdir.

---

## 1. AXBOROT XAVFSIZLIGI

### 1.1. Tushuncha va ta'rifi

**Axborot xavfsizligi (AX)** — bu axborot va uni qo'llab-quvvatlovchi infratuzilmaning tabiiy yoki sun'iy, tasodifiy yoki qasddan ta'sirlardan himoyalangan holatidir. Bunday ta'sirlar axborot munosabatlari sub'ektlariga, jumladan axborot egalari va foydalanuvchilariga yo'l qo'yib bo'lmaydigan zarar yetkazishi mumkin.

**Axborotni himoya qilish** — bu himoyalanuvchi axborotning sizib chiqishini, unga ruxsatsiz va nomaqsadli ta'sirlarni oldini olishga qaratilgan faoliyatdir.

Axborot xavfsizligi tushunchasini tushunish uchun uning quyidagi asosiy belgilarini ajratib ko'rsatish lozim:

- **Holat sifatida** — bu himoyalanganlik darajasi, ya'ni tahdidlarga qarshi turish qobiliyati;
- **Faoliyat sifatida** — bu xavfsizlikni ta'minlashga yo'naltirilgan amaliy choralar majmui;
- **Tizim sifatida** — bu axborot, infratuzilma va sub'ektlar o'rtasidagi munosabatlarning kompleks tizimi.

### 1.2. Axborotning ko'rinishlari va himoya ob'ektlari

Axborot xavfsizligining muhim xususiyati shundaki, u axborotni uning **barcha ko'rinishlarida** qamrab oladi:

| Ko'rinish | Tavsif | Misollar |
|-----------|--------|----------|
| **Raqamli** | Elektron shakldagi axborot | Elektron hujjatlar, ma'lumotlar bazalari, fayllar, dasturiy ta'minot |
| **Qog'oz** | Bosma yoki yozma shakldagi axborot | Hujjatlar, arxivlar, chop etilgan nusxalar, qo'lyozmalar |
| **Og'zaki** | Tovush orqali uzatiladigan axborot | Muzokaralar, telefon suhbatlari, chiqishlar, ma'ruzalar |
| **Vizual** | Ko'rinish orqali idrok etiladigan axborot | Tasvirlar, video yozuvlar, monitor ekranlari, sxemalar |

**Muhim qoida:** Axborot xavfsizligida himoya ob'ekti faqat axborotning o'zi emas, balki uni **qayta ishlash, saqlash va uzatish muhitidir** ham. Bu muhitga texnik vositalar, dasturiy ta'minot, xodimlar, binolar va aloqa kanallari kiradi.

### 1.3. CIA triadasi — fundamental xususiyatlar

Axborot xavfsizligi xalqaro miqyosda qabul qilingan uchta fundamental xususiyatga — **CIA triadasiga** asoslanadi. Bu nom inglizcha so'zlarning bosh harflaridan kelib chiqqan: **C**onfidentiality, **I**ntegrity, **A**vailability.

```
                   CIA TRIADASI
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
  Confidentiality  Integrity      Availability
   (Maxfiylik)    (Yaxlitlik)     (Mavjudlik)
```

#### 1.3.1. Maxfiylik (Confidentiality)

Maxfiylik — axborotga faqat vakolatli shaxslar kira olishini ta'minlash. Maxfiylikning buzilishi bu axborotning ruxsatsiz oshkor qilinishi yoki uchinchi shaxslar tomonidan o'qib olinishidir.

**Buzilish misollari:**
- Maxfiy hujjatning yo'qolishi yoki o'g'irlanishi;
- Ma'lumotlar bazasiga ruxsatsiz kirish;
- Aloqa kanalini tutib olish.

**Ta'minlash usullari:** shifrlash, kirishni boshqarish, autentifikatsiya, jismoniy xavfsizlik.

#### 1.3.2. Yaxlitlik (Integrity)

Yaxlitlik — axborotning to'liqligini, aniqligini va o'zgartirilmaganligini ta'minlash. Yaxlitlikning buzilishi bu axborotning ruxsatsiz tarzda o'zgartirilishi, qisman yoki to'liq yo'q qilinishidir.

**Buzilish misollari:**
- Hujjatdagi ma'lumotlarning soxtalashtirilishi;
- Ma'lumotlar bazasidagi yozuvlarning o'zgartirilishi;
- Dasturiy ta'minotga zararli kod kiritilishi.

**Ta'minlash usullari:** elektron raqamli imzo, xesh-funksiyalar, kontrol summalar, versiyalar boshqaruvi.

#### 1.3.3. Mavjudlik (Availability)

Mavjudlik — vakolatli shaxslarga axborot va xizmatlarga o'z vaqtida va uzluksiz kirishni ta'minlash. Mavjudlikning buzilishi bu axborotga yoki xizmatga kirish imkoniyatining yo'qolishi yoki cheklanishidir.

**Buzilish misollari:**
- DDoS-hujumlar natijasida saytning ishdan chiqishi;
- Server yoki tarmoq jihozlarining buzilishi;
- Tabiiy ofatlar tufayli ma'lumot markazining yo'q qilinishi.

**Ta'minlash usullari:** zaxira nusxalash, klasterlash, yuk muvozanati, halokatga qarshi rejalashtirish.

### 1.4. Qo'shimcha xususiyatlar

CIA triadasidan tashqari, zamonaviy axborot xavfsizligi nazariyasida quyidagi qo'shimcha xususiyatlar ham ko'rib chiqiladi:

| Xususiyat | Ingliz tilida | Mazmuni |
|-----------|---------------|---------|
| **Haqiqiylik** | Authenticity | Axborot manbai va sub'ektning haqiqiyligini tasdiqlash |
| **Voz kechmaslik** | Non-repudiation | Sub'ektning bajargan harakatlardan voz kecha olmasligi |
| **Hisobotlilik** | Accountability | Har bir harakatni aniq sub'ektga bog'lay olish imkoniyati |

---

## 2. KIBERXAVFSIZLIK

### 2.1. Tushuncha va ta'rifi

**Kiberxavfsizlik** — bu kiberbo'shliqda raqamli hujumlardan, shikastlanishdan yoki ruxsatsiz tarmoqqa kirishlardan qurilmalar, dasturlar va ma'lumotlarni himoya qilish uchun mo'ljallangan usullar, texnologiyalar va jarayonlar majmuidir.

**ISO/IEC 27032** xalqaro standartiga muvofiq, kiberxavfsizlik — bu kiberbo'shliqda axborotning maxfiyligi, yaxlitligi va mavjudligini saqlash. Bunda **kiberbo'shliq** internet va boshqa raqamli tarmoqlardagi odamlar, dasturiy ta'minot va xizmatlarning murakkab o'zaro ta'siri sifatida qaraladi.

Kiberxavfsizlikning muhim xususiyatlari:

- U **faqat raqamli muhitga** qaratilgan;
- U **operativ-taktik** xarakterga ega;
- U **texnik vositalar**ga ko'proq tayanadi;
- U **tezkor tahdidlar** bilan ishlaydi.

### 2.2. Himoya ob'ektlari va kiberbo'shliq

Kiberxavfsizlik himoya ob'ektlari sifatida quyidagi raqamli aktivlarni qamrab oladi:

| Ob'ekt | Tavsif |
|--------|--------|
| **Kompyuter tarmoqlari** | LAN, WAN, internet, korporativ tarmoqlar |
| **Serverlar va ish stansiyalari** | Ma'lumot markazlari, foydalanuvchi qurilmalari |
| **Mobil qurilmalar** | Smartfon, planshet, noutbuk |
| **Bulutli xizmatlar** | IaaS, PaaS, SaaS yechimlari |
| **IoT qurilmalari** | Aqlli uy, sanoat sensorlari, tibbiy qurilmalar |
| **Sanoat boshqaruv tizimlari** | SCADA, ICS, PLC tizimlari |
| **Veb-ilovalar va API** | Brauzerda ishlovchi xizmatlar, mobil ilovalar |
| **Ma'lumotlar bazalari** | SQL, NoSQL, ma'lumotlar omborlari |

### 2.3. Asosiy tahdidlar

Kiberxavfsizlik kurashadigan asosiy tahdidlar quyidagi toifalarga bo'linadi:

#### 2.3.1. Zararli dasturiy ta'minot (Malware)

| Turi | Tavsifi |
|------|---------|
| **Viruslar** | Boshqa fayllarga biriktirilib, o'z-o'zidan tarqaladi |
| **Qurtlar (Worms)** | Mustaqil tarqaluvchi va ko'payuvchi dastur |
| **Troyanlar** | Foydali dastur sifatida niqoblanadi, lekin zararli amallar bajaradi |
| **Ransomware** | Fayllarni shifrlab, qutqaruv puli talab qiladi |
| **Spyware** | Foydalanuvchini yashirin kuzatadi |
| **Rootkit** | Operatsion tizim darajasida yashirinadi |

#### 2.3.2. Tarmoq hujumlari

| Hujum turi | Tavsifi |
|------------|---------|
| **DDoS** | Distributed Denial of Service — xizmatni ishdan chiqarish |
| **MITM** | Man-in-the-Middle — aloqa kanalini tutib olish |
| **IP-spufing** | Soxta IP-manzil ostida hujum qilish |
| **DNS-poisoning** | DNS-serverlar javoblarini buzish |
| **ARP-spufing** | Lokal tarmoqda ARP-jadvallarni buzish |

#### 2.3.3. Ilovalar darajasidagi hujumlar

| Hujum turi | Tavsifi |
|------------|---------|
| **SQL-injection** | Ma'lumotlar bazasiga zararli so'rov kiritish |
| **XSS** | Cross-Site Scripting — saytga zararli skript joylash |
| **CSRF** | Cross-Site Request Forgery — foydalanuvchi vakolatini suiiste'mol qilish |
| **Buffer overflow** | Xotira to'lib ketishi orqali kod bajarish |

#### 2.3.4. Inson omiliga asoslangan hujumlar

| Hujum turi | Tavsifi |
|------------|---------|
| **Phishing** | Soxta xat va saytlar orqali ma'lumot olish |
| **Spear phishing** | Aniq shaxsga yo'naltirilgan phishing |
| **Vishing** | Ovozli aloqa orqali firibgarlik |
| **Smishing** | SMS-xabar orqali firibgarlik |
| **Ijtimoiy muhandislik** | Inson psixologiyasini ekspluatatsiya qilish |

#### 2.3.5. Ilg'or va kompleks tahdidlar

| Tahdid turi | Tavsifi |
|-------------|---------|
| **APT** | Advanced Persistent Threat — uzoq muddatli maqsadli hujumlar |
| **Supply chain attack** | Ta'minot zanjiri orqali hujum qilish |
| **Zero-day** | Hali ma'lum bo'lmagan zaifliklardan foydalanish |
| **Insider threat** | Tashkilot ichidagi xodimlar tomonidan tahdid |

### 2.4. Kiberxavfsizlikning yo'nalishlari

Kiberxavfsizlik bir necha o'ziga xos yo'nalishlarni o'z ichiga oladi:

| Yo'nalish | Inglizcha nomi | Mazmuni |
|-----------|----------------|---------|
| **Tarmoq xavfsizligi** | Network Security | Tarmoq trafigini va aloqa kanallarini himoya qilish |
| **Ilovalar xavfsizligi** | Application Security | Dasturiy ta'minotni xavfsiz ishlab chiqish va himoya qilish |
| **Oxirgi nuqtalar xavfsizligi** | Endpoint Security | Foydalanuvchi qurilmalarini himoya qilish |
| **Bulutli xavfsizlik** | Cloud Security | Bulutli infratuzilma va xizmatlarni himoya qilish |
| **Operatsion texnologiyalar xavfsizligi** | OT Security | Sanoat tizimlari va SCADA-ni himoya qilish |
| **Identifikatsiya va kirishni boshqarish** | IAM | Foydalanuvchilar va ularning huquqlarini boshqarish |
| **Insidentlarga javob berish** | Incident Response | Hujumlarga tezkor javob berish va tiklash |
| **Monitoring** | SOC, SIEM | Uzluksiz kuzatuv va voqealarni tahlil qilish |
| **Zaifliklarni boshqarish** | Vulnerability Management | Tizim zaifliklarini aniqlash va bartaraf etish |
| **Tahdidlarni razvedkasi** | Threat Intelligence | Tahdidlar haqida ma'lumot to'plash va tahlil qilish |
| **Raqamli forensika** | Digital Forensics | Kiberhujumlarni tergov qilish |
| **Pentest** | Penetration Testing | Tizimning himoyasini sinab ko'rish |

### 2.5. Xalqaro standartlar va metodologiyalar

Kiberxavfsizlikni amaliyotda joriy etishda quyidagi xalqaro standartlar va metodologiyalar yetakchi rol o'ynaydi:

| Standart | Tashkilot | Mazmuni |
|----------|-----------|---------|
| **NIST Cybersecurity Framework** | AQSh NIST | Kiberxavfsizlikni boshqarish bo'yicha keng tarqalgan metodologiya |
| **ISO/IEC 27032** | ISO | Kiberxavfsizlik bo'yicha xalqaro standart |
| **ISO/IEC 27001** | ISO | Axborot xavfsizligini boshqarish tizimi |
| **MITRE ATT&CK** | MITRE | Hujumchilar taktikasi va texnikasi bilimlar bazasi |
| **CIS Controls** | CIS | Kiberxavfsizlik bo'yicha 18 ta asosiy nazorat chorasi |
| **OWASP Top 10** | OWASP | Veb-ilovalar uchun eng xavfli zaifliklar ro'yxati |
| **PCI DSS** | PCI SSC | To'lov kartalari ma'lumotlari xavfsizligi |

---

## 3. AXBOROT XAVFSIZLIGI VA KIBERXAVFSIZLIK O'RTASIDAGI FARQLAR

### 3.1. Asosiy konseptual qoida

Axborot xavfsizligi va kiberxavfsizlik tushunchalari o'rtasidagi munosabatni tushunish uchun quyidagi asosiy qoidani yodda tutish kerak:

> **Kiberxavfsizlik — axborot xavfsizligining bir qismi (qism to'plami) hisoblanadi, ammo unga aynan teng emas.**
>
> **Axborot xavfsizligi — kengroq tushuncha, kiberxavfsizlik esa tor ixtisoslashtirilgan yo'nalishdir.**

Bu munosabatni quyidagi sxema yordamida tasvirlash mumkin:

```
+------------------------------------------------------------+
|              AXBOROT XAVFSIZLIGI (AX)                      |
|                                                            |
|  +---------------+  +---------------+  +---------------+   |
|  |   Huquqiy     |  |   Tashkiliy   |  |   Jismoniy    |   |
|  |   choralar    |  |   choralar    |  |   himoya      |   |
|  +---------------+  +---------------+  +---------------+   |
|                                                            |
|  +---------------+  +---------------+                      |
|  |  Texnik kanal |  |   Qog'oz va   |                      |
|  |    himoyasi   |  |   og'zaki     |                      |
|  +---------------+  +---------------+                      |
|                                                            |
|       +------------------------------------------+         |
|       |          KIBERXAVFSIZLIK                 |         |
|       |   (raqamli muhitda himoya qilish)        |         |
|       |                                          |         |
|       |  - Tarmoq xavfsizligi                    |         |
|       |  - Ilovalar xavfsizligi                  |         |
|       |  - SOC, SIEM, EDR                        |         |
|       |  - Pentest, Threat Hunting               |         |
|       +------------------------------------------+         |
+------------------------------------------------------------+
```

Bu munosabatni quyidagi qisqa qiyosiy jadvalda ko'rsatish mumkin:

| Mezon | Axborot xavfsizligi (AX) | Kiberxavfsizlik |
|-------|--------------------------|-----------------|
| **Hajmi** | Keng | Tor (AX qismi) |
| **Muhit** | Har qanday muhit | Faqat raqamli muhit |
| **Tabiati** | Strategik, kompleks | Operativ-taktik |
| **Choralari** | Huquqiy, tashkiliy, texnik | Asosan texnik |
| **Maqsadi** | Har qanday axborotni himoya qilish | Raqamli aktivlarni himoya qilish |

Quyida bu farqlarni har bir mezon bo'yicha batafsil ko'rib chiqamiz.

### 3.2. Himoya ob'ekti bo'yicha farq

**Axborot xavfsizligi** har qanday axborotni uning shakli va tashuvchisidan qat'i nazar himoya qiladi: raqamli, qog'oz, og'zaki, vizual.

**Kiberxavfsizlik** faqat raqamli ko'rinishdagi axborotni va uni qayta ishlash infratuzilmasini himoya qiladi.

| Vaziyat | AX qamrovida? | Kiberxavfsizlik qamrovida? |
|---------|--------------|---------------------------|
| Qog'oz arxivni yo'qotish | Ha | Yo'q |
| Server xakerlik hujumi | Ha | Ha |
| Telefon suhbatini tinglash | Ha | Ha (raqamli) / Yo'q (analog) |
| Hujjat o'g'irlanishi | Ha | Yo'q |
| Bulutli ma'lumotlar bazasiga kirish | Ha | Ha |
| Yig'ilishda maxfiy ma'lumot oshkor qilinishi | Ha | Yo'q |

### 3.3. Tahdidlar turi bo'yicha farq

**Axborot xavfsizligi** tahdidlarning butun spektriga qarshi turadi:

- **Texnik tahdidlar** — texnik kanallar bo'yicha sizib chiqish, signalni tutib olish, PEMIN (yon elektromagnit nurlanishlar va qo'zg'atish);
- **Tashkiliy tahdidlar** — xodimlar xatolari, xizmat majburiyatlarini buzish, oshkor qilish;
- **Jismoniy tahdidlar** — yong'in, suv toshqini, o'g'irlik, vandalizm, tabiiy ofatlar;
- **Kibertahdidlar** — kompyuter va tarmoq orqali bo'ladigan hujumlar.

**Kiberxavfsizlik** faqat kiberbo'shliqdagi raqamli tahdidlarga — tarmoqlar va kompyuter tizimlari orqali hujumlarga qaratilgan.

### 3.4. Qo'llaniladigan choralar bo'yicha farq

**Axborot xavfsizligida** choralar majmui ishlatiladi:

| Chora turi | Misollar |
|------------|----------|
| **Huquqiy** | Qonunlar, normativ hujjatlar, mehnat shartnomalari, NDA |
| **Tashkiliy** | Siyosatlar, regulyatlar, xodimlar bilan ishlash, o'qitish |
| **Jismoniy** | Qo'riqlash, kirishni nazorat qilish, signalizatsiya, kameralar |
| **Texnik** | Texnik kanallar himoyasi, ekranlash, akustik himoya |
| **Dasturiy** | Antivirus, firewall, kirishni boshqarish dasturlari |
| **Kriptografik** | Shifrlash, elektron raqamli imzo, xeshlash |

**Kiberxavfsizlikda** texnik va dasturiy choralar ustunlik qiladi:

| Vosita | Maqsadi |
|--------|---------|
| **Firewall** | Tarmoq trafigini filtrlash |
| **IDS/IPS** | Hujumlarni aniqlash va oldini olish |
| **Antivirus** | Zararli dasturlardan himoya |
| **EDR** | Endpoint Detection and Response |
| **SIEM** | Xavfsizlik voqealarini boshqarish |
| **WAF** | Veb-ilovalar uchun firewall |
| **MFA** | Ko'p faktorli autentifikatsiya |
| **DLP** | Data Loss Prevention — ma'lumot sizib chiqishini oldini olish |
| **Trafik shifrlash** | VPN, TLS, IPsec |
| **Vulnerability scanners** | Zaifliklarni avtomatik aniqlash |

### 3.5. Mas'uliyat sohalari bo'yicha farq

#### 3.5.1. Axborot xavfsizligi mutaxassisi

Axborot xavfsizligi mutaxassisi quyidagi vazifalarni bajaradi:

- Umumiy xavfsizlik siyosatini ishlab chiqish va joriy etish;
- Tijorat siri, davlat siri va shaxsiy ma'lumotlarni himoya qilish;
- Jismoniy xavfsizlikni tashkil qilish;
- Axborotlashtirish ob'ektlarini attestatsiyalash;
- Qonunchilik va normativ talablarga muvofiqlikni ta'minlash;
- Xodimlar bilan ishlash va o'qitish;
- Xavf-xatarlarni baholash va boshqarish;
- Ichki tekshiruvlar va auditlarni o'tkazish.

#### 3.5.2. Kiberxavfsizlik mutaxassisi

Kiberxavfsizlik mutaxassisi quyidagilarga e'tibor qaratadi:

- Xaker hujumlaridan himoya qilish;
- Insidentlarga tezkor javob berish (Incident Response);
- Tahdidlarni faol qidirish (Threat Hunting);
- Kirib borish sinovlari (Penetration Testing);
- Kompyuter insidentlarini tergov qilish (Digital Forensics);
- Zaifliklarni aniqlash va bartaraf etish;
- SOC (Security Operations Center) faoliyati;
- Zararli dasturiy ta'minotni tahlil qilish (Malware Analysis).

### 3.6. Faoliyat tabiati bo'yicha farq

| Mezon | Axborot xavfsizligi | Kiberxavfsizlik |
|-------|---------------------|-----------------|
| **Tabiati** | Strategik va kompleks | Operativ-taktik |
| **Vaqt o'lchovi** | Uzoq muddatli rejalashtirish | Real vaqt rejimi |
| **Yondashuv** | Profilaktik | Reaktiv va proaktiv |
| **Asosiy faoliyatlar** | Siyosatlarni ishlab chiqish, xavflarni baholash, jarayonlarni tashkil qilish, xodimlarni o'qitish | Uzluksiz monitoring, hujumlarni real vaqtda aniqlash va bloklash, zararli DT ni tahlil qilish, teskari injiniring |
| **Asboblari** | Hujjatlar, regulyatlar, auditlar | Texnik vositalar, skanerlar, monitoring tizimlari |

### 3.7. Amaliy misollar

Quyidagi amaliy vaziyatlar AX va kiberxavfsizlik o'rtasidagi farqni aniq tushuntirib beradi:

**1-vaziyat:** Xodim maxfiy axborotli qog'oz hujjatni stol ustida qoldirgan va uni begona shaxs o'qib olgan.

> **Tahlil:** Bu axborot xavfsizligi insidenti, ammo kiberxavfsizlik insidenti emas, chunki hech qanday raqamli aktivga hujum bo'lmagan.

**2-vaziyat:** Buzg'unchi internet orqali korporativ tarmoqqa kirib, ma'lumotlar bazasidan mijozlar ma'lumotlarini o'g'irlagan.

> **Tahlil:** Bu bir vaqtning o'zida ham kiberxavfsizlik, ham AX insidenti, chunki raqamli aktiv buzilgan va shu bilan bir vaqtda axborotning maxfiyligi buzilgan.

**3-vaziyat:** Tashkilot xodimi qahvaxonada hamkasbi bilan korporativ moliyaviy hisobotlar haqida ovoz chiqarib gaplashgan, qo'shni stoldagi raqobatchi tashkilot xodimi buni eshitib qolgan.

> **Tahlil:** Bu sof axborot xavfsizligi insidenti, og'zaki kanal orqali maxfiy axborot oshkor bo'lgan. Kiberxavfsizlik bu vaziyatga aloqasi yo'q.

**4-vaziyat:** Tashkilotning serveri DDoS-hujum natijasida bir necha soatga ishdan chiqqan, biroq hech qanday ma'lumot o'g'irlanmagan.

> **Tahlil:** Bu kiberxavfsizlik insidenti (raqamli xizmat ishdan chiqqan) va bir vaqtda AX insidenti (mavjudlik xususiyati buzilgan).

**5-vaziyat:** Yong'in natijasida tashkilotning qog'oz arxivlari va serverxonasi yondi.

> **Tahlil:** Bu birinchi navbatda axborot xavfsizligi insidenti — jismoniy tahdid orqali. Server qismi kiberxavfsizlikka tegishli emas, chunki hujum raqamli emas, balki jismoniy bo'lgan.

---

## 4. XULOSA

Yuqorida o'rganib chiqilgan ma'lumotlar asosida quyidagi asosiy xulosalar chiqarish mumkin:

**Birinchi xulosa.** Axborot xavfsizligi — bu huquqiy, tashkiliy va texnik choralardan foydalanib, har qanday shakldagi axborotni har qanday turdagi tahdidlardan himoya qilishni ta'minlovchi keng, har tomonlama tushunchadir.

**Ikkinchi xulosa.** Kiberxavfsizlik — bu axborot xavfsizligining faqat kiberbo'shliqdagi kibertahdidlardan raqamli aktivlar va infratuzilmani himoya qilishga yo'naltirilgan ixtisoslashtirilgan qismidir.

**Uchinchi xulosa.** Zamonaviy sharoitda, axborotning katta qismi elektron ko'rinishda qayta ishlanayotganda, kiberxavfsizlik AX ning eng dinamik rivojlanayotgan va talabga ega yo'nalishiga aylandi. Biroq bu butun axborot xavfsizligini faqat kiberxavfsizlikka qisqartirishni anglatmaydi.

**To'rtinchi xulosa.** Axborot xavfsizligini faqat kiberxavfsizlikka qisqartirish — metodologik xato bo'lib, jiddiy bo'shliqlarga olib kelishi mumkin. Kiberxavfsizlik chegarasidan tashqarida quyidagilar qoladi:

- Jismoniy himoya;
- Tashkiliy choralar;
- Texnik kanallar bo'yicha sizib chiqishlardan himoya;
- Qog'oz tashuvchilarni himoya qilish;
- Og'zaki nutqni himoya qilish;
- Huquqiy va tashkiliy-tartibga soluvchi mexanizmlar.

**Beshinchi xulosa.** Samarali himoya faqat **ikkala yo'nalishni birlashtiruvchi kompleks yondashuvda** mumkin. Tashkilotda axborot xavfsizligi tizimi quriladigan bo'lsa, u o'z ichiga ham kiberxavfsizlik komponentini, ham qolgan barcha komponentlarni qamrab olishi shart.

---

## 5. ATAMALAR LUG'ATI

| Atama | Inglizcha | Ta'rifi |
|-------|-----------|---------|
| **APT** | Advanced Persistent Threat | Uzoq muddatli, maqsadli va yashirin kiberhujum |
| **CIA triadasi** | CIA Triad | Maxfiylik, yaxlitlik, mavjudlik — AX ning uchta asosiy xususiyati |
| **DDoS** | Distributed Denial of Service | Taqsimlangan xizmatdan voz kechish hujumi |
| **DLP** | Data Loss Prevention | Ma'lumot sizib chiqishini oldini olish tizimi |
| **EDR** | Endpoint Detection and Response | Oxirgi nuqtalarda hujumlarni aniqlash va javob berish |
| **Firewall** | Firewall | Tarmoqlararo ekran |
| **IAM** | Identity and Access Management | Identifikatsiya va kirishni boshqarish |
| **IDS/IPS** | Intrusion Detection/Prevention System | Hujumlarni aniqlash va oldini olish tizimi |
| **IoT** | Internet of Things | Buyumlar interneti |
| **MFA** | Multi-Factor Authentication | Ko'p faktorli autentifikatsiya |
| **MITM** | Man-in-the-Middle | "O'rtadagi odam" hujumi |
| **NDA** | Non-Disclosure Agreement | Sirni saqlash to'g'risidagi shartnoma |
| **OT** | Operational Technology | Operatsion texnologiyalar (sanoat tizimlari) |
| **PEMIN** | — | Yon elektromagnit nurlanishlar va qo'zg'atish |
| **Pentest** | Penetration Testing | Kirib borish sinovi |
| **Phishing** | Phishing | Soxta xat va saytlar orqali firibgarlik |
| **Ransomware** | Ransomware | Fayllarni shifrlab pul talab qiluvchi zararli dastur |
| **SCADA** | Supervisory Control and Data Acquisition | Sanoat ob'ektlarini boshqarish va kuzatish tizimi |
| **SIEM** | Security Information and Event Management | Xavfsizlik voqealarini boshqarish tizimi |
| **SOC** | Security Operations Center | Xavfsizlik operatsion markazi |
| **Threat Hunting** | Threat Hunting | Tahdidlarni faol qidirish |
| **WAF** | Web Application Firewall | Veb-ilovalar uchun firewall |

---
