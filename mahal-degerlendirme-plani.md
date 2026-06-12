# DesignLoop → Mahal Değerlendirme Platformu: Durum Tespiti ve Dönüşüm Planı

> Vizyon: Mimar önce **proje bağlamını** girer (konsept, bütçe sınıfı, malzeme paleti,
> işveren beklentileri); sonra tasarladığı her yeni **mahalli** (render + bilgi) bu bağlama
> göre **değerlendirtir** (puanlama, eleştiri, eksik tespiti); revize eder, tekrar değerlendirtir.
> Proje boyunca süren bir geri bildirim döngüsü.

---

## 1. Mevcut Durum Özeti

DesignLoop bugün, iç mimari odaklı tek sayfalık bir prototip: kullanıcı kat planı + render
yükler, Gemini ile metraj çıkarımı (vision takeoff) ve tasarım kritiği yapılır, ardından
brief seçimleriyle tasarım **alternatifleri üretilir** ve görsel render'lar oluşturulur.
Yanında 8 kategorili bir maliyet veritabanı (66 kalem, TRY fiyatlı), malzeme motoru
(bütçe etkisi, "look for less", malzeme pasaportu) ve 6 hub'lı (renk / malzeme / aydınlatma /
plan / mobilya / akustik) bölge bazlı değerlendirme altyapısı var.

**Kritik tespit:** Vizyonun iskeleti zaten kurulu durumda — dokümanların önerdiğinden ileride:

- **Proje → Mahal hiyerarşisi var.** IndexedDB'de `projects` ve `spaces` store'ları mevcut;
  dashboard'da çoklu proje listesi, proje altında mahal oluşturma (`createSpaceForProject`,
  script.js:2842) çalışıyor.
- **Proje bağlamı tüm AI çağrılarına enjekte ediliyor.** `buildProjectContextDirective`
  (server.js:257) proje adı, müşteri, kimlik notu, global palet, preset'ler ve "tasarım
  profili (anayasa)"yı her prompt'un başına ekliyor.
- **Hub değerlendirmeleri puan üretiyor.** `/api/hub-evaluate` 0-10 puan, özet,
  artılar/eksiler, öneriler ve metrikler döndürüyor.

Yani sorun "sıfırdan kurmak" değil; **ağırlık merkezini kaydırmak**: uygulama bugün
*üretim* (alternatif + render üretme) odaklı, vizyon ise *değerlendirme* (mimarın kendi
tasarımını bağlama göre denetletmesi) odaklı.

---

## 2. Özellik Sınıflandırması

### A. Aynen kullanılır
| Özellik | Konum | Not |
|---|---|---|
| Proje/Mahal veri modeli + IndexedDB | db.js (projects, spaces, media, settings) | Vizyonun omurgası hazır |
| Proje bağlamı direktifi | server.js:257 `buildProjectContextDirective` | Genişletilecek ama mekanizma doğru |
| Hub değerlendirme endpoint'i + puan şeması | server.js:152 `/api/hub-evaluate` | Rubrik motorunun çekirdeği |
| Vision takeoff (metraj) | `/api/analyze` | Bütçe uyumu denetimi için girdi |
| Segmentasyon + bölge overlay | `/api/segment`, script.js:12372+ | Eleştiriyi bölgeye bağlamak için |
| Maliyet DB + MaterialEngine | cost-database.json, material-engine.js | Bütçe sınıfı uyumu denetiminin motoru |
| `CrossSpaceIntelligence` | material-engine.js | Mahaller arası tutarlılığın embriyosu |

### B. Dönüştürülerek kullanılır
| Bugün | Vizyonda |
|---|---|
| Proje oluşturma modalı (ad, müşteri, tip, not — index.html:883) | **Proje Bağlamı Sihirbazı**: konsept anlatısı, bütçe sınıfı + toplam bütçe, malzeme paleti, stil referansları, işveren beklentileri, kırmızı çizgiler |
| Step 3 "Tasarım Briefi" (mahal başına seçimler) | Büyük kısmı **proje seviyesine** taşınır (konsept yönü, palet, bütçe tonu proje DNA'sıdır); mahalde sadece mahale özgü bilgiler kalır (fonksiyon, kullanıcı profili) |
| 6 ayrı hub değerlendirmesi | Tek tıkla **birleşik mahal değerlendirmesi**: tüm boyutlar + bağlam uyumu tek rubrikte; hub'lar detay/derinleşme görünümü olur |
| Step 13 Rapor | **Mahal değerlendirme karnesi** + proje seviyesinde tutarlılık panosu |
| `summary`/kritik çıktısı (10 kategori) | Bağlama demirlenmiş rubrik: konsept tutarlılığı, palet uyumu, bütçe uyumu, mahaller-arası tutarlılık eklenir |

### C. Vizyon dışı — arka plana alınabilir (silinmesi şart değil)
- **Step 10 "Üretim" (alternatif konsept üretimi)** ve **Step 11 "Render" (görsel üretim)**:
  Vizyonda mimar tasarımı *kendisi* yapıyor; AI üretmiyor, değerlendiriyor. Bu modüller
  "revizyon önerisini görselleştir" şeklinde opsiyonel bir yardımcıya dönüşebilir, ama MVP
  akışından çıkarılmalı.
- `katplani.jpeg` / `render.png` placeholder'ları, brief'teki alternatif sayısı slider'ı.

---

## 3. Eksik Yapı Taşları

1. **Zengin proje bağlamı modeli.** Bugünkü bağlam ince (ad, müşteri, not, palet, preset).
   Eksik: konsept anlatısı (serbest metin + AI ile damıtılmış "Proje DNA"sı), bütçe sınıfı
   ve/veya m² birim bütçe hedefi, zorunlu/yasaklı malzemeler, stil referans görselleri,
   işveren beklenti listesi.
2. **Değerlendirme rubrik motoru.** Hub puanları var ama bağımsız ve görsel-genel; bağlama
   karşı denetim yapan, ağırlıklandırılmış, tekrarlanabilir bir rubrik yok. Gerekli boyutlar:
   - Konsept/DNA tutarlılığı (proje anlatısına uyum)
   - Malzeme paleti uyumu (tespit edilen malzemeler vs. proje paleti — MaterialEngine ile)
   - Bütçe uyumu (takeoff × cost-db = tahmini maliyet vs. bütçe sınıfı)
   - Mekânsal/ergonomik kalite (mevcut plan/mobilya hub'larından)
   - Mahaller-arası tutarlılık (diğer mahallerin kararlarıyla çelişki)
3. **Revizyon geçmişi / versiyon karşılaştırma.** Mahal başına değerlendirme **versiyonları**
   yok: v1 puan 6.2 → revizyon → v2 puan 7.8, kriter bazında delta. Döngünün kalbi bu.
4. **Proje tutarlılık panosu.** Proje ekranında mahallerin puan özeti, toplam bütçe durumu,
   palet sapmaları yok.
5. **Sunucu tarafı kalıcılık (ileride).** Her şey IndexedDB'de — tek cihaz/tek kullanıcı.
   Prototip için yeterli; ekip/çoklu cihaz hedeflenirse SQLite + basit auth gerekir.

---

## 4. Hedef Mimari

### Veri modeli (IndexedDB v3)
```
Project
├─ identity: name, client, type, notes
├─ context (YENİ):
│   ├─ conceptNarrative (serbest metin) + dna (AI damıtması: 5-8 ilke)
│   ├─ budget: { class: ekonomik|orta|üst|premium, totalTRY?, perM2TRY? }
│   ├─ materialPalette: { required[], preferred[], banned[] }  ← cost-db id referanslı
│   ├─ globalPalette (mevcut), styleReferences[] (media id)
│   └─ clientExpectations[], redLines[]
└─ Space (mahal)
    ├─ identity: name, function, areaM2, userProfile
    ├─ media[] (render'lar, plan)
    ├─ takeoff[] (mevcut)
    └─ evaluations[] (YENİ — versiyonlu):
        { version, createdAt, mediaIds, overallScore,
          criteria: [{ key, label, score, weight, findings[], suggestions[] }],
          budgetCheck: { estimatedTotal, target, status },
          contextSnapshot }   ← hangi bağlama göre puanlandığı kayıtlı kalır
```

### Yeni/dönüşen API
- **`POST /api/evaluate-space`** (yeni; `/api/hub-evaluate` altyapısını genelleştirir):
  girdi = mahal render(lar)ı + mahal bilgisi + takeoff + **tam proje bağlamı** + önceki
  değerlendirme özeti; çıktı = rubrik JSON (üstteki `evaluations[]` şeması).
  Bütçe denetimi LLM'e bırakılmaz: takeoff × cost-db hesabı **deterministik** yapılır
  (MaterialEngine), sonuç prompt'a veri olarak verilir, LLM yorumlar.
- `buildProjectContextDirective` genişletilir: bütçe, palet kısıtları, DNA ilkeleri,
  kırmızı çizgiler eklenir.

### Hedef kullanıcı akışı
1. Proje oluştur → **Bağlam Sihirbazı** (konsept, bütçe, palet, beklentiler) → AI "Proje DNA"sını damıtır, mimar onaylar.
2. Mahal ekle → ad, fonksiyon, m², render + (ops.) plan yükle.
3. **"Değerlendir"** → metraj + segmentasyon arka planda → rubrik karnesi: genel puan, kriter kartları, bölgeye işaretlenmiş bulgular, bütçe durumu.
4. Mimar revize eder, yeni render yükler → **yeniden değerlendir** → v2 karnesi + v1 ile delta.
5. Proje panosu: tüm mahallerin puanları, toplam bütçe, tutarlılık uyarıları.

---

## 5. Fazlı Yol Haritası

### Faz 1 — MVP: Bağlam + Tek Atımlık Değerlendirme (~1-1.5 hafta eşdeğeri iş)
Hedef: "proje bağlamı gir → mahal yükle → karne al" uçtan uca çalışsın.
- **db.js**: şema v3 — `project.context`, `space.evaluations[]` (migration ile).
- **index.html + script.js**: proje modalı → bağlam sihirbazına genişletme (bütçe sınıfı,
  palet seçimi cost-db'den, konsept metni); mahal ekranına "Değerlendir" butonu + karne
  görünümü (mevcut hub kart bileşenleri yeniden kullanılır).
- **server.js**: `/api/evaluate-space` endpoint'i; `buildProjectContextDirective`
  genişletmesi; deterministik bütçe hesabını prompt'a veri olarak ekleme.
- **Akış sadeleştirme**: Step 10/11 (üretim/render) navigasyondan gizlenir (kod silinmez).

### Faz 2 — Revizyon Döngüsü
- Değerlendirme versiyonlama UI'ı: zaman çizelgesi, v(n) vs v(n-1) kriter bazlı delta,
  "çözülen / hâlâ açık / yeni" bulgu sınıflaması (önceki bulgular prompt'a verilir).
- Bulguları segmentasyon bölgelerine pinleme (mevcut overlay altyapısıyla).

### Faz 3 — Proje Panosu ve Mahaller-Arası Tutarlılık
- Proje ekranı: mahal puan kartları, toplam tahmini maliyet vs. bütçe, palet sapma uyarıları.
- `CrossSpaceIntelligence` genişletmesi: malzeme/renk kararlarının mahaller arası çapraz
  denetimi; değerlendirme prompt'una "diğer mahallerde şunlar kullanıldı" özeti.

### Faz 4 — Kalite, Rapor ve Refactor
- Karne dışa aktarımı (HTML rapor altyapısı dönüştürülür), işveren diline çeviri modülü.
- flow_analysis'te listelenen prompt sorunlarının temizliği: hardcoded "cafeteria",
  mock/API şema uyuşmazlığı (kritik puan alanları), TR/EN karışıklığı, token verimsizliği.
- script.js (23k satır) modüllere bölünür: `js/state.js`, `js/api.js`, `js/evaluation.js`,
  `js/segmentation.js`, `js/project-context.js` (plan-v3'teki yapı temel alınır).
- (Opsiyonel) Step 10/11 "revizyon önerisini görselleştir" olarak geri açılır.

---

## 6. Riskler ve Kararlar

- **Rubrik güvenilirliği**: LLM puanları oynak olabilir → kriter tanımları + puan çapaları
  (anchor açıklamaları) prompt'a gömülür; bütçe gibi hesaplanabilir kriterler deterministik
  hesaplanır; `contextSnapshot` ile puanın hangi bağlama göre verildiği saklanır.
- **Monolit script.js**: Faz 1'de büyük refactor'dan kaçınılır (risk); modülleşme Faz 4'e.
- **Tek kullanıcı varsayımı**: IndexedDB ile devam; sunucu DB kararı kullanım görülünce.
- **Üretim özelliklerinin kaderi**: Gizlenir, silinmez — mimar talebine göre Faz 4'te
  "öneri görselleştirme" olarak dönebilir.
