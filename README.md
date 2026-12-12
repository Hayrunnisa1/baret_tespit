# Baret Tespit Modeli (YOLOv8)

Bu depo, baret tespiti amacıyla **YOLOv8** kullanılarak eğitilmiş nesne tespiti çalışmasına aittir.

## Kullanılan Araçlar ve Süreç
- **Veri Seti:** Roboflow (`Hard-Hat-Helmet-Detection--1`)
- **Eğitim Ortamı:** Google Colab (T4 GPU, `yolov8n.pt`)
- **Model Dosyası:** `best (1).pt`
- **İnceleme ve Test:** Antigravity IDE

## Temel Kavramlar
- **Bounding Box:** Tespit edilen baretin konumu için çizilen sınır kutusu.
- **IoU:** Tahmin kutusu ile gerçek etiket kutusunun örtüşme oranı.
- **Precision / Recall / mAP:** Modelin doğru tespit oranını ve genel başarımını özetleyen metrikler.
