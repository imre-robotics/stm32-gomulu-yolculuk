# gorev1_for: for döngüsüyle LED

NUCLEO-F446RE kartındaki yeşil LED'i (LD2) 3 kez hızlı yakıp söndürür, sonra 2 saniye dinlenir. Elle yazdığım ilk gömülü C kodu.

<!-- Buraya LED'in yanıp söndüğü kısa bir video ya da GIF ekle: ![demo](demo.gif) -->

## Kod

`Core/Src/main.c`:

```c
/* USER CODE BEGIN PV */
uint8_t yanma_sayisi = 3;   // LED kaç kez yanacak

/* USER CODE BEGIN 3 */
for (uint8_t i = 0; i < yanma_sayisi; i++)
{
  HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);    // yak
  HAL_Delay(200);
  HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);  // söndür
  HAL_Delay(200);
}
HAL_Delay(2000);   // 2 saniye dinlen
```

## Zamanlama

| Kısım | Süre |
| --- | --- |
| 1 tur (200 ms yanık + 200 ms sönük) | 400 ms |
| 3 tur | 1200 ms |
| Dinlenme | 2000 ms |
| **Bir tam döngü** | **3200 ms** |

## Ayarlar

| Ayar | Değer |
| --- | --- |
| Kart | NUCLEO-F446RE |
| LED | LD2 = PA5 (`GPIOA`, `GPIO_PIN_5`) |
| Debug | Serial Wire (SWD) |
| HSE | Bypass (ST-Link'ten 8 MHz) |
| Saat | 8 MHz /4 ×180 /2 → 180 MHz, APB1 45 MHz, APB2 90 MHz |

## Bellek kullanımı

| Bölge | Kullanılan | Toplam |
| --- | --- | --- |
| Flash | 6.9 KB (%1.35) | 512 KB |
| RAM | 1.55 KB (%1.21) | 128 KB |

## Öğrendiklerim

- **Global ve yerel değişken:** `yanma_sayisi` main'in dışında (global, başlangıç değeri Flash'ta saklanıp açılışta RAM'e kopyalanır); `i` sadece döngü içinde yaşar (stack).
- **for döngüsü:** başlangıç bir kez, koşul her turdan önce, artırma her turdan sonra çalışır. i = 0, 1, 2 → 3 tur.
- **Port ve pin:** Pin adı iki bilgi taşır. PB0 = port B (`GPIOB`) + pin 0 (`GPIO_PIN_0`). Apartman ve daire gibi: aynı daire numarası her apartmanda var.
- **HAL_GPIO_WritePin(port, pin, durum):** "A portundaki 5 numaralı pine 1 yaz." İçeride BSRR register'ına yazar.
- **HAL_Delay bloklayan beklemedir:** işlemci beklerken başka iş yapmaz.

## Karşılaştığım hatalar

| Hata | Sebep | Çözüm |
| --- | --- | --- |
| Çip 90 MHz'te çalışıyordu | CubeMX'te PLL /P = /4 seçiliydi; kırmızı uyarı çıkmadı çünkü 90 MHz de geçerli | /P = /2, kodda `RCC_PLLP_DIV2` kontrolü |
| `error: 'yanma_sayisi' undeclared` | Değişkeni `yanma_suresi` diye tanımlayıp `yanma_sayisi` diye kullandım | İsmi düzelttim; artık Ctrl + Boşluk ile otomatik tamamlıyorum |
