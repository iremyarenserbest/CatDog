# Kedi ve Köpek Görüntü Sınıflandırma

Bu projede, kedi ve köpek görsellerini sınıflandıran bir derin öğrenme modeli geliştirilmiştir.

## Projenin Amacı

Görselleri ön işleme adımlarından geçirerek bir görüntünün kedi mi yoksa köpek mi olduğunu tahmin eden bir sınıflandırma modeli oluşturmak.

## Kullanılan Teknolojiler

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib

## Uygulanan Adımlar

1. Eğitim ve doğrulama veri setlerinin yüklenmesi
2. Görsellerin sınıf dağılımlarının incelenmesi
3. Görsellerin 150 × 150 piksel boyutuna getirilmesi
4. Görsellerin RGB formatında işlenmesi
5. Görsellerin modele uygun biçimde ölçeklendirilmesi
6. Derin öğrenme modelinin oluşturulması
7. Modelin eğitim ve doğrulama verileriyle eğitilmesi
8. Doğruluk ve kayıp değerlerinin görselleştirilmesi
9. Örnek görseller üzerinde tahmin yapılması

## Model Sonucu

Model, doğrulama veri setinde yaklaşık **%92 doğruluk** elde etmiştir.

## Kurulum

```bash
pip install tensorflow keras opencv-python numpy matplotlib
```

## Veri Yapısı

Veri klasörlerini aşağıdaki şekilde düzenleyin:

```text
data/
├── train/
│   ├── cats/
│   └── dogs/
└── validation/
    ├── cats/
    └── dogs/
```

Kod içinde mutlak dosya yolları yerine göreli yollar kullanın:

```python
train_dir = "data/train"
validation_dir = "data/validation"
```

## Çalıştırma

Jupyter Notebook dosyasını açın ve hücreleri sırasıyla çalıştırın.

## Geliştirme Fikirleri

- Data augmentation uygulamak
- EarlyStopping kullanmak
- Transfer learning ile MobileNetV2 veya ResNet denemek
- Confusion Matrix ve Classification Report eklemek
- Streamlit ile görsel yükleme arayüzü geliştirmek
