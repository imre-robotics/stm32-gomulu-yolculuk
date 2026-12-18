# STM32 Gömülü Yazılım Öğrenme Günlüğü

*Learning embedded C on STM32 step by step: from blinking an LED to CAN bus.*

Bu repo, STM32 mikrodenetleyicilerle gömülü yazılım öğrenirken yaptığım projeleri içeriyor. Her proje tek bir konuya odaklanıyor ve kendi klasöründe duruyor. Hedefim otomotiv gömülü yazılımı; yol haritası CAN haberleşmesiyle çalışan çok kartlı bir mini araç sistemiyle bitiyor.

## Donanım

| Kart | Çip | Çekirdek | Hız | Flash / RAM |
| --- | --- | --- | --- | --- |
| NUCLEO-F446RE | STM32F446RE | Cortex-M4 + FPU | 180 MHz | 512 KB / 128 KB |

## Araçlar

- STM32CubeMX (pin ve saat ayarı, kod üretimi)
- STM32CubeIDE 2.2 (yazma, derleme, yükleme, debug)
- HAL kütüphanesi, C dili
- Ubuntu Linux

## Projeler

| # | Proje | Konu | Öğrendiklerim |
| --- | --- | --- | --- |
| 1 | [gorev1_for](gorev1_for/) | Değişken, `for` döngüsü | Global ve yerel değişken, `for` döngüsünün çalışma sırası, port ve pin mantığı, derleme hatası okuma |
| 2 | [gorev2_if](gorev2_if/) | Buton okuma, `if / else` | `HAL_GPIO_ReadPin`, enum (`GPIO_PinState`), `=` ve `==` farkı, aktif düşük buton, polling |

Çalışma notlarım: [NOTLAR.md](NOTLAR.md)

## Bir projeyi derlemek

1. STM32CubeIDE'de **File → Import → General → Existing Projects into Workspace** ile proje klasörünü aç.
2. Çekiç simgesiyle derle.
3. Kartı USB ile bağla ve yeşil **Run** ile yükle.

## Yol haritası

- [x] GPIO: LED
- [x] GPIO: buton
- [ ] Timer ve interrupt
- [ ] UART ile bilgisayara veri gönderme
- [ ] ADC ve PWM
- [ ] I2C sensör, SPI ekran
- [ ] CAN: iki kart arası haberleşme
- [ ] FreeRTOS
- [ ] Portföy projesi: CAN ile haberleşen mini araç sistemi
