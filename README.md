# Gözümü kapatınca beyin dalgalarım nasıl değişir?

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/metetuncer/EEG_test/blob/main/goz_acik_kapali_alpha.ipynb)

EEG analizine giriş projesi. Açık bir veri setinde **göz açık** ve **göz kapalı** dinlenme kayıtlarını karşılaştırıp, göz kapalıyken **alpha dalgalarının** (8-12 Hz) güçlendiğini gösteriyorum.

## Veri

[PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/): 64 kanal, 160 Hz. İlk 10 katılımcının 1. kaydı (1 dk, göz açık) ve 2. kaydı (1 dk, göz kapalı) kullanıldı. Veri notebook içinde otomatik indiriliyor.

## Yöntem

1. Veriyi [MNE-Python](https://mne.tools) ile yükleme
2. 1-40 Hz band-pass filtre
3. Görsel bölgedeki O1, Oz, O2 kanallarında Welch yöntemiyle güç spektrumu (PSD)
4. Alpha gücü oranı: `alpha gücü (göz kapalı) / alpha gücü (göz açık)`

## Sonuçlar

Göz kapalıyken 10 Hz civarında belirgin bir tepe oluşuyor:

![1. kişinin güç spektrumu](figures/psd_kisi1.png)

10 kişinin 10'unda da göz kapalıyken alpha gücü arttı (ortanca oran ≈ 9 kat). Artış kişiden kişiye çok değişiyor (1.1 kat ile 29 kat arası):

![10 kişide alpha oranları](figures/oranlar_10_kisi.png)

## Kısıtlar

- Sadece 10 kişi ve kişi başı 1'er dakikalık kayıt
- Göz kırpma gibi artefaktlar temizlenmedi
- İstatistiksel test yapılmadı

## Çalıştırma

En kolayı yukarıdaki **Colab'da aç** düğmesi. Kendi bilgisayarında:

```
pip install -r requirements.txt
jupyter notebook goz_acik_kapali_alpha.ipynb
```
