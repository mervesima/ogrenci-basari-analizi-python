
#  Öğrenci Çalışma Alışkanlıkları ve Akademik Başarı Analizi

Bu proje, öğrencilerin haftalık ders çalışma sürelerinin final notları üzerindeki etkisini veri madenciliği yöntemleriyle analiz eder. İki farklı veri seti birleştirilerek, çalışma süresinin başarıya etkisi istatistiksel ve görsel olarak incelenmiştir.

##  Kullanılan Teknolojiler ve Kütüphaneler
* **Python 3.x**
* **Pandas:** Veri okuma, temizleme ve `Ogrenci_ID` üzerinden veri birleştirme (Merging).
* **Matplotlib:** Analiz sonuçlarının görselleştirilmesi (Scatter Plot).
* **Numpy:** Kategorik verilerde yoğunluğu görebilmek için "Jittering" tekniğinin uygulanması.

## Analiz Süreci 
Proje kapsamında aşağıdaki veri bilimi adımları izlenmiştir:
1. **Veri Entegrasyonu:** `ogrenci_calisma_aliskanliklari.csv` ve `ogrenci_akademik_basari.csv` dosyaları `Inner Join` ile birleştirildi.
2. **Veri Ön İşleme:** Gereksiz sütunlar `.copy()` ile ayıklandı ve `dropna()` ile eksik veriler temizlendi.
3. **Görselleştirme:** Çalışma süreleri 1-4 arası tam sayı olduğu için noktaların üst üste binmesini önlemek adına **Jitter** (rastgele küçük kaydırmalar) eklendi.

## Analiz Sonucu
Yapılan analizde, haftalık çalışma süresi kategorisi yükseldikçe (3. ve 4. seviye), final notlarının 10-20 puan bandında daha yoğun toplandığı görülmüştür. Bu durum, düzenli çalışmanın akademik başarıyı pozitif yönde etkilediğini desteklemektedir.

## Proje Görseli
![Analiz Grafiği](grafik.jpeg)

---
**Hazırlayan:** Merve Sima Yüksel
