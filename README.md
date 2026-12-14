# Age-of-Empires-3-Modlama

Bu rehber, oyun dosyalarını `.bar` arşivinden çıkartma, `.xmb` dosyalarını `.xml` formatına dönüştürme ve **Additive Data Mod** yöntemiyle yalnızca ilgili parametreleri değiştirerek mod oluşturma adımlarını özetler.

---

## 1. Gerekli Araçlar
**[Resource Manager](https://github.com/eBaeza/Resource-Manager)** >>>>> *[Çalışması için sistemde .NET Desktop Runtime kurulu olmalıdır.](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)*

---

## 2. Orijinal Oyun Dosyalarını Çıkartma (Extract)
1. **Resource Manager** programını açın ve **File > Open** üzerinden oyunun veri arşivini seçin:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\AoE3DE\Game\Data\Data.bar
   ```
2. İlgili dosyaları seçip **Extract** butonuna basın (veya tüm arşivi çıkartın).
3. **Extraction Settings** penceresinde:
   * **Extraction Path:** Orijinal oyun dosyalarına zarar vermemek için masaüstünde ayrı bir çalışma klasörü seçin.
   * **.XMB (.XML) Settings:** **Auto Convert .XMB files to .XML** kutucuğunu işaretleyin.
4. **Extract** butonuna tıklayarak dosyaları okunabilir `.xml` formatında dışarı aktarın.

---

## 3. Mod Klasör Yapısı ve Konumu
Yerel modlar şu dizinde yer alır:
```text
C:\Users\<KullanıcıAdı>\Games\Age of Empires 3 DE\<SteamID>\mods\local\
```

Mod klasörünün iç yapısı oyunun kendi `Data` hiyerarşisiyle birebir eşleşmelidir:
```text
MODADI/
├── mod.json
└── data/
    ├── protomods.xml
    ├── protoy.xml
    ├── abilities/
    │   └── abilities.xml
    └── Fonts/
        └── fonts2.xml
```

---

## 4. Kısmi XML Düzenleme (`protomods.xml`)
100.000+ satırlık `protoy.xml` dosyasının tamamını kopyalamak yerine, yalnızca değiştirmek istediğiniz değerleri `protomods.xml` dosyasına yazarak mevcut oyun verisiyle birleştirebilirsiniz.

* **Kök etiket:** `<proto version="7">` yerine `<protomods>` kullanılmalıdır.
* **Birleştirme modu (`mergeMode`):**
  * `mergeMode="replace"` tüm birim bloğunu sıfırdan yazar; eksik etiket bırakılırsa birim oyundan kaybolur.
  * `mergeMode="modify"` yalnızca hedeflenen alt etiketi günceller, birimin geri kalan tüm özelliklerini korur.
* **Kodlama:** Dosya `UTF-16` olarak kaydedilmelidir.

### Örnek: Mod.json Dosyası içeriği (`mod.json`)
```json
{
  "Title": "Baradrim Gatherer Limit x2",
  "Description": "Binalardaki toplayıcı limitlerini 10'dan 20'ye çıkartır",
  "Category": "Data",
  "Version": "1.0.0",
  "Author": "Baradrim",
  "TargetVersion": "Definitive Edition"
}
```

### Örnek: Toplayıcı Sınırını İkiye Katlama (`protomods.xml`)
```xml
<?xml version="1.0" encoding="UTF-16"?>
<protomods>
  <unit name="Mill">
    <gathererlimit mergeMode="modify">20</gathererlimit>
  </unit>
  <unit name="Plantation">
    <gathererlimit mergeMode="modify">20</gathererlimit>
  </unit>
  <unit name="ypRicePaddy">
    <gathererlimit mergeMode="modify">20</gathererlimit>
  </unit>
  <unit name="Farm">
    <gathererlimit mergeMode="modify">20</gathererlimit>
  </unit>
</protomods>
```
