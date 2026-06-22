# CAS CL3000 — Tam Kılavuz

> Terazi kullanımı (Türkçe menü) + CL-Works + TCP metin protokolü entegrasyonu  
> **Cihaz:** CAS CL3000 · **Firmware örnek:** IS6030-KR002 · **Kök menü:** `1000`

---

## İçindekiler

### Bölüm A — Terazi kullanımı
- [A.1 Program moduna giriş](#a1-program-moduna-giriş)
- [A.2 Ana menü ağacı](#a2-ana-menü-ağacı)
- [A.3 Pratik rehber (CL-Works, etiket, barkod, IP)](#a3-pratik-rehber-cl-works-etiket-barkod-ip)
- [A.4 Sorun giderme](#a4-sorun-giderme)
- [A.5 Menü detayları (1100–1900)](#a5-menü-detayları-11001900)
- [A.6 Hızlı referans](#a6-hızlı-referans)

### Bölüm B — TCP / CLWorks protokolü
- [B.1 Donanım ve ağ](#b1-donanım-ve-ağ)
- [B.2 Transport katmanı](#b2-transport-katmanı)
- [B.3 Komut yapısı](#b3-komut-yapısı)
- [B.4 PLU ve barkod komutları](#b4-plu-ve-barkod-komutları)
- [B.5 Entegrasyon akışları](#b5-entegrasyon-akışları)
- [B.6 Test ve sorunlar](#b6-test-ve-sorunlar)

---

# Bölüm A — Terazi kullanımı

## A.1 Program moduna giriş

| Tuş / İşlem | Ne işe yarar |
|-------------|--------------|
| **MENU** | Satış ↔ Program modu |
| **PAGE UP / DOWN** | Menü sayfaları |
| **PRINT** | Onay / kaydet |
| **ESC** | Geri / iptal |
| **SAVE** | Kaydet |
| **TEST** | Test baskı / ölçüm |
| Kod + **PRINT** | Doğrudan menü (ör. `1710`) |

---

## A.2 Ana menü ağacı

```
1000 PROGRAM
├── 1100 PLU           Ürün
├── 1200 TABLO1        Departman, barkod tabloları…
├── 1300 TABLO2        İçindekiler, besin
├── 1400 MAĞAZA        Mağaza, müşteri…
├── 1500 GENEL         Global etiket/barkod/vergi
├── 1600 RAPOR         X/Z
├── 1700 YAZDIRMA      Etiket alanları, yazıcı
├── 1800 YAPILANDIRMA  Satış modu, parametre
└── 1900 İLETİŞİM      Ağ, IP
```

| Kod | Türkçe | Kısayol |
|-----|--------|---------|
| 1100 | PLU | MENU → 1 |
| 1200 | TABLO1 | MENU → 2 |
| 1500 | GENEL | MENU → 5 |
| 1700 | YAZDIRMA | MENU → 7 |
| 1800 | YAPILANDIRMA | MENU → 8 |
| 1900 | İLETİŞİM | MENU → 9 |

**Etiket formatları:** 1–30 sabit · 51–99 CL-Works ile özel (en fazla 20 adet)

---

## A.3 Pratik rehber (CL-Works, etiket, barkod, IP)

### IP ayarı (terazi)

`MENU → 9 → 1` → **1913**

| Ayar | Öneri |
|------|--------|
| DHCP | 0 (sabit IP) |
| IP | PC ile aynı subnet |
| TCP Port | **20304** |

CL-Works: **Config → Communication → TCP/IP** → terazi IP ekle → **Connection Test**

### CL-Works — etiket gönderme

| Tuş | Yön | Kullanım |
|-----|-----|----------|
| **Transfer** | PC → terazi | Etiket tasarımını yükle |
| **Yükle** | Terazi → PC | Teraziden oku (göndermek için değil) |

Akış: Tasarımı düzenle → **Kaydet** → **Transfer** → terazi IP seç → Start → Close

### Etiket formatu seçme (`1510`)

| Alan | Değer |
|------|--------|
| GLOBAL | 1 |
| PLU | Özel format no (ör. **71**) |
| ETİKET2 | **0** (ikinci etiket kapalı) |

`1732` boyut = tasarımla aynı (ör. 60×40 mm)

### Label ID değiştirme

Açık dosyanın ID'si sonradan değişmez. **Dosya → Yeni** → ID + boyut gir → tasarımı kopyala → kaydet → Transfer.

### Barkod — üç katman

| Katman | Menü | Ne yapar |
|--------|------|----------|
| Şablon | **1261** | Barkod yapısı (tip, form) — tablo 1–20 |
| Seçim | **1520 → AĞR-PLU** | Hangi tablo no kullanılsın |
| Basılsın mı | **1710 → bArkod** | 0/1 |

> **1710** sadece izin verir. **1520** hangi numarayı kullanacağını belirler. 1261'de 1 düzenleyip 1520'de AĞR-PLU=2 ise yine **2** basılır.

Örnek CODE128 kurulum:
```
1261 → No 1 → Tip 9 (CODE128) → form
1520 → rbArt=1, AĞR-PLU=1
1710 → bArkod=1
```

### 1170 (örnek etiket)

1170 tek başına basmaz. `1120` PLU düzenlerken **SAVE** ile örnek etiket basılır.

---

## A.4 Sorun giderme

| Sorun | Muhtemel neden | Çözüm |
|-------|----------------|--------|
| 2 etiket çıkıyor | `1510` ETİKET2 = 1 | ETİKET2 = **0** |
| Format no data | Transfer yapılmadı | CL-Works Transfer, 1510 PLU=71 |
| Eski etiket basılıyor | Kaydetmeden transfer / yanlış format | Kaydet → Transfer; 1510 PLU kontrol |
| Barkod yok | 1710 kapalı veya format 71 yok | bArkod=1; 1510 PLU=71; Transfer |
| Barkod no hep 2/6 | 1520 AĞR-PLU | 1520'de istenen no + PRINT |
| CODE128 yazı üstüne | Kutu küçük/yukarıda | CL-Works'ta barkodu aşağı al, genişlet, Transfer |
| CL-Works ayar siliyor | PC indirme | İndirmeyi kes, terazide kaydet |

---

## A.5 Menü detayları (1100–1900)
## 3. 1100 PLU — Ürün programlama

**Yol:** `MENU → 1` veya kod `1100`

| Kod | Ekran adı | Ne işe yarar |
|-----|-----------|--------------|
| **1110** | PRICE (Fiyat) | Mevcut PLU'nun birim fiyatını değiştir |
| **1120** | EDIT (Düzenle) | Yeni PLU oluştur veya mevcut PLU'yu düzenle |
| **1130** | DISC (İndirim) | PLU bazlı indirim tanımlama |
| **1131** | EDIT | Yeni / düzenle indirim |
| **1133** | DEL | İndirim sil |
| **1137** | DEL.PLU | PLU numarasına göre indirim sil |
| **1138** | DEL.DPT | Departmana göre indirim sil |
| **1139** | DEL.ALL | Tüm indirimleri sil |
| **1140** | MANAGE (Yönetim) | Kopyala, sil, taşı, alan seçimi, satış sayısı |
| **1141** | COPY | PLU kopyala |
| **1142** | DEL | PLU sil |
| **1143** | MOVE | PLU taşı |
| **1144** | ITEM | PLU giriş ekranında hangi alanlar görünsün |
| **1145** | S.COUNT | PLU satış sayacı |
| **1160** | S-KEY (H-Tuş) | Hızlı tuş atama |
| **1170** | T-LAB (Ör-Etk) | Örnek etiket yazdır |

### 1120 — PLU düzenleme alanları

PLU oluştururken/düzenlerken ekranda görünen alanlar (1144 ile gizlenebilir):

| Ekran | Açıklama | Değer aralığı / not |
|-------|----------|---------------------|
| **DEPT** | Departman no | Önceden 1210'da tanımlanmalı |
| **PLU** | PLU numarası | |
| **TYPE** | Ürün tipi | 1=Ağırlıklı, 2=Adetli, 3=Parça (PCS) |
| **NAME1** | Ürün adı 1 | Max 40 karakter |
| **NAME2** | Ürün adı 2 | Max 40 karakter |
| **NAME3** | Ürün adı 3 | Max 40 karakter |
| **GROUP** | Grup no | 0–99 (1220 tablosu) |
| **E.BAR** | Harici barkod (EAN-13) | 13 hane, olduğu gibi basılır |
| **LABEL** | Etiket format no | 0–99; global etiket açıksa görünmez |
| **LABEL2** | Yardımcı etiket no | 0–99 |
| **ORIGIN** | Menşei no | 0–500 (1250 tablosu) |
| **F.WT** | Sabit ağırlık | Tartımdan bağımsız sabit kg |
| **PREFIX** | Seri kodu öneki | |
| **CODE** | Ürün kodu | |
| **F.PRICE** | Sabit fiyat | Sabit fiyat kullanılsın mı |
| **PCS** | Parça sayısı | 0–999 (adet/PCS PLU) |
| **SYMBOL** | Birim sembolü | 0–8 |
| **PRICE** | Birim fiyat | 0–999999 |
| **S.PRICE** | Özel fiyat | Special tuşu ile kullanılan fiyat |
| **TAX** | Vergi no | 0–9 |
| **TARE** | Dara | Manuel kg veya dara tablosu no |
| **P.TARE** | % dara | 0–99,99 |
| **T.LIMIT** | % dara limiti | Limit altında brüt, üstünde net basılır |
| **BAR** | Barkod tablosu no | 0–20; global barkod açıksa görünmez |
| **BAR2** | İkinci barkod no | 0–20 |
| **PR.DATE** | Üretim tarihi | Gün sayısı (bugünden çıkarılır) |
| **P.DATE** | Paketleme tarihi | Gün sayısı (bugüne eklenir) |
| **P.TIME** | Paketleme saati | Saat cinsinden; 0=yazdırılmaz |
| **S.DATE** | Son kullanma tarihi | Paket tarihine eklenen gün |
| **S.TIME** | Son kullanma saati | 0=yazdırılmaz |
| **C.DATE** | Pişirme tarihi | |
| **MSG.NO** | İçindekiler no | 0–999 (1310 tablosu) |
| **NUTRI** | Besin değeri ID | 0–500 (1320 tablosu) |
| **SMSG** | Satış mesajı no | 0–99 (1240 tablosu) |

---

## 4. 1200 TABLO1 — PLU veri tablosu I

**Yol:** `MENU → 2` veya kod `1200`

Ortak veri tabloları; PLU'larda numara ile referans verilir.

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1210** | DEPT (Departman) | Departman tablosu |
| **1211** | NEW | Yeni / düzenle departman |
| **1213** | DEL | Departman sil |
| **1220** | GROUP (Grup) | Grup tablosu |
| **1221** | NEW | Yeni / düzenle grup |
| **1223** | DEL | Grup sil |
| **1230** | TAX (Vergi) | Vergi oranı tablosu (9 kayıt) |
| **1231** | NEW | Yeni / düzenle vergi |
| **1233** | DEL | Vergi sil |
| **1240** | SMSG (Satış Mesajı) | Satış mesajı tablosu |
| **1241** | NEW | Yeni / düzenle satış mesajı |
| **1243** | DEL | Satış mesajı sil |
| **1250** | ORIGIN (Menşei) | Menşei tablosu |
| **1251** | NEW | Yeni / düzenle menşei |
| **1253** | DEL | Menşei sil |
| **1260** | BAR (Barkod) | Barkod format tablosu |
| **1261** | NEW | Yeni / düzenle barkod formatı |
| **1263** | DEL | Barkod formatı sil |
| **1270** | TARE (Dara) | Ön tanımlı dara tablosu |
| **1271** | NEW | Yeni / düzenle dara |
| **1273** | DEL | Dara sil |
| **1274** | Tare Key | Dara tuşu ataması |
| **1280** | SYMBOL (Birim Sembolü) | kg, adet vb. sembol tablosu |
| **1281** | NEW | Yeni / düzenle sembol |
| **1283** | DEL | Sembol sil |

---

## 5. 1300 TABLO2 — PLU veri tablosu II

**Yol:** `MENU → 3` veya kod `1300`

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1310** | MSG (İçindekiler) | İçindekiler metni tablosu |
| **1311** | EDIT | Yeni / düzenle içindekiler |
| **1313** | DEL | İçindekiler sil |
| **1320** | NUTRI (Besin Değeri) | Besin değeri tablosu |
| **1321** | EDIT | Yeni / düzenle besin değeri |
| **1323** | DEL | Besin değeri sil |

---

## 6. 1400 MAĞAZA — PLU veri tablosu III

**Yol:** `MENU → 4` veya kod `1400`

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1410** | STORE (Mağaza) | Mağaza adı / şube bilgisi |
| **1411** | EDIT | Yeni / düzenle mağaza |
| **1413** | DEL | Mağaza sil |
| **1420** | CUSTOM (Müşteri) | Müşteri tablosu |
| **1421** | EDIT | Yeni / düzenle müşteri |
| **1423** | DEL | Müşteri sil |
| **1430** | SCROLL (Kaydırma Mesajı) | Ekranda kayan mesaj |
| **1431** | Configuration | Bekleme süresi, kaydırma hızı |
| **1432** | Edit Scroll Message | Mesaj metni, efekt, tarih/saat aralığı |
| **1440** | CURR (Para Birimi) | Döviz kuru tablosu |
| **1441** | NEW | Yeni / düzenle para birimi |
| **1443** | DEL | Para birimi sil |
| **1450** | BATCH (Toplu İş) | Zamanlanmış toplu iş |
| **1451** | NEW | Yeni / düzenle toplu iş |
| **1453** | DEL | Toplu iş sil |
| **1460** | B.SCAN (Tarayıcı) | Barkod tarayıcı dönüşüm tablosu |
| **1461** | NEW | Yeni / düzenle dönüşüm tablosu |
| **1463** | DEL | Dönüşüm tablosu sil |
| **1464** | Scanner Config | Tarama formu (X, W karakterleri) |
| **1470** | L-KEY (Etiket Tuşu) | Fonksiyon tuşuna etiket/barkod atama |

---

## 7. 1500 GENEL — Global ayarlar

**Yol:** `MENU → 5` veya kod `1500`

Tüm PLU'lara veya işlemlere uygulanan ortak ayarlar. Açıkken PLU'daki ilgili alanlar yok sayılır.

| Kod | Ekran (EN) | Türkçe ekran (fotoğraf) | Ne işe yarar |
|-----|------------|-------------------------|--------------|
| **1510** | LABEL | `EtkFor` / Etiket For | Global etiket formatı |
| **1520** | BAR | `bArkod` | Global barkod formatı |
| **1530** | DC (Discount) | İndirim | Global indirim |
| **1540** | TAX | Vergi | Global vergi |

### 1510 — Global Etiket Formatı

**Yol:** `MENU → 5 → 1` veya `1510`

| Sıra | Türkçe ekran | Manual adı | Soru / ayar | Değer | Ne işe yarar |
|------|--------------|------------|-------------|-------|--------------|
| 1 | **GLOBAL** | Global Label | Global etiket kullanılsın mı? | 0=Hayır, 1=Evet | 1 ise tüm PLU'larda aynı etiket formatı kullanılır; PLU'daki LABEL alanı yok sayılır |
| 2 | **PLU** | PLU Label No. | PLU etiket format no | 1–99 | Ağırlıklı/normal ürün etiketi (ör. 32 = FORM1) |
| 3 | **SLICES** | Misc. Label | Muhtelif ürün etiketi | 1–99 | Muhtelif satış etiketi |
| 4 | **TOPLAM** | Total Label | Toplam etiketi | 1–99 | Add-Up toplam etiketi |
| 5 | **TER-ÜST** | Reverse Total | Toplam etiketi ters mi? | Y/N | Toplam etiketinin baskı yönü |
| 6 | **TER-SUR** | Reverse Item | Ürün etiketi ters mi? | Y/N | Ürün etiketinin baskı yönü |
| 7 | **ETİKET2** | Label #2 | İkinci etiket no | 0–99 | 0=kullanılmaz; yardımcı etiket |
| 8 | **ET İSMİ** | Ext. Label name | Harici etiket adı | Metin | Ek etiket tanımı |

> **Not:** Format 1–30 sabit (değiştirilemez). Format 51–99 CL-Works PC programı ile oluşturulup teraziye indirilir.

### 1520 — Global Barkod Formatı

**Yol:** `MENU → 5 → 2` veya `1520`

| Sıra | Türkçe ekran | Manual adı | Ne işe yarar |
|------|--------------|------------|--------------|
| 1 | **rbArt** | Set Global Barcode | 1=global barkod; PLU'daki barkod no devre dışı |
| 2 | **AĞR-PLU** | By-Weight PLU | Ağırlıklı PLU barkod tablosu no |
| 3 | **ADT-PLU** | By-Count PLU | Adetli PLU barkod no |
| 4 | **PRC-PLU** | By-PCS PLU | Parça (PCS) PLU barkod no |
| 5 | **SBLF 1y** | Fixed PLU | Sabit fiyatlı PLU barkod no |
| 6 | **AĞR İŞL** | Misc. Weight | Muhtelif ağırlıklı barkod no |
| 7 | **ADT İŞL** | Misc. Count | Muhtelif adetli barkod no |
| 8 | **PAR İŞL** | Misc. PCS | Muhtelif PCS barkod no |
| 9 | **TET 1** | Add-Up Total | Toplam ekle (Add-Up) barkod no |
| 10 | **TTL2** | Floating Total | Yüzen toplam barkod no |
| 11 | **BAR-2** | Barcode2 | İkinci barkod no (0=kullanılmaz) |

### 1530 — Global İndirim

**Yol:** `MENU → 5 → 3`

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1531** | MODE (Öncelik) | Hangi indirim geçerli: 0=Yok, 1=PLU, 2=Global, 3=Önce PLU sonra Global |
| **1532** | WEIGHT | Ağırlıklı ürün global indirim koşulu |
| **1533** | COUNT | Adetli ürün global indirim koşulu |
| **1534** | PCS | PCS ürün global indirim koşulu |

### 1540 — Global Vergi

**Yol:** `MENU → 5 → 4`

| Kod | Ekran | Soru | Değerler |
|-----|-------|------|----------|
| **1541** | MODE | Global vergi kullanılsın mı? | 0=Tüm vergi kapalı, 1=Sadece PLU vergisi, 2=Sadece global vergi |
| **1542** | TAX.NO | Hangi vergi tablosu? | 0=Vergi yok, 1–9=1230'daki kayıtlardan seç |

---

## 8. 1600 RAPOR

**Yol:** `MENU → 6` veya kod `1600`

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1610** | X1-REP | X1 raporu — satış verisi **silinmez**, istediğiniz kadar alınabilir |
| **1611** | SCALE | Terazi satış özeti |
| **1612** | PLU | PLU bazlı satış |
| **1613** | MISC | Muhtelif PLU satışı |
| **1614** | GROUP | Grup satışı |
| **1615** | DEPT | Departman satışı |
| **1616** | HOURLY | Saatlik satış |
| **1617** | CLERK | Kasiyer satışı |
| **1620** | Z1-REP | Z1 raporu — yazdırır ve satış verisini **sıfırlar** |
| **1650** | CLEAR | Tüm raporları temizle |
| **1660** | PEND.TR | Gönderilmemiş rapor verisi |

> X raporu: TEST tuşu ile yazdır. Z raporu: dönem sonu kapanış için kullanılır.

---

## 9. 1700 YAZDIRMA

**Yol:** `MENU → 7` veya kod `1700`

| Kod | Ekran (EN) | Türkçe ekran | Ne işe yarar |
|-----|------------|--------------|--------------|
| **1710** | ITEM | **YAZICI** | Etikette hangi alanlar basılsın (0=Hayır, 1=Evet) |
| **1720** | MARKDN | İndirimli fiyat | İndirimli ve orijinal fiyat birlikte basılsın mı |
| **1730** | HW-SET | YAZ-DON | Yazıcı donanım ayarları |
| **1740** | S-FORM | Seri no formatı | Etiket/fiş seri numarası formatı |
| **1750** | ADDUP | Toplam ekle | Add-Up satışında toplam/kalem etiketi |
| **1760** | TICKET | **FİŞ** | Fiş içeriği ayarları |

### 1710 — Etiket alanları (YAZICI)

**Yol:** `MENU → 7 → 1` veya `1710`

Etiket formatından bağımsız olarak her alanın basılıp basılmayacağını belirler.

| # | Türkçe ekran | Manual | Basılan bilgi |
|---|--------------|--------|---------------|
| 1 | d.Adı | D.NAME | Departman adı |
| 2 | dPt.no | DEPT.NO | Departman numarası |
| 3 | Ur.no | GR.NO | Grup numarası |
| 4 | PLU no | PLU NO | PLU numarası |
| 5 | iSiMi | NAME1 | Ürün adı 1 |
| 6 | iS iN2 | NAME2 | Ürün adı 2 |
| 7 | ISIM3 | NAME3 | Ürün adı 3 |
| 8 | U. Kodu | I.CODE | Ürün kodu |
| 9 | brnAGr | U.WT | Birim ağırlık |
| 10 | — | TAX.RT | Vergi oranı |
| 11 | — | TAX.PR | Vergi tutarı |
| 12 | u dArA | TARE | Dara ağırlığı |
| 13 | PARCA | PCS | Parça / adet |
| 14 | birSen | SYMBOL | Birim sembolü |
| 15 | SnSu | S.DATE | Son kullanma tarihi |
| 16 | — | S.TIME | Son kullanma saati |
| 17 | P.StAr | P.DATE | Paketleme tarihi |
| 18 | — | P.TIME | Paketleme saati |
| 19 | — | PR.DATE | Üretim tarihi |
| 20 | — | C.DATE | Pişirme tarihi |
| 21 | — | BONUS | Bonus puan |
| 22 | — | ORIGIN | Menşei |
| 23 | ICERIK | MSG | İçindekiler |
| 24 | — | SMSG | Satış mesajı |
| 25 | — | NET.WT | Net ağırlık (referans) |
| 26 | brtAGr | GRS.WT | Brüt ağırlık (referans) |
| 27 | dAr-AAG | PR.TARE | Yüzde dara |
| 28 | dARLnt | PR.LIMT | Yüzde dara limiti |
| 29 | — | SAVED | Kayıtlı fiyat |
| 30 | birSen | SERIAL | Etiket seri numarası |
| 31 | MAGAZA | STORE | Mağaza adı |
| 32 | tr2.no | CL.NO | Kasiyer numarası |
| 33 | tZG.Ad | CL.NAME | Kasiyer adı |
| 34 | — | CU.NAME | Müşteri adı |
| 35 | — | CU.NO | Müşteri numarası |
| 36 | tEz.no | SCL.NO | Tezgah / terazi numarası |
| 37 | HAFTA | WEEK | Haftanın günü |
| 38 | — | CUR.RAT | Döviz kuru |
| 39 | ALtt oP | TOTAL2 | İkinci toplam fiyat |
| 40 | tPr iC2 / UPr iC2 | UPRIC2 | İkinci birim fiyat |
| 41 | — | TRACE | İzlenebilirlik |
| 42 | — | NUTRI | Besin değeri |
| 43 | SAYFA | L.CAP | Etiket başlığı / caption |
| 44 | — | TOT.TAX | Toplam vergi |
| 45 | — | ADD.TOT | İkinci add-up toplam |
| 46 | bArkod | BAR | Barkod |
| 47 | rESin | IMAGE | Resim / logo |

### 1720 — İndirimli fiyat (Markdown)

**Yol:** `MENU → 7 → 2`

| Alt menü | Soru | Açıklama |
|----------|------|----------|
| **TOTAL** | Toplam fiyat indirimi | İndirimli ve orijinal toplam birlikte basılsın mı |
| **UPRICE** | Birim fiyat indirimi | İndirimli ve orijinal birim fiyat birlikte |
| **WEIGHT** | Ağırlık indirimi | İndirimli ve orijinal ağırlık birlikte |
| **QTY** | Adet indirimi | İndirimli ve orijinal adet birlikte |

### 1730 — Yazıcı donanımı (YAZ-DON)

**Yol:** `MENU → 7 → 3`

| Kod | Türkçe ekran | Manual | Ne ayarlanır |
|-----|--------------|--------|--------------|
| **1731** | YAZmod / **Etiket Modu** | Print Mode | 0=Etiket, 1=Fiş (Ticket), 2=Sürekli etiket |
| **1732** | Et boy / En, Y.Lır | Label Size | Genişlik (mm), yükseklik (mm), boşluk (mm); TEST ile otomatik ölçüm |
| **1733** | SEntAL / SYdrn | Sensor Calibration | Gap, Peel, kağıt bitti sensör değerleri; TEST ile otomatik |
| **1734** | SEnnot / HEADUP | Sensor & Motor | Peel-off sensörü, etiket kağıdı tipi (0=düz, 1=boşluklu), kafa sensörü |
| **1735** | — | Print Intensity | Baskı yoğunluğu (0–20) |
| **1736** | iLErU2 / **AYArLA** | Adjust Feed Length | Besleme hizası (0–400; 1 piksel = 0,125 mm) |
| **1737** | — | Label Preprint | Ön baskı uzunluğu (0–10 mm) |
| **1738** | — | Reverse Feed | Geri besleme hizası (0–400) |

**1732 varsayılan değerler (etiket modu):** Genişlik 60 mm, Yükseklik 40 mm, Boşluk 2 mm

### 1740 — Seri numarası formatı

**Yol:** `MENU → 7 → 4`

Etiket/fiş seri numarasında kullanılabilecek karakterler:

| Karakter | Anlamı |
|----------|--------|
| I | Ürün kodu |
| N | PLU numarası |
| P | Fiyat |
| U | Birim fiyat |
| W | Ağırlık |
| Q | Adet |
| D | Departman |
| G | Grup |
| A | Fiş sayacı (fiş modu) |
| B | Terazi işlem sayacı |
| R | PLU başına işlem sayacı |
| L | Kasiyer numarası |
| T | Sabit metin karakteri |
| % | Sonraki alana sabit karakter |

### 1750 — Toplam ekle (Add-Up)

**Yol:** `MENU → 7 → 5`

| Ayar | Soru | Açıklama |
|------|------|----------|
| **T.LABEL** | Toplam etiketi basılsın mı? | Add-Up sırasında PRINT'e basınca toplam etiketi |
| **I.LABEL** | Kalem etiketi basılsın mı? | Her ADD tuşunda kalem etiketi (etiket modunda) |

### 1760 — Fiş (TICKET)

**Yol:** `MENU → 7 → 6`

#### 1761 — Fiş öğeleri (Fiş Bilgisi)

| Türkçe ekran | Manual | Ne basılır |
|--------------|--------|------------|
| **LİSTE** | LIST | Satılan ürünlerin listesi (detay 1762'de) |
| topBar- | T.BAR | Toplam barkod (1520'deki global toplam barkodu) |
| topEtt | T.LABEL | Toplam etiket (1510'daki toplam etiket formatı) |
| — | DUP.TIC | Fiş kopyası (liste hariç bölümler tekrar) |
| — | D.LIST | Kopya fişte ürün listesi de basılsın mı |
| STORE | STORE | Mağaza adı |
| CLERK | CLERK | Kasiyer adı |
| — | I.BAR | Her kalemin barkodu |
| — | TAX.INF | Vergi bilgisi |
| — | TRACE | İzlenebilirlik |
| — | HEAD.NO | Fiş başlık format no (PC'den indirilmeli) |
| — | TAIL.NO | Fiş alt bilgi format no |
| — | HEAD.MS | Fiş başlık mesajı |
| — | TAIL.MS | Fiş alt bilgi mesajı |

#### 1762 — Liste öğeleri (LİSTE)

Fişteki ürün listesinde hangi sütunların görüneceğini seçer. Her satır için **0=Hayır, 1=Evet**.

#### 1763 — Fiş yazı tipi boyutu

| Ekran | Ne ayarlanır | Değer |
|-------|--------------|-------|
| PLU | Ürün adı boyutu | 0–3 |
| TRANS | Birim fiyat / ağırlık / adet boyutu | 0–3 |
| TOTAL | Toplam fiyat boyutu | 0–3 |
| SERIAL | Fiş seri no boyutu | 0–3 |

---

## 10. 1800 YAPILANDIRMA — Terazi ayarları

**Yol:** `MENU → 8` veya kod `1800`

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1810** | SLMODE (Satış Modu) | Etiket, fiş, prepack vb. tek adımda mod seçimi |
| **1820** | OPMODE (Çalışma Modu) | Kasiyer modu + işlem modu |
| **1830** | SCALE (Departman) | Aktif departman ve mağaza ID |
| **1840** | TIME (Tarih/Saat) | Tarih, saat, format ayarları |
| **1850** | CLERK (Kullanıcı) | Kasiyer tanımlama, şifre, yetki |
| **1860** | TEST | Ekran, tartı, klavye, yazıcı testleri |
| **1870** | PARAM (Parametre) | Görüntü, baskı, satış davranışı |
| **1880** | F-KEY (Fonksiyon Tuşu) | Tuş atamaları ve kilitleme |

### 1810 — Satış modları

| No | Mod | Kasiyer | İşlem | Baskı | Prepack |
|----|-----|---------|-------|-------|---------|
| 1 | Fiş & Yüzen kasiyer | Yüzen | Kayıt | Fiş | Kapalı |
| 2 | **Etiket** | Yok | Kayıt | Etiket | Kapalı |
| 3 | Prepack | Yok | Kayıt | Etiket | Açık |
| 4 | Etiket & Yüzen kasiyer | Yüzen | Kayıt | Etiket | Kapalı |
| 5 | Yönetici | — | Yönetici | — | Kapalı |
| 6 | Repack | — | Repack | — | Kapalı |
| 7 | Self servis & Etiket | — | — | Etiket | Kapalı |

### 1820 — Çalışma modu

**Kasiyer modu:**

| No | Mod | Açıklama |
|----|-----|----------|
| 1 | Kasiyer yok | PRINT ile doğrudan satış |
| 2 | Standart kasiyer | Giriş yapmadan satış yapılamaz |
| 3 | Yüzen kasiyer | Birden fazla kasiyer kendi ID'si ile |

**İşlem modu:**

| No | Mod | Açıklama |
|----|-----|----------|
| 1 | Kayıt (Regist) | Normal satış |
| 2 | Repack | Satış raporuna dahil edilmez (eğitim için) |
| 3 | Yönetici | Tüm fonksiyonlara yetkisiz erişim |

### 1830 — Departman ve mağaza

| Ayar | Ne işe yarar |
|------|--------------|
| **DEPARTMENT No.** | Sadece bu departmandaki PLU'lar çağrılabilir |
| **STORE ID** | Etiket/fişte görünen şube numarası |

### 1840 — Tarih ve saat

| Ayar | Açıklama |
|------|----------|
| DATE / TIME | Güncel tarih ve saat |
| YEAR FORMAT | 0=2001, 1=01 |
| TIME FORMAT | 0–3 arası format |
| DATE / TIME SEPARATOR | Ayraç karakterleri (ASCII tablosu) |
| MONTH FORMAT | Ay gösterimi |

### 1850 — Kullanıcı / güvenlik

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1851** | EDIT | Kasiyer no, ad, takma ad, şifre, seviye (0–3), eğitim hesabı |
| **1852** | PASSWD | Şifre değiştir (kasiyer no + şifre birlikte girilir) |
| **1854** | DEL | Kasiyer sil |
| **1855** | PERMIS | Menü erişim yetkisi (kasiyer seviyesine göre) |
| **1856** | C-KEY | Kasiyer tuşu ataması |

**Varsayılan yönetici:** Kasiyer 1, şifre 1, seviye 3 → giriş: `011`

### 1860 — Test menüsü

| Kod | Test | Ne kontrol eder |
|-----|------|-----------------|
| **1861** | DISP | Ekran pikselleri |
| **1862** | AD | Tartı A/D dönüştürücü |
| **1863** | KEY | Klavye tuşları |
| **1864** | CHESS | Yazıcı baskı testi (satranç tahtası) |
| **1865** | SENSOR | Gap, peel, sıcaklık sensörleri |
| **1867** | VER | Firmware sürümü |
| **1868** | COMM | İletişim testi |

### 1870 — Terazi parametreleri (önemli alt menüler)

| Kod | Alt menü | Örnek ayar | Ne işe yarar |
|-----|----------|------------|--------------|
| **1871** | Display | P.SCROL, ORIGIN, SYMBOL | Kaydırma mesajı, menşei yazdırma yeri |
| **1872** | Print | CLRPLU, IN.TAX, TOT.LAB | Baskı sonrası PLU temizleme, vergi dahil fiyat |
| **1873** | Sale | — | Satış davranışı |
| **1874** | Clerk | — | Kasiyer oturum kapatma |
| **1877** | **Backup** | USB yedekleme | Tüm veriyi USB belleğe yedekle |
| **1878** | **Restore** | USB geri yükleme | USB'den veri geri yükle |

### 1880 — Fonksiyon tuşu tanımlama

| Kod | Ne işe yarar |
|-----|--------------|
| **1881** | F-KEY — Her fiziksel tuşa fonksiyon ata (PLU, dara, kasiyer, etiket değiştir vb.) |
| **1882** | Tuş kilitleme — Kullanılmasın istenen tuşları devre dışı bırak |

---

## 11. 1900 İLETİŞİM

**Yol:** `MENU → 9` veya kod `1900`

| Kod | Ekran | Ne işe yarar |
|-----|-------|--------------|
| **1910** | NET (Ağ) | Ağ ayarları |
| **1911** | SERVIC | Servis tipi |
| **1912** | DHCP | Otomatik IP |
| **1913** | IP | Sabit IP adresi |
| **1914** | REMOTE | Uzak IP |
| **1915** | RS232C | Seri port ayarı |
| **1916** | WLAN | Kablosuz ağ |
| **1920** | APPL | Uygulama ayarları |
| **1930** | LOCK | Terazi kilitle / aç |
| **1940** | CHECK | Terazi kontrolü |
| **1950** | BACKUP | Teraziye yedekleme |
| **1960** | SLAVE | Slave (bağlı) terazi ayarı |

---

## A.6 Hızlı referans

| Ne yapmak istiyorsun? | Menü yolu | Kod |
|----------------------|-----------|-----|
| Yeni ürün tanımla | PLU → Düzenle | 1120 |
| Ürün fiyatını değiştir | PLU → Fiyat | 1110 |
| Departman / grup / vergi tablosu | TABLO1 | 1200 |
| Barkod formatı tanımla | TABLO1 → Barkod | 1260 |
| İçindekiler / besin değeri | TABLO2 | 1300 |
| Mağaza adı | MAĞAZA → Mağaza | 1410 |
| Müşteri tanımla | MAĞAZA → Müşteri | 1420 |
| Tüm ürünlerde aynı etiket | GENEL → Etiket Formu | 1510 |
| Tüm ürünlerde aynı barkod | GENEL → Barkod | 1520 |
| Global indirim | GENEL → İndirim | 1530 |
| Global vergi | GENEL → Vergi | 1540 |
| Etikette alan aç/kapa | Yazdırma → Yazıcı | 1710 |
| Etiket boyutu / sensör | Yazdırma → Yaz-Don | 1730 |
| Baskı modu (etiket/fiş) | Yazdırma → Yaz-Don → Mod | 1731 |
| Fiş içeriği | Yazdırma → Fiş | 1760 |
| X raporu (veri silinmez) | Rapor → X1 | 1610 |
| Z raporu (kapanış) | Rapor → Z1 | 1620 |
| Satış modu (etiket/fiş) | Yapılandırma → Satış Modu | 1810 |
| Tarih / saat | Yapılandırma → Tarih | 1840 |
| Kasiyer / şifre | Yapılandırma → Kullanıcı | 1850 |
| USB yedekleme | Yapılandırma → Parametre → Backup | 1877 |
| USB geri yükleme | Yapılandırma → Parametre → Restore | 1878 |
| Hızlı tuş atama | PLU → H-Tuş | 1160 |
| Fonksiyon tuşu atama | Yapılandırma → F-Tuş | 1881 |

---

## Notlar

- **7 segment LCD** kısaltmaları fotoğraflarda ters/eksik görünebilir; tabloda hem Türkçe ekran hem manual adı verilmiştir.
- **Etiket formatları 1–30** sabittir; özel tasarım için **CL-Works** PC yazılımı ve format **51–99** kullanılır.
- `Gorseller` klasöründeki fotoğraflar ağırlıklı olarak **1510, 1520, 1710, 1730, 1760** menülerini kapsar; diğer bölümler manual'dan Türkçeleştirilmiştir.
- Soru işaretli alanlarda değer: **0 = Hayır (N)**, **1 = Evet (Y)** — çoğu Evet/Hayır sorusu için geçerlidir.

---




---

# Bölüm B — TCP / CLWorks protokolü

## B.1 Donanım ve ağ

| Parametre | Tipik değer |
|-----------|-------------|
| Bağlantı | Ethernet (RJ45) |
| Protokol | TCP |
| Varsayılan port | **20304** |
| Ağ | PC ile terazi aynı LAN / VLAN |
| IP | Terazide statik IP önerilir |

Terazi menüsü veya CLWorks üzerinden **Ethernet / TCP iletişim** etkin olmalıdır. CLWorks’un aynı anda bağlı olması çoğu modelde ek komutları geciktirebilir veya reddedebilir.

---


## B.2 Transport katmanı

```
İstemci  ──TCP connect──►  terazi_ip:20304
         ◄──yanıt satırı──
         ──komut satırı──►
```

### Mesaj çerçevesi
- Her komut **tek satır** metin.
- Satır sonu: **`0x0A` (LF, `\n`)**.
- Karakter seti: **Latin-1** tabanlı; Türkçe ürün adları için pratikte **Windows-1254 (CP1254)** kullanılır.
- Bağlantı istemci tarafından açılır; komut gönder → yanıt bekle → (isteğe bağlı) bağlantıyı kapat. Her komut için yeni TCP oturumu açmak yaygın ve güvenlidir.

### Zaman aşımı önerileri
| İşlem | Önerilen timeout |
|--------|------------------|
| TCP connect | 3–5 sn |
| Okuma / yazma (normal) | 5–10 sn |
| Tüm PLU sil (`C43A02`) komut yanıtı | 60–120 sn |
| Silme sonrası terazinin hazır olması | 30–90 sn (poll ile) |

---


## B.3 Komut yapısı

CLWorks metin protokolünde üç ana komut ailesi vardır:

| Önek | Anlam | Örnek |
|------|--------|--------|
| **R** | Read (oku) | `R13F01000001,00` |
| **W** | Write (yaz) | `W02A00001,01L0CD:...` |
| **C** | Clear / Delete (sil) | `C43F13,01000001` |

### Yazma komutlarında checksum
Çoğu `W` komutunun gövdesi şu formattadır:

```
W{tablo}{adres},L{uzunluk_hex}:{payload}{xor_byte}
```

**XOR checksum:** `payload` içindeki her byte’ın XOR’u (tek byte, Latin-1 karakter olarak eklenir).

```pseudo
checksum = 0
for each byte b in payload:
    checksum = checksum XOR b
command = header + payload + chr(checksum) + "\n"
```

Uzunluk alanı (`L0CD` gibi) payload’ın **karakter/byte uzunluğunu** hex olarak verir (3 hane hex yaygın).

### Yanıt kodları (özet)

| Kalıp | Anlam |
|-------|--------|
| `Wxx:Oyy` | Yazma başarılı |
| `Cxxx:Oyy` | Silme kabul edildi |
| `W02A...` / `W20F...` | Okuma yanıtı (veri döndü) |
| `C02F14` | W02 yazım hatası / red (bazı durumlarda kayıt yine oluşabilir — okuma ile doğrulayın) |
| `:EFE`, `:E82` | Checksum veya protokol hatası |
| Yanıt yok / timeout | Terazi meşgul veya ağ sorunu |

---


### B.3.1 Temel kavramlar

### Departman (Department)
- Sayısal ID, genelde **1** (2 hane: `01`).
- PLU okuma/yazma/silme komutlarında departman kodu yer alır.

### PLU (Price Look-Up)
Bir tartılı ürün kaydı:
- **PLU numarası** (1 … 999999)
- **Ad** (kısa metin, tipik max ~40 karakter)
- **Birim fiyat** (genelde **kuruş/kg** veya terazi birimi; little-endian 32-bit integer)
- **Barkod format no**, **etiket format no**, tartım tipi vb.

### İki PLU tablosu — kritik
CAS tarafında iki farklı yazım yolu vardır:

| Yol | Komut | Terazi ekranı / etiket |
|-----|--------|-------------------------|
| **W02** | `W02A...` (alan tabanlı binary gömülü) | **Bunu okur** (`R13` yanıtı W02 formatındadır) |
| **W52** | `W52AF52...` (sabit metin gövde) | Eski/yardımcı tablo; `W52:O01` döner ama **LCD ve etiket güncellenmeyebilir** |

**Entegrasyon önerisi:** PLU gönderimi için **W02** kullanın. W52 yalnızca legacy senaryolarda veya üretici dökümanı açıkça gerektiriyorsa düşünülür.

---


## B.4 Komut referansı

### B.4.1 Bağlantı / canlılık testi

```text
R20F01,001
```
Departman 1 bilgisi. Yanıt `W20F01,...` ile başlıyorsa protokol çalışıyordur.

Alternatif:
```text
R13F01000001,00
```
PLU 1 okuma (kayıt yoksa boş/minimal yanıt).

---

### B.4.2 PLU okuma — `R13`

```text
R13F{DEPT:2}{PLU:6},00
```

Örnek — departman 1, PLU 5:
```text
R13F01000005,00
```

Yanıt örneği (kısaltılmış):
```text
W02A00005,01L0198:^=03.*=01.$=0.&=...N=0002.F=02.4C,0004:...F=0A.53,0006:BANANA...F=06.4C,0004:...
```

Önemli alanlar (yanıt metni içinde):

| Alan | Açıklama |
|------|----------|
| `F=0A.53,{LEN}:` | Ürün adı; `LEN` hex uzunluk (2 veya 4 hex hane görülebilir) |
| `F=06.4C,0004:` | Fiyat; sonraki **4 byte** little-endian uint32 |
| `F=02.4C,0004:` | PLU numarası (LE32) |
| `F=04.4D,0001:` | Departman (1 byte) |
| `N=0000` | Kayıt yok |
| `N=0001` / `N=0002` | Kayıt var |

Fiyat parse (pseudo):
```pseudo
offset = index of "F=06.4C," + length field + ":"
price_units = read_uint32_le(bytes[offset : offset+4])
# price_units / 100.0 => TL/kg (terazi ayarına göre değişebilir)
```

---

### B.4.3 Tek PLU silme — `C43F13`

```text
C43F13,{DEPT:2}{PLU:6}
```

Örnek:
```text
C43F13,01000005
```

Yanıt: `C003:O13` (başarılı silme onayı)

Silme sonrası terazi kısa süre komut kabul etmeyebilir. Yazmadan önce **2 sn aralıkla** `R20` veya `R13` ile hazır olana kadar poll edin (pratik: 5–15 sn üst sınır tek PLU için).

---

### B.4.4 Tüm PLU silme — `C43A02`

```text
C43A02
```

Yanıt: `C003:O02`

**Dikkat:** Yanıt hemen gelir; fakat terazi **arka planda** silmeye devam eder. CAS dökümanında 3000 PLU için ~1 dakika geçebileceği belirtilir. Bu sürede gelen yazma komutları timeout veya “yanıt yok” ile sonuçlanır.

**Doğru akış:**
1. `C43A02` gönder
2. `C003:O02` al
3. **Poll döngüsü** (ör. her 2 sn): `R20F01,001` veya `R13F01000001,00`
4. Anlamlı yanıt gelince yazma aşamasına geç

---

### B.4.5 Barkod format tablosu — `W20F08`

Global barkod şablonu tanımlar. Tartılı etiketlerde CODE128 için yaygın yapı:

| Parametre | Örnek |
|-----------|--------|
| Format no | `2` (4 hane: `0002`) |
| Tip `T=` | `09` (CODE128 — model/CLWorks sürümüne göre doğrulayın) |
| Format dizesi `F=` | `DIIIIIWWWWWWPPPPPP` |

Payload örneği:
```text
T=09.N=0000.D=04.DENE.F=12.DIIIIIWWWWWWPPPPPP
```

Tam komut şablonu:
```text
W20F08,{FORMAT_NO:4}L{LEN:3}:{payload}{xor}
```

Örnek başarı yanıtı: `W20:O0001`

#### Format dizesi — `DIIIIIWWWWWWPPPPPP` (18 hane çıktı)

Etiket barkodu genelde **18 rakam**:

```
D + IIIII + WWWWWW + PPPPPP
```

| Parça | Uzunluk | Açıklama |
|-------|---------|----------|
| D | 1 | Departman / barkod tipi hanesi |
| IIIII | 5 | Ürün / PLU kodu (sıfır doldurmalı) |
| WWWWWW | 6 | Ağırlık, **gram** (ör. 0,500 kg → `000500`) |
| PPPPPP | 6 | Fiyat, **kuruş** (etiket anlık tutar) |

Kasa / POS tarafında aynı şablonu parse ederek ürün kodu ve miktar çıkarılır.

---

### B.4.6 PLU yazma — `W02A` (önerilen)

Adres formatı:
```text
W02A{PLU:5},01L{LEN:3}:{header}{F=alanlar...}{xor}
```

Header (yeni kayıt için yaygın):
```text
^=01.*=01.$=1.&=C0A8013F.@=4F50.?=3.N=0001.
```

Gönderilecek asgari alanlar:

| Alan ID | Tip | İçerik |
|---------|-----|--------|
| `F=02.4C` | LE32 | PLU numarası |
| `F=04.4D` | 1 byte | Departman |
| `F=0A.53` | metin | Ürün adı (öncesinde hex uzunluk, 4 hane) |
| `F=09.57` | LE16 | PLU tipi (1 = tartılı yaygın) |
| `F=50.57` | LE16 | Etiket format no |
| `F=55.57` | LE16 | Barkod format no |
| `F=05.42` | 1 byte | Birim/ağırlık tipi |
| `F=0B.4C` | LE32 | PLU numarası (tekrar) |
| `F=06.4C` | LE32 | Fiyat (kuruş birimi) |

Alan satırı şablonu:
```text
F={ID}.{TYPE},{LEN_HEX}:
```
`LEN_HEX` alanın **byte uzunluğu** (çoğu alanda 2 veya 4 hex hane).

Binary değerler komut gövdesine **ham byte** olarak eklenir (LE32 / LE16).

#### Fiyat kodlama
```pseudo
price_per_kg_tl = 189.50
price_units = round(price_per_kg_tl * 100)   # 18950
write_le32(price_units)
```

#### Türkçe ad
```pseudo
name_bytes = encode(name, "cp1254")   # veya ISO-8859-9
truncate to max 40 bytes
```

#### Yazma sonrası doğrulama
`C02F14` dönse bile kayıt oluşmuş olabilir. **Her zaman `R13` ile ad ve fiyatı okuyup doğrulayın.**

---

### B.4.7 PLU yazma — `W52` (legacy)

```text
W52AF52,{DEPT:2}{PLU:6}L{LEN:3}:{body}{xor}
```

`body` sabit yapılı metin (departman, PLU, fiyat, 40+40 karakter isim alanı).

Yanıt: `W52:O01` → başarı **ama** `R13` ile W02 kaydı değişmemiş olabilir. **Güncelleme senaryosunda güvenilmez.**

---


## B.5 Entegrasyon entegrasyon akışları

### B.5.1 Tek ürün güncelleme

```text
1. C43F13 ile ilgili PLU sil
2. Silme sonrası poll → terazi hazır
3. W02A ile PLU yaz (isim, fiyat, barkod format no)
4. R13 ile doğrula
```

Mevcut PLU üzerinde doğrudan W02 (silmeden) bazı firmware’lerde çalışır; taşınabilirlik için sil → yaz tercih edilir.

### B.5.2 Toplu yükleme (tüm ürün listesi)

```text
Her terazi için:
  1. W20F08 → barkod formatı (bir kez)
  2. C43A02 → tüm PLU sil
  3. Poll → hazır (≤90 sn)
  4. Her ürün için W02A (tek tek C43F13 GEREKMEZ)
  5. İsteğe bağlı: her N üründe R13 spot check
```

Toplu silme sonrası **her ürün için tekrar silmek** gereksizdir ve teraziyi gereksiz yere meşgul eder.

### B.5.3 Çoklu terazi

- Her terazinin **ayrı IP**’si olmalı.
- İşlemleri **seri** yapın; paralel yazma aynı LAN’da timeout üretir.
- Terazi başına: sil → bekle → yükle → sonraki terazi.

---


### B.5.4 İstemci tarafı pseudo-kod

```pseudo
function xor_checksum(payload: bytes) -> byte:
    x = 0
    for b in payload: x ^= b
    return x

function send_command(host, port, line: string) -> string:
    sock = tcp_connect(host, port, timeout=5s)
    sock.write(line + "\n", encoding="latin-1")
    return read_until(sock, "\n", timeout=8s)

function wait_scale_ready(host, port, max_wait=90s) -> bool:
    deadline = now() + max_wait
    while now() < deadline:
        try:
            resp = send_command(host, port, "R20F01,001")
            if resp.startswith("W20F"): return true
        except Timeout: pass
        sleep(2s)
    return false

function delete_all_plu(host, port):
    resp = send_command(host, port, "C43A02")
    assert "C003:O02" in resp
    assert wait_scale_ready(host, port)

function write_plu(host, port, dept, plu, name, price_per_kg, barcode_fmt=2):
    price = round(price_per_kg * 100)
    cmd = build_w02_command(dept, plu, name, price, barcode_fmt)
    send_command(host, port, cmd)
    resp = send_command(host, port, f"R13F{dept:02d}{plu:06d},00")
    assert parse_name(resp) == name
    assert parse_price(resp) == price
```

Dil / platform bağımsız: Python `socket`, C# `TcpClient`, Node `net`, Java `Socket` — hepsi aynı mantık.

---


## B.6 Test

### netcat (Linux/macOS)
```bash
nc terazi_ip 20304
R13F01000001,00
```

### PowerShell (tek satır)
```powershell
$ c = New-Object System.Net.Sockets.TcpClient("192.168.1.63", 20304)
$ s = $c.GetStream()
$ w = [Text.Encoding]::Latin1.GetBytes("R13F01000001,00`n")
$s.Write($w,0,$w.Length)
# yanıtı oku...
```

### Python
```python
import socket
s = socket.create_connection(("192.168.1.63", 20304), timeout=5)
s.sendall(b"R13F01000001,00\n")
print(s.recv(4096).decode("latin-1"))
```

---


### B.6.1 Sorunlar sorunlar

| Belirti | Olası neden | Çözüm |
|---------|-------------|--------|
| TCP bağlanamıyor | Yanlış IP/port, firewall | 20304, aynı subnet |
| `C43A02` sonrası timeout | Silme arka planda sürüyor | Poll ile bekle, hemen yazma |
| `W52:O01` ama isim değişmedi | W02 kaydı güncellenmedi | W02A kullan |
| `C02F14` | Format / alan hatası | R13 ile doğrula; alan uzunluklarını kontrol et |
| Türkçe karakter bozuk | UTF-8 gönderilmiş | CP1254 kullan |
| Barkod kasada okunmuyor | Format no / tip uyumsuz | W20 ile format # ve CODE128 tipini eşle |

---


### B.6.2 CLWorks ile ilişki

- **CLWorks:** CAS’ın resmi PC yazılımı; aynı protokolü kullanır.
- **Metin protokolü:** CLWorks “Communication” / “Download” işlemlerinin TCP üzerindeki ham hali.
- Üretici PDF (CASPRTC / CLWorks Protocol) alan ID’lerinin tam listesini içerir; bu rehber günlük entegrasyon için yeterli alt kümedir.

---


### B.6.3 Komut özeti özeti

| İşlem | Komut |
|--------|--------|
| Canlılık | `R20F01,001` |
| PLU oku | `R13F{dept}{plu},00` |
| PLU sil | `C43F13,{dept}{plu}` |
| Tüm PLU sil | `C43A02` |
| Barkod format | `W20F08,{no}L...` |
| PLU yaz | `W02A{plu},01L...` |

---


## B.7 Lisans ve sorumluluk

Protokol CAS / CLWorks’e aittir. Farklı firmware sürümlerinde alan ID’leri veya timeout’lar değişebilir. Üretim ortamında mutlaka **hedef terazi modeli üzerinde** doğrulama yapın.

Bu rehber, üçüncü parti yazılım geliştiricileri için genel entegrasyon notudur; belirli bir ticari ürüne özel değildir.


---

*Son güncelleme: Haziran 2026 — [Peavepuf/CAS-CL3000-Communication](https://github.com/Peavepuf/CAS-CL3000-Communication)*
