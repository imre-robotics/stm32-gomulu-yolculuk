# gorev2_if: if/else ile buton ve LED

NUCLEO-F446RE kartındaki mavi butona (B1) basılıyken yeşil LED (LD2) yanar, bırakınca söner. Pinden okuma ve `if / else` ile karar verme üzerine ilk projem.

<!-- Buraya butona basınca LED'in yandığı kısa bir video ya da GIF ekle: ![demo](demo.gif) -->

## Kod

`Core/Src/main.c`, `while (1)` döngüsü:

```c
GPIO_PinState buton = HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);   // butonu oku

if (buton == GPIO_PIN_RESET)      // 0 okunduysa → basılı
{
  HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);      // yak
}
else                              // 1 okunduysa → basılı değil
{
  HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);    // söndür
}
```

## Donanım

Harici bağlantı yok; kartın üstündeki parçalar kullanılıyor.

| Parça | Pin | Mod | Aktiflik |
| --- | --- | --- | --- |
| LD2 (yeşil LED) | PA5 | Output Push Pull | Aktif yüksek: 1 = yanar |
| B1 (mavi buton) | PC13 | Input, no pull | Aktif düşük: 0 = basılı |

Butonun pull-up direnci kartın üstünde olduğu için CubeMX'te iç direnç açılmadı:

```
   3.3 V
     │
    [R]  ← pull-up (kartta)
     │
     ├────────► PC13
     │
   [B1]
     │
    GND
```

| Buton | PC13 okur |
| --- | --- |
| Boşta | 1 |
| Basılı | 0 |

## Ayarlar

| Ayar | Değer |
| --- | --- |
| PC13 | GPIO_Input (CubeMX varsayılanı olan kesme modu kapatıldı) |
| Debug | Serial Wire (SWD) |
| HSE | Bypass (ST-Link'ten 8 MHz) |
| Saat | 8 MHz /4 ×180 /2 → 180 MHz, APB1 45 MHz, APB2 90 MHz |

## Öğrendiklerim

- **Okuma ve yazma:** `HAL_GPIO_WritePin(port, pin, durum)` pine yazar (BSRR register'ı), `HAL_GPIO_ReadPin(port, pin)` pinden okur ve değeri geri döndürür (IDR register'ı).
- **ReadPin'in içi:** `GPIOx->IDR & GPIO_Pin` ile tek biti kontrol ediyor; bit işlemlerindeki "biti oku" kalıbının aynısı.
- **enum:** `GPIO_PinState` sadece `GPIO_PIN_RESET` (0) ve `GPIO_PIN_SET` (1) değerlerini alabiliyor.
- **`=` ve `==`:** `=` atama, `==` karşılaştırma. `if (buton = GPIO_PIN_RESET)` derlenir ama hep yanlış çalışır.
- **Aktif düşük:** Butona basılınca 0 okunuyor; kod buton (aktif düşük) ile LED (aktif yüksek) arasında çevirmenlik yapıyor.
- **Polling:** Döngü butonu saniyede milyonlarca kez sorguluyor. Sonraki adım: interrupt ile "basılınca haber ver".

## Karşılaştığım hata

| Hata | Sebep | Çözüm |
| --- | --- | --- |
| Çip 90 MHz'te çalışıyordu (ikinci kez) | CubeMX'te PLL /P = /4 kaldı | /P = /2. Alışkanlık: clock ayarından sonra **HCLK = 180 mi?** diye bak |
