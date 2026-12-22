# hsv-detect

OpenCV kullanarak videolarda HSV renk uzayı + CLAHE kontrast eşitleme ve ikili aralık yöntemiyle siyah şerit/çizgi tespiti yapan Python betiği.

## Dosyalar

- `1.py` — Şerit tespit betiği (trackbar ayarları ve kısayol tuşları destekli)

## Kullanım

```bash
pip install opencv-python numpy
python3 1.py --video path/to/video.mp4 --show-mask --resize 640
```

## Kısayollar

- `q` / `ESC`: Çıkış
- `p`: Duraklat / Devam et
- `s`: Ekran görüntüsü kaydet
- `1` / `2` / `3`: Video içinde atla
- `r`: Sıfırla
