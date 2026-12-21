[English](./README.md) · **Türkçe**

# Wan 2.2 I2V-A14B · Video Studio

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emrebalkan16/wan-2.2-i2v-colab-video-studio/blob/main/wan_video_studio.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Motor Diffusers](https://img.shields.io/badge/Motor-Diffusers-087F8C)
![Ağırlıklar BF16](https://img.shields.io/badge/A%C4%9F%C4%B1rl%C4%B1klar-BF16-6750cc)
![Video MP4 · 16 fps](https://img.shields.io/badge/Video-MP4%20%C2%B7%2016%20fps-A43421)

Telefonunuzdan bir fotoğraf seçin, hareketi anlatın ve kısa bir MP4 video alın. Türkçe web arayüzü, Colab GPU'sunda Diffusers ile [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B-Diffusers) modelini çalıştırır.

<p align="center">
  <img src="./docs/flow-tr.svg" width="280" alt="Fotoğraf ve açıklama · ngrok · FastAPI · Wan 2.2 I2V-A14B · BF16 · FFmpeg · H.264 · MP4 · 16 fps">
</p>

[![Örnek: İstanbul'da bir çatı terasındaki iki kişinin fotoğrafından üretilen 5 saniyelik video](./docs/sample.jpg)](https://emrebalkan16.github.io/#video)

*[Örnek videoları izleyin](https://emrebalkan16.github.io/#video): yapay zekâyla üretilmiş iki fotoğraftan, İstanbul'da bir çatı terası ve Kapadokya'da gün doğumu, 480p'de 5'er saniye. Her biri RTX PRO 6000 Blackwell üzerinde yaklaşık 7 dk 43 sn'de üretildi. Kişiler gerçek değildir.*

> Yalnızca size ait veya kullanma izniniz olan fotoğrafları kullanın. Gerçek kişileri yer almadıkları durumlarda göstermeyin. Videoların yapay zekâyla üretildiğini belirtin. Fotoğraflar ve açıklamalar ngrok üzerinden Colab oturumunuza iletilir.

## Hızlı başlangıç

1. Colab düğmesiyle [notebook'u](./wan_video_studio.ipynb) açın. **RTX PRO 6000 Blackwell 96 GB** çalışma zamanını seçin. İki 14B uzman model ve metin kodlayıcı BF16'da yaklaşık 64 GB yer kaplar, bu yüzden notebook en az 72 GiB boş GPU belleği ister. Daha küçük GPU'larda 1. adımda `OFFLOAD = True` yapın. Bu ayar çok daha yavaştır.
2. Çalışma zamanında yaklaşık 135 GB boş disk olduğundan emin olun. Sabitlenmiş ağırlıklar Hugging Face'te FP32 olarak durur (117,5 GiB) ve yüklenirken BF16'ya çevrilir.
3. Colab Secrets bölümünde aşağıdaki değerleri ekleyip notebook erişimini açın.

| Anahtar | Değer |
| --- | --- |
| NGROK_TOKEN | [ngrok erişim anahtarı](https://dashboard.ngrok.com/get-started/your-authtoken) |
| VIDEO_PASSWORD | En az 12 karakterlik giriş parolası |
| VIDEO_USERNAME | İsteğe bağlı kullanıcı adı. Varsayılan değer admin. |
| VIDEO_API_KEY | Web arayüzünde isteğe bağlı. API istemcileri için en az 32 karakterlik rastgele anahtar belirleyin. |
| HF_TOKEN | Daha hızlı indirme için isteğe bağlı [Hugging Face anahtarı](https://huggingface.co/settings/tokens) |

4. STOP kapalıyken **Tümünü çalıştır** seçeneğini kullanın. 4. adım modeli indirir ve ilerlemeyi yazdırır. 8. adım HTTPS tünelini açıp QR kodunu gösterir. Oturumu açık tutun.
5. QR kodunu tarayıp giriş yapın. Fotoğraf seçin, hareketi anlatın, 3, 5 veya 8 saniye, 480p veya 720p ve oranı (16:9 yatay, 9:16 dikey veya fotoğraftaki gibi) seçip izni onaylayın. Sayfa ilerlemeyi ve kalan süreyi gösterir. Sayfayı yenilerseniz veya sekmeye geri dönerseniz iş takibi devam eder. Sekmeyi kapatırsanız ilerleme ekranı kaybolur ama iş sunucuda çalışmaya devam eder.

Sahneyi değil hareketi ve kamerayı anlatın. Örnek: "The camera slowly pushes in while her hair moves in the wind." Model ağırlıklı olarak İngilizce ve Çince açıklamalarla eğitilmiştir.

## Oturumu yönetme

İş sayaçları ve GPU belleği için `studio_status()`, sunucu günlüğü için `logs()` çalıştırın. Tüneli ve sunucuyu kapatıp GPU'yu boşaltmak için `stop_studio()` çağırın veya `STOP = True` yapıp yalnızca 10. adımı çalıştırın. Ağırlıklar diskte kalır, 7–8. adımlar stüdyoyu yeniden indirmeden başlatır. Tümünü çalıştırmadan önce STOP değerini False yapın. Notebook'u paylaşmadan önce QR kodu dahil çıktıları temizleyin.

## API

Bilgisayarınızda [.env.example](.env.example) dosyasını .env olarak kopyalayın. Sonunda eğik çizgi olmayan HTTPS adresini ve Colab'da belirlediğiniz API anahtarını girin. `requests` ve `python-dotenv` kurun.

```python
import os, time, requests
from pathlib import Path
from dotenv import load_dotenv

load_dotenv(".env")
base = os.environ["VIDEO_BASE_URL"].rstrip("/")
headers = {"Authorization": "Bearer " + os.environ["VIDEO_API_KEY"],
           "ngrok-skip-browser-warning": "1"}
with open("photo.jpg", "rb") as image:
    r = requests.post(base + "/v1/video/generate", headers=headers, timeout=120,
        files={"image": image},
        data={"prompt": "The camera slowly pushes in while the leaves sway in the wind.",
              "quality": "480p", "seconds": "5", "shape": "16:9", "consent": "yes"})
r.raise_for_status()
job = base + "/v1/jobs/" + r.json()["id"]
while True:
    time.sleep(10)
    r = requests.get(job, headers=headers, timeout=30)
    r.raise_for_status()
    state = r.json()
    if state["state"] == "error":
        raise RuntimeError(state["message"])
    if state["state"] == "done":
        break
    print(state["state"], state.get("step", 0), "/", state["steps"])
r = requests.get(job, headers=headers, params={"download": "true"}, timeout=120)
r.raise_for_status()
Path("output.mp4").write_bytes(r.content)
```

İsteğe bağlı alanlar: `seed` (0–2147483647) aynı sonucu tekrar üretir. `DELETE /v1/jobs/{id}` sıradaki veya çalışan işi iptal eder. Oturum sayaçları için kimlik doğrulamalı `GET /v1/stats` isteği gönderin.

## Sınırlar ve sorun giderme

- Fotoğraf: JPEG, PNG veya WEBP, en fazla 15 MB, kısa kenarı en az 256 piksel, en-boy oranı en fazla 2,5:1. Telefonun döndürme bilgisi (EXIF) uygulanır. Açıklama 1–800 karakter olabilir.
- Çıktı: 16 fps'te 3 saniye (49 kare), 5 saniye (81 kare) veya 8 saniye (129 kare), H.264 MP4. Wan 2.2 81 karelik kliplerle eğitildiği için 8 saniye deneyseldir: hareket tekrarlanabilir veya kalite düşebilir. `shape` değeri `16:9` (varsayılan), `9:16` veya `auto` olabilir. 16:9 ve 9:16 seçeneklerinde fotoğraf ortadan kırpılarak Wan 2.2'nin eğitildiği 832×480 veya 1280×720 boyutuna (dikeyde 480×832 veya 720×1280) getirilir. `auto` fotoğrafın oranını korur, piksel alanı yaklaşık aynı kalır ve 16'nın katlarına yuvarlanır. 40 adım, 3,5 rehberlik değeri ve resmi negatif açıklama kullanılır.
- RTX PRO 6000 Blackwell (96 GB) üzerinde 480p ve 40 adımla ölçülen süreler: 5 saniye 7 dk 43 sn (adım başına yaklaşık 11,5 sn), 8 saniye 15 dk 7 sn (adım başına yaklaşık 22,7 sn). 720p belirgin şekilde daha uzun sürer.
- Tek GPU çalışanı aynı anda bir video üretir. En fazla 4 iş çalışabilir veya sırada bekleyebilir. Her tarayıcı oturumu veya API anahtarı için bir iş kabul edilir. HTTP 429 alırsanız iş bittikten sonra tekrar deneyin.
- Biten videolar 30 dakika boyunca indirilebilir. Son 8 sonuç bellekte tutulur. Tarayıcı oturumu 6 saat sürer.
- Başlatma başarısız olursa `logs()` çıktısını okuyun. Boş GPU belleğini ve diski 2. adımda kontrol edin. Model ve kütüphane sürümleri sabittir: Diffusers 0.43.0, Transformers 5.27.1 ve CUDA 12.8 ile PyTorch 2.11.0.

Model, Wan-AI tarafından Apache 2.0 lisansıyla sunulmaktadır.
