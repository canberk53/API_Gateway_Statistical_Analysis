# PROJE 4: API Gateway Performans Metriklerinin İstatistiksel Analizi

## 📖 Proje Açıklaması
Bu proje, 2025-2026 Bahar Dönemi "Veri Bilimi İçin İstatistik" dersi kapsamında hazırlanmış bir bitirme projesidir [2]. Projenin temel amacı, bir sistemin (API Gateway) performans metriklerini, kuyruk gecikmelerini (latency) ve throughput değerlerini istatistiksel ve olasılıksal yöntemler kullanarak analiz etmektir [3]. 

Proje kapsamında aşağıdaki veri bilimi ve istatistik adımları uygulanmıştır:
* **Veri Simülasyonu:** Sistem loglarından sentetik veri üretimi ve keşfi [4].
* **SLA Uyumluluk Analizi:** P95 < 200ms hedefi doğrultusunda yüzdelik (percentile) hesaplamaları [4].
* **Merkezi Limit Teoremi (MLT):** Sistemin günlük ortalamalarının standart normal dağılıma yakınsamasının ispatı ve Q-Q Plot analizi [4].
* **Anomali Tespiti:** |Z| > 3 standart sapma kuralı kullanılarak sistemdeki kriz (outlier) günlerinin algoritmik olarak yakalanması [4].
* **Hipotez Testleri:** Sistemin hafta içi ve hafta sonu performans farklarının Welch's T-Testi (p-değeri) ile sınanması [4].

## 📊 Veri Seti (Veri Seti 4B)
Projede kullanılan veri seti, dışarıdan hazır alınmamış olup proje yönergesinde istenilen "Veri Seti 4B: API Gateway Metrics (Sentetik)" gereksinimlerine göre Python üzerinde üretilmiştir [5]. 
Sistem davranışı iki farklı Gauss (Normal) dağılımıyla modellenmiştir:
* **Normal (Stabil) Günler:** Beklenen değer $\mu = 120$ ms ve standart sapma $\sigma = 15$ ms [5].
* **Anomali (Kriz) Günleri:** Beklenen değer $\mu = 200$ ms ve standart sapma $\sigma = 30$ ms [5].
* Çalışmanın tekrarlanabilirliği (reproducibility) için `np.random.seed(42)` sabiti kullanılmış olup toplamda 30.000 istek loglanmıştır [6].

## 📂 Dosya Yapısı
Proje klasörü aşağıdaki teslim dosyalarından oluşmaktadır [1]:
* `main_analysis.ipynb`: Sentetik veri üretimini, modellemeyi, testleri ve görselleştirmeleri içeren ana Jupyter Notebook dosyası.
* `report.pdf`: İstatistiksel analizlerin, felsefi çıkarımların (Tip 1 Hata, p-değeri yorumlamaları) ve SRE önerilerinin bulunduğu, Colab üzerinden export edilmiş detaylı akademik rapor.
* `README.md`: Proje dokümantasyonu (Bu dosya).
* `requirements.txt`: Projenin bağımlılıklarını listeleyen dosya.

## 🛠️ Gereksinimler
Bu projeyi kendi ortamınızda çalıştırmak için aşağıdaki Python kütüphanelerine ihtiyacınız vardır [7, 8]:
* `numpy`
* `pandas`
* `scipy`
* `matplotlib`
* `seaborn`

Bağımlılıkları tek seferde kurmak için terminalinizde şu komutu çalıştırabilirsiniz:
```bash
pip install -r requirements.txt
🚀 Nasıl Çalıştırılır?
Repoyu bilgisayarınıza klonlayın veya .ipynb dosyasını indirin.
Bilgisayarınızda Jupyter Notebook / JupyterLab ortamını açın veya dosyayı doğrudan Google Colab ortamına yükleyin.
main_analysis.ipynb dosyasını açın.
Çıktıların tekrarlanabilir (reproducible) olması için yukarıdaki Python kütüphanelerinin kurulu olduğundan emin olun
.
Hücreleri sırasıyla (veya 'Run All' komutuyla) çalıştırarak sentetik veri simülasyonunu, dağılım histogramlarını, anomali günlerini ve SLA hipotez çıktılarını görüntüleyebilirsiniz.