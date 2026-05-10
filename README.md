# 🤖 Price Action AI Trading Bot

**Yapay Zekâ ile Sistematik Trading Bot / Sisteminin Geliştirilmesi**

> "Bu proje, trading dünyasında AI devrimi yaratabilir. Siz olmadan bu proje mümkün değil. Birlikte başaracağız. Price action + AI kombinasyonuna ilk katılanlar olmak ister misiniz?"

---

## 📌 Proje Hakkında

Kapsamlı araştırma ve price action kaynaklarından yararlanarak hazırladığım, **291 sayfalık, görsel ve metin entegrasyonlu bir price action kitabı** oluşturdum. Bu kitaptaki bilgiler, bir insan tarafından kullanılırsa **istatistiksel olarak yüksek başarı oranı sağlayabilmesi ve ciddi miktarlarda para kazanması** mümkündür.

**Ancak bu sistemin tek zayıflığı vardır: İnsan duyguları.**

Bu projede, kitabın tüm bilgisini bir **yapay zekâ modeline aktararak**, duygusuzluk avantajına sahip bir trading bot / sistem geliştirmek istiyorum. Bot / sistem, kitapta yer alan bilgileri kullanarak:

- ✅ Price action metodolojilerini, stratejilerini uygulayacak
- ✅ R:R Setup yönetimi, bütçe yönetimi ve risk yönetimi yapacak
- ✅ İstatistikleri, referans gösterilecek çıktıları, hataları, varsa gelişimi ve gerilemeyi gösterecek
- ✅ Aylık düzenli kontrol mekanizması ile raporlama, yıl sonunda kapsamlı kontrol, gelecek yıl planlaması, eksik konuların ve geliştirilebilir alanların saptanmasını yapacak
- ✅ Gerçek zamanlı piyasa verilerine göre karar verecek ve işlem açıp sonlandıracak
- ✅ Sistematik ve tutarlı kalacak

---

## 🎯 Bu Projede Neler Yapılmak İsteniyor?

### Hedef
Kitabın tüm price action bilgisini, AI ajanına aktararak, **canlı piyasada özerk işlemler gerçekleştiren bir bot / sistem** geliştirmek.

### Neden Bu Proje?
- Price action bilgisi insanda yüksek başarı oranı sağlar
- **Ancak insanın duygusal kararları bu sistemi bozar**
- Bir bot, sistemi bozacak duyguyu ortadan kaldırır
- Sonuç: Tutarlı, karlı, duygusuz işlemler

---

## 🔐 Kaynaklar Hakkında

Bu projenin temelini oluşturan **price action kitabı** gizli tutulacaktır. Kitap:
- Kişisel araştırma ve bilgi birikimimin ürünü
- Kimseyle paylaşılmayacak
- Yalnızca projeye **doğrudan katkıda bulunacak seçili kişilere** örnek sayfalar özel olarak gösterilecek

**Projenin gücü buradan gelir. Bu bilgiyi AI'ya aktarma sürecinde yardıma ihtiyacım var.**

---

## 🛠️ Projenin En Kritik Teknik Zorlukları

### **1. Görsel İçeriğin AI'ya Aktarımı** ⚠️ KRİTİK
Kitabım metin ve **teknik görsellerin** (grafik üzerindeki PA metodolojileri ve stratejileri, mum yapıları, fiyat hareketleri) güçlü entegrasyonundan oluşuyor.

**Sorun:**
- Standart metin modellerinin metin üzerinde yetkinliği iyi biliniyor
- **Ancak teknik görselleri anlayan bir AI'ya bu bilgiyi nasıl aktaracağım?**
- Multimodal modeller (GPT-4o, Claude, Gemini) umut verici, ama tek başına yeterli mi?

**Çözüm arıyorum:**
- Görsel veriyi ön işlemede nasıl yapılandırmalıyım? (OpenCV, vb.)
- Fine-tuning, RAG, ajan mimarisi, veya başka makine öğrenmesi yaklaşımlarından hangisi daha uygun?
- Multimodal modeller + başka teknolojiler kombinasyonu nedir?

---

### **2. Mimariye İlişkin Sorular**

#### Model ve Eğitim Altyapısı
- Fine-tuning mi yoksa RAG (Retrieval-Augmented Generation) mi?
- Ajan tabanlı mimari uygun mu?
- Python + OpenCV + LangChain + LlamaIndex kombinasyonu nasıl kurgulanmalı?

#### Geliştirme Ortamı
- Claude Code, Cursor, Codex: Hangisi bu proje için daha uygun?
- VS Code tabanlı iş akışı mı tercih edilmeli?
- macOS vs Windows: Proje açısından fark var mı?

#### Veri ve İş Akışı
- Kitabı Markdown'a dönüştürmenin en etkili yolu nedir?
- Yapılandırılmış prompt mimarileri nasıl kurulmalı?
- LangChain/LlamaIndex entegrasyonu öncelikli mi?

#### Canlı Piyasa Entegrasyonu
- Botun real-time veri akışına (API, broker) nasıl bağlanacağı?
- Karar mekanizması nasıl kurgulanacak?
- Risk yönetimi ve position sizing nasıl otomatize edilecek?

---

## 🤝 Neye İhtiyacım Var? (Katkıda Bulunabilecek Alanlar)

Bu projede yardımcı olabilecek **tüm uzmanlık alanlarına** ihtiyacım var:

### Aktif Olarak Aranan Alanlar:

| Uzmanlik | Rol | Yapacağı İşler |
|----------|-----|-----------------|
| **Multimodal AI** | Kritik | Görsel + metin modellemesi, multimodal API entegrasyonu |
| **Görüntü İşleme** | Kritik | OpenCV, görsel ön işleme, feature extraction |
| **LLM & Prompt Eng.** | Kritik | Prompt tasarımı, model fine-tuning, RAG mimarisi |
| **Python Geliştirme** | Önemli | Core bot kodu, API entegrasyonları |
| **AI Ajanları** | Önemli | Ajan mimarisi, karar mekanizması |
| **Trading/Finans** | Destek | Price action stratejisi, risk yönetimi |
| **DevOps/Infrastructure** | Destek | Deployment, real-time sistem mimarisi |
| **Veri Bilimi** | Destek | Veri yapılandırması, analiz |

---

## 💡 Katkıda Bulunanlara Ne Olacak?

Eğer siz bu projede aktif olarak katkıda bulunursanız:

✅ **Botun karlı işlemlerini ücretsiz kullanabilirsiniz**
- Bot karlı işlem açtığında, bu işlemleri ücretsiz olarak görebilirsiniz
- Trading sinyallerinden faydalanabilirsiniz
- Botun performansını izleyebilirsiniz

✅ **Projede adınız yer alacak**
- Katkıda bulunanlara teşekkür bölümü
- GitHub contributors olarak görüleceksiniz

✅ **Projenin başarısının ortağı olacaksınız**
- Proje başarılı olursa, hizmetin geliştirilmesinde söz sahibi olacaksınız
- Botun performans iyileştirmelerinde yer alacaksınız
- Karlı işlemlerin size sunulması devam edecektir

---

## 📋 Proje Aşamaları

### **Aşama 1: Veri Hazırlama** (Şu an başlamak istiyorum)
- Kitap içeriğini yapılandırılmış formata çevirme
- Görselleri işleme ve metaveri ekleme
- Veri tabanı tasarımı

### **Aşama 2: AI Model Geliştirme** (1-2 ay)
- Multimodal model seçimi ve entegrasyonu
- RAG/Fine-tuning mimarisi
- Prompt engineering

### **Aşama 3: Bot / Sistem Mimarisi** (2-3 ay)
- Real-time veri akışı
- Karar mekanizması
- Broker API entegrasyonu

### **Aşama 4: Test ve Optimizasyon** (1+ ay)
- Backtesting
- Paper trading
- Canlı piyasa (minimal risk)

---

## 🏗️ Mimari Konsept

```
┌──────────────────────┐
│  Price Action Kitabı │ (Gizli, seçili kişilere gösterilir)
│  Metin + Görseller   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────────────────┐
│  Veri Hazırlama & Yapılandırma   │
│  - Markdown dönüşüm              │
│  - Görsel işleme (OpenCV)        │
│  - Yapılandırılmış veri formatı  │
└──────────┬───────────────────────┘
           │
           ▼
┌──────────────────────────────────┐
│  AI Model Katmanı                │
│  - Multimodal Model              │
│  - RAG / Fine-tuning             │
│  - LangChain / LlamaIndex        │
│  - Ajan Mimarisi                 │
└──────────┬─────────────────��─────┘
           │
           ▼
┌──────────────────────────────────┐
│  Trading Bot / Sistem Çekirdeği  │
│  - Karar Mekanizması             │
│  - Risk Yönetimi                 │
│  - Real-time Veri Akışı          │
└──────────┬───────────────────────┘
           │
           ▼
┌──────────────────────────────────┐
│  Broker Entegrasyonu             │
│  - API Bağlantıları              │
│  - Order Yönetimi                │
│  - Position Tracking             │
└──────────┬───────────────────────┘
           │
           ▼
┌──────────────────────────────────┐
│  Canlı Piyasada İşlemler         │
└──────────────────────────────────┘
```

---

## 📞 Nasıl İletişime Geçebilirsiniz?

Bu projede katkıda bulunmak istiyorsanız:

1. **Bu repository'yi izleyin** - Güncellemelerden haberdar olun
2. **GitHub Issues açın** - Sorularınız, önerileriniz, fikirleriniz
3. **Bana doğrudan ulaşın** - DM aracılığıyla (topluluk tavsiyesi sonrası)

**Tartışma konuları (Issues'ta açılabilir):**
- Mimari tasarım
- Teknoloji seçimleri
- Teknik sorunlar ve çözüm yolları
- Katkı koşulları

---

## ⚠️ Yasal Uyarı

- **Eğitim Amaçlı**: Bu proje bilgi paylaşımı ve geliştirme amacıyla oluşturulmuştur
- **Risk Uyarısı**: Trading botları risk içerir. Canlı piyasaya geçmeden yeterince test edin
- **Finansal Tavsiye Değil**: Bu proje finansal tavsiye değildir. Kendi sorumluluğunuzda hareket edin
- **Broker Koşulları**: Kullanacağınız broker'ın otomatik trading kurallarını kontrol edin

---

## 📄 Lisans

Bu proje **Özel Geliştirme Lisansı** altında tutulacaktır.
- Repository'in kodu henüz açık değildir (Private geliştirme aşamasında)
- Katkıda bulunacak kişiler, proje yeterli olunca belirlenecektir

---

## 👤 Proje Sahibi

**priceaction-ai-bot / İbrahim**

Price action kitabı hazırlayarak, bu bilgiyi AI ile birleştirme yolunda proje geliştiren bir geliştirici.

---

**Son Güncelleme**: 2026-05-09

*Bu proje aktif geliştirme aşamasındadır.*
