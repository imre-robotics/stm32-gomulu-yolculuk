# STM32 Gömülü Yazılım Çalışma Notları

Mustafa Ali İmre · son güncelleme: 18 Aralık 2026

Bölümler öğrendiğimiz sırayla dizildi: önce temel kavramlar (Ders 1-2), sonra CubeIDE ve CubeMX'te bir projenin adımları (Ders 3), Nucleo-F446RE ile ilk gerçek yükleme (Ders 4), elle kod yazılan ilk görevler (Görev 1: for, Görev 2: if/else ile buton), en sonda tekrar, yol haritası ve sektöre hazırlık.

## 1. Temel kavramlar (Ders 1 ve 2)

**Gömülü sistem:** Bir cihazın içine gömülü, tek iş yapan küçük bilgisayar. Kaynakları kısıtlıdır, gerçek dünyayla konuşur ve çoğu zaman zamana karşı çalışır. Temel döngüsü: **oku → karar ver → uygula**, sonra başa dön.

**Örnek: araba cam kaldırma motoru**

- **Oku:** Cam düğmesine basılıyor mu (yukarı/aşağı), cam en üst ya da en alt sınıra geldi mi (limit switch, enkoder), motor akımı kaç (akım sensörü).
- **Karar ver:** "Yukarıya basılıyor ama akım aniden yükseldi → araya el ya da cisim sıkışmış olabilir, motoru durdur ve geri indir" ya da "Cam üst sınıra ulaştı → motoru durdur." Buna sıkışma koruması denir.
- **Uygula:** Motor sürücüye (röle ya da H-köprü) dijital veya PWM sinyali gönder; motoru ilgili yönde döndür ya da enerjisini kes.

**MPU ve MCU**

|  | MPU (mikroişlemci) | MCU (mikrodenetleyici) |
| --- | --- | --- |
| Örnek | Bilgisayar işlemcisi, Raspberry Pi | STM32, ATmega |
| İçinde | Sadece işlemci | İşlemci + Flash + RAM + çevre birimleri, tek çipte |
| İşletim sistemi | Var (Linux, Windows) | Genelde yok |
| ABS gibi işlere | Uygun değil: gecikebilir, geç açılır | Uygun: zamanlama garantili, milisaniyede açılır |

Tek cümlelik fark: Mikroişlemci, yanında kocaman bir ekiple çalışan ve her işi yöneten bir genel müdürdür; mikrodenetleyici ise bütün alet çantası yanında olan, kendi uzmanlık işini hızlıca halleden pratik bir ustadır.

**ABS için neden MCU?** Gerçek zamanlılık: Linux gibi bir işletim sistemi arka planda başka işle uğraşırken gecikme (jitter) oluşturabilir, MCU kodu öngörülebilir sürede çalıştırır. Açılış süresi: MCU milisaniyede hazır, Linux saniyeler sürer. Güvenilirlik: daha az harici bileşen ve watchdog gibi donanımsal korumalar.

**MCU'nun içi:** CPU (beyin), Flash (program, elektrik kesilse de kalır), RAM (değişkenler, elektrik kesilince silinir), çevre birimleri (GPIO, Timer, ADC, UART...) ve Clock (kalp atışı, örneğin 72 MHz).

```
 ┌──────────── MİKRODENETLEYİCİ (MCU) ────────────┐
 │   CPU (beyin) ── FLASH (program)    RAM (geçici veri) │
 │   ═══════════ BUS (veri yolu) ════════════════════ │
 │     GPIO    TIMER    ADC    UART    CLOCK              │
 └──────┬────────────────┬───────┬─────────────────┘
      pinler          pinler  pinler  → dış dünya
```

**Program neden Flash'ta, değişkenler neden RAM'de?** Flash kalıcıdır ama yazması yavaştır ve sınırlı yazma ömrü vardır (örneğin 10.000–100.000 silme/yazma). RAM geçicidir ama çok hızlıdır ve sınırsız yazılabilir.

- Program RAM'de olsaydı: elektrik kesilince yazılım silinir, her açılışta yeniden yüklemek gerekirdi.
- Değişkenler Flash'ta olsaydı: sistem yavaşlar, sürekli yazma Flash'ın ömrünü kısa sürede bitirirdi.

**Reset ve güç kesintisi ayrı şeylerdir.** Reset, CPU'ya "en baştan başla" der; başlangıç kodu değişkenlerin ilk değerlerini yeniden yazar. Güç kesilince RAM kendiliğinden boşalır.

**Açılış sırası:** güç gelir → reset → startup kodu → `main()` → ayarlar → `while(1)`. `main()` biterse pinler son durumunda kalır; motor açıksa açık kalır.

**`main()` biterse ne olur?** Dönülecek bir işletim sistemi yoktur. İki durumdan biri olur: CPU, startup kodundaki boş bir sonsuz döngüye düşüp resetlenene kadar orada kalır; ya da böyle bir koruma yoksa bellekte rastgele adresleri çalıştırmaya devam eder ve donanımsal hata (HardFault) ya da sürekli reset oluşur.

**Bit numaraları sağdan ve 0'dan başlar:**

```
bit no:  7   6   5   4   3   2   1   0
değer: 128  64  32  16   8   4   2   1
```

**Hex:** Her 4 bit tek bir karakterdir. 9'dan sonra A=10, B=11, C=12, D=13, E=14, F=15. `0xC6` = `1100 0110` = 198. `F` = dört bitin hepsi 1, `0` = hepsi 0.

```
0000 0    0100 4    1000 8    1100 C
0001 1    0101 5    1001 9    1101 D
0010 2    0110 6    1010 A    1110 E
0011 3    0111 7    1011 B    1111 F
```

**Binary → hex:** 4'erli gruplara böl, her grubu tablodan çevir. `1010 0101` → `A 5` → `0xA5`.

**Hex → onluk:** Hex'te basamaklar 16'nın kuvvetleriyle ilerler. İki basamaklı sayı için: (soldaki basamak × 16) + sağdaki basamak.

- `0xA5` → A = 10 → 10 × 16 + 5 = **165**
- `0x3C` → 3 × 16 + C (12) = **60**
- `0xC6` → 12 × 16 + 6 = **198**

**Toplama yalnızca binary'yi sayıya çevirirken var.** Bit işlemlerinde sayılar alt alta yazılır ve sütun sütun bakılır; elde yoktur.

| İşlem | Kural | Benzetme |
| --- | --- | --- |
| `&` AND | İkisi de 1 ise 1 | Seri bağlı iki anahtar |
| `\|` OR | Biri 1 ise 1 | Paralel bağlı iki anahtar |
| `^` XOR | Farklıysa 1 | — |
| `~` NOT | Her biti ters çevirir | — |
| `1 << n` | n numaralı yere bir tane 1 koyar | Maske |

**Dört temel kalıp** — kendine sor: "Bu biti ne yapmak istiyorum?"

```c
x |=  (1 << n);    // 1 YAP   (OR, maske: n'de 1)
x &= ~(1 << n);    // 0 YAP   (AND, ters maske: n'de 0, gerisi 1)
x ^=  (1 << n);    // TERS ÇEVİR (XOR)
if (x & (1 << n))  // OKU     (AND süzgeç: sonuç 0 değilse bit 1)
```

| İşlem | 0 ile | 1 ile |
| --- | --- | --- |
| OR `\|` | değişmez | 1 yapar |
| AND `&` | 0 yapar | değişmez |
| XOR `^` | değişmez | ters çevirir |

Gömülünün sırrı bu tabloda: istediğin bite "etkili" değeri, diğerlerine "etkisiz" değeri veriyorsun.

- **AND + maske = süzgeç:** `1111 & 0010 = 0010`. Sadece maskede 1 olan bit kalır; buton okumak böyle yapılır.
- **OR + maske = ekle:** `1001 | 0100 = 1101`. Eski 1'ler korunur, yenisi eklenir.
- **Zararlı değil:** Zaten 0 olan biti silmek ya da zaten 1 olan biti 1 yapmak hiçbir şeyi bozmaz. Önce kontrol etmene gerek yok; kalıbı doğrudan uygula.
- **Read-modify-write:** `REG |= ...` aslında `REG = REG | ...` demektir. Register önce okunur, sonra değiştirilir, en son geri yazılır. `REG = (1 << 4);` ise diğer bütün bitleri sıfırlar.
- **C'de doğru/yanlış:** `if` içindeki değer 0 ise yanlış, 0 dışındaki her şey doğrudur. `if (giris & (1 << 5))` sonucu 32 ya da 0 çıkar.

**Veri tipleri:** `uint8_t` (0–255), `uint16_t` (0–65535), `uint32_t` (STM32 register'ları 32 bit), `int16_t` (işaretli).

## 2. Büyük resim: CubeMX ve CubeIDE

Bir STM32 projesi iki programla yapılır: **CubeMX ayarları**, **CubeIDE kodu** üstlenir. CubeIDE 2.x sürümünden beri (bizdeki 2.2.0) bu iki program ayrı pencerelerde çalışıyor.

| Program | Görevi | Ne yaparsın? |
| --- | --- | --- |
| STM32CubeMX | Ayar programı | Çipi seçersin, pinlere görev verirsin, saat hızını ayarlarsın; ayar kodunu program yazar |
| STM32CubeIDE | Kod programı | Kendi kodunu yazarsın, derlersin, karta yüklersin, hata ayıklarsın |

Bir projenin baştan sona akışı:

1. **CubeMX:** Çipi seç (STM32F103C8T6).
2. **CubeMX:** Pinleri ve saati ayarla.
3. **CubeMX:** Proje adını ve yerini ver, Toolchain = STM32CubeIDE seç, GENERATE CODE.
4. **CubeIDE:** Projeyi içe aktar (Import).
5. **CubeIDE:** `main.c` içinde USER CODE bölgelerine kodunu yaz.
6. **CubeIDE:** Derle (çekiç). Hata yoksa `.elf` dosyası oluşur.
7. **CubeIDE:** Karta yükle (yeşil oynat) ya da debug et (böcek). Bunun için kart gerekir.

Ayar değiştirmek istersen `.ioc` dosyasından CubeMX'i açar, değiştirir, kodu yeniden üretirsin. USER CODE bölgelerindeki kodun korunur.

**Temel terimler**

| Terim | Anlamı |
| --- | --- |
| STM32F103C8 | Bizim çipimiz. STM32 = ST'nin aile adı, F103C8 = model (Toyota ve Corolla gibi) |
| Geliştirme kartı | Çipi elektrik, kristal, pin başlıkları ve LED ile hazır hale getiren kart |
| Blue Pill | Üzerinde STM32F103C8 olan ucuz, Çin üretimi kart; PC13'te bir LED var. Adı resmi değil, lakap |
| Nucleo | ST'nin resmi kart serisi; programlayıcısı kartın üstünde |
| ST-Link | Bilgisayardaki kodu çipin Flash'ına yazan programlayıcı. Blue Pill için ayrı alınır |
| Pin / Port | Pin çipin bacağı; pinler 16'şarlı portlara ayrılır. PC13 = Port C, 13. pin |
| GPIO | Genel amaçlı giriş/çıkış: pini 1/0 okumak ya da 1/0 vermek |
| IDE | Kod yazıp derlediğin ve karta yüklediğin program (STM32CubeIDE) |
| Derleme (build) | C kodunu çipin anladığı makine koduna çevirmek |
| Yükleme (flash) | Derlenen kodu çipin Flash hafızasına yazmak |
| HAL | ST'nin hazır fonksiyon kütüphanesi; register'lardaki bit işlerini senin yerine yapar |
| Simülatör (Wokwi) | Kartın bilgisayarda taklidi; Wokwi tarayıcıda çalışır ve Blue Pill'i destekler |

## 3. CubeIDE ekranı

CubeIDE ekranı beş bölgeden oluşur; her gün en çok Project Explorer, editör ve Console kullanılır.

**İlk açılış**

1. CubeIDE açılırken **workspace** sorar: bütün projelerin duracağı ana klasör. `/home/KULLANICI_ADIN/STM32/workspace` yaz (kullanıcı adını terminalde `whoami` gösterir). Türkçe karakter ve boşluk olmasın; klasör yoksa CubeIDE oluşturur.
2. "Use this as the default and do not ask again" kutusunu işaretleme; ileride farklı workspace isteyebilirsin. **Launch**'a bas.
3. Karşılama sayfası **Information Center**'ı X ile kapat. Ekran boş görünürse **Window → Perspective → Reset Perspective**.

**Menü çubuğunda şimdilik üç menü önemli:** **File** (proje açma, kaydetme, Import), **Project** (derleme ayarları), **Window** (ekran dağılırsa düzeltmek).

| Bölge | Yeri | Ne işe yarar? |
| --- | --- | --- |
| Project Explorer | Sol | Projeler ve dosyalar, dosya gezgini gibi |
| Editör | Orta | Kod yazılan yer; dosyaya çift tıklayınca açılır |
| Outline | Sağ | Açık dosyadaki fonksiyonların listesi; tıklayınca oraya atlar |
| Problems / Console | Alt sol | Problems: hatalar ve uyarılar. Console: derleyicinin çıktısı |
| Build Analyzer | Alt sağ | Programın Flash ve RAM kullanımı |

**Ezberlenecek üç simge**

| Simge | Adı | Ne yapar? |
| --- | --- | --- |
| Çekiç | Build | Kodu makine diline çevirir (derler) |
| Böcek | Debug | Karta yükler ve adım adım çalıştırır |
| Yeşil oynat | Run | Karta yükler ve çalıştırır |

**Kurtarıcı komut:** Paneller dağılırsa ya da yanlışlıkla kapanırsa **Window → Perspective → Reset Perspective** ekranı fabrika düzenine getirir.

**Kısayollar**

| Kısayol | İşi |
| --- | --- |
| Ctrl + S | Dosyayı kaydet (sekmedeki `*` kaydedilmemiş demek) |
| Ctrl + Boşluk | Otomatik tamamlama: `HAL_GPIO_T` yaz, bas, listeden seç |

**Build Analyzer boş kalırsa:** sağ üstteki iki sarı oka (Refresh) bas ya da **Binaries → .elf** dosyasına tıkla.

## 4. CubeMX ekranı ve temel ayarlar

CubeMX'in dört üst sekmesi var; günlük işin büyük kısmı ilk üçünde geçer.

| Sekme | Ne yapılır? |
| --- | --- |
| Pinout & Configuration | Pinlere ve çevre birimlerine görev verilir |
| Clock Configuration | Çipin saat hızı ayarlanır |
| Project Manager | Proje adı, yeri ve hangi IDE için kod üretileceği seçilir |
| Tools | Güç tüketimi hesabı gibi ek araçlar |

Soldaki **Categories** listesi çipin içindeki birimleri gösterir: **System Core** (SYS, RCC, GPIO), **Analog** (ADC), **Timers**, **Connectivity** (UART, I2C, SPI, CAN). Ayar yapılan birimin yanında yeşil tik çıkar.

**Üç temel ayar ve nedenleri**

| Ayar | Nerede? | Neden? |
| --- | --- | --- |
| Debug: Serial Wire | System Core → SYS | Programlayıcı (ST-Link) çiple PA13 ve PA14 üzerinden konuşur. Açılmazsa kart bir daha zor programlanır. |
| HSE: Crystal/Ceramic Resonator | System Core → RCC | Karttaki 8 MHz kristal, çipin iç saatinden (HSI) çok daha hassas. PD0 ve PD1 bu iş için ayrılır. |
| PC13: GPIO\_Output + etiket `LED` | Çip resminde pine tıkla | Pin dışarıya voltaj verir (1 = 3.3 V, 0 = 0 V). Etiket, kodda `LED_Pin` ve `LED_GPIO_Port` olarak çıkar. |

**Pin isimleri:** PC13 = Port C'nin 13 numaralı pini. Pinler 16'şarlı gruplara (port) ayrılır: A, B, C... Kodda `GPIOC` portu, `GPIO_PIN_13` pini gösterir.

**GPIO\_Input ve GPIO\_Output farkı:** Input pini dışarıyı dinler (buton). Output pini dışarıya voltaj verir (LED).

**Pin renkleri**

| Renk | Anlamı |
| --- | --- |
| Yeşil | Görevi atanmış pin |
| Bej (VDD, VSS, VBAT) | Güç pinleri, değiştirilemez |
| Koyu sarı (BOOT0, NRST) | Özel pinler: NRST reset, BOOT0 açılış modu |
| Gri | Boş pin |

**Çip ismi:** STM32F103C8**T6** → T = kılıf tipi (LQFP), 6 = -40/+85 °C, 7 = -40/+105 °C, TR = makara ambalajı. Kod hepsinde aynı.

**CubeMX'te dikkat edilecekler**

- İlk açılışta güncelleme ya da veri indirme isteyebilir: kabul et, internet gerekir. ST hesabı isterse sonraya bırakabilirsin.
- Çip ekranında pin isimleri dar yerde kısaltılır (`PC1..`). Fareyi üzerine getirince tam adı görünür; sağ alttaki büyüteçle pin aranabilir.
- PC13 sol kenarda, VBAT'ın hemen altında.
- Pine **sol tık** = görev seç (GPIO\_Output), **sağ tık** = Enter User Label.
- Ayar yapılan birimin yanında yeşil tik çıkar; GPIO ve NVIC'i CubeMX kendisi açar.
- Pencere küçük açılırsa büyüt (□); çip resmi okunaklı olur.
- İlk GENERATE CODE'da "STM32CubeF1 firmware package is not installed" sorusu gelir: **Yes**. Bu paket HAL kütüphanesinin kendisi.
- Project Manager'da "Generate Under Root" işaretliyse öyle bırak.

## 5. Saat ağacı (Clock Configuration)

Çip karttaki 8 MHz kristalle çalışıp PLL ile 72 MHz'e çıkar; APB1 yolu 36 MHz sınırı yüzünden yarıya bölünür.

*Diagram: 8 MHz kristal, PLL ile 9 katına çıkıp 72 MHz olur (STM32F103 saat ağacı · 8 MHz'ten 72 MHz'e)*

APB1 Timer clocks kutusu 72 gösterir: çip yavaş yoldaki timer'ların saatini otomatik ×2 yapar. Timer dersinde kullanılacak.

| Kelime | Anlamı |
| --- | --- |
| Mux (seçici) | Birden fazla giriş arasından birini seçen anahtar |
| PLL | Frekans çarpıcı: 8 MHz girer, ×9 ile 72 MHz çıkar |
| Prescaler | Frekans bölücü: 72 MHz /2 = 36 MHz |
| HCLK | İşlemcinin ve ana veri yolunun hızı |
| APB1 / APB2 | Çevre birimlerine giden yavaş (en çok 36 MHz) ve hızlı (en çok 72 MHz) yollar |
| Kırmızı kutu | Bir sınır aşıldı demek; çip o hızı kaldıramaz |

Kısa yol: HCLK kutusuna `72` yazıp Enter'a basınca CubeMX ayarları kendisi bulmaya çalışır.

## 6. Proje klasörleri ve dosyalar

Senin alanın `Core` klasörü, en çok da `Core/Src/main.c`. `Drivers` klasöründeki dosyalar okunur ama değiştirilmez.

```
led_blink
 ├─ Binaries         → derleme sonrası çıkar; içinde led_blink.elf (karta yüklenecek dosya)
 ├─ Includes         → derleyicinin baktığı klasörler (otomatik)
 ├─ Core             → SENİN ALANIN
 │   ├─ Inc          → başlık dosyaları (.h): main.h
 │   ├─ Src          → kaynak dosyalar (.c): main.c
 │   └─ Startup      → çip açılınca ilk çalışan kod
 ├─ Drivers          → CMSIS (ARM) + HAL (ST) kütüphaneleri
 ├─ Debug            → derleme ara dosyaları (silinse de yeniden oluşur)
 ├─ led_blink.ioc    → CubeMX ayar dosyası
 └─ STM32F103C8TX_FLASH.ld → hafıza haritası (linker script)
```

**.c ve .h farkı:** `.c` dosyası fonksiyonların içini, yani işin nasıl yapıldığını tutar. `.h` dosyası fonksiyon listesini ve `#define` tanımlarını tutar; içindekiler sayfası gibidir.

| Dosya | Ne işe yarar? | Dokunur musun? |
| --- | --- | --- |
| `Core/Src/main.c` | `main()` ve `while(1)`; senin kodun burada | Evet, USER CODE bölgelerinde |
| `Core/Inc/main.h` | Pin etiketleri: `#define LED_Pin GPIO_PIN_13`, `#define LED_GPIO_Port GPIOC` | Okursun |
| `Core/Src/stm32f1xx_it.c` | Interrupt (kesme) fonksiyonları | İleride |
| `Core/Src/stm32f1xx_hal_msp.c` | Çevre birimlerinin donanım ayarları (CubeMX yazar) | Hayır |
| `system_stm32f1xx.c`, `syscalls.c`, `sysmem.c` | Sistem arka plan dosyaları | Hayır |
| `Core/Startup/startup_stm32f103c8tx.s` | Reset sonrası ilk çalışan assembly kodu; `main()`'i çağırır | Hayır |
| `Drivers/CMSIS` | Register isimleri ve adresleri (`GPIOC->ODR` gibi) | Okursun |
| `Drivers/STM32F1xx_HAL_Driver` | HAL fonksiyonlarının kodu (`HAL_GPIO_TogglePin`) | Okursun |
| `led_blink.ioc` | CubeMX ayarları; çift tıklayınca CubeMX açılır | CubeMX'ten |
| `STM32F103C8TX_FLASH.ld` | Flash 64 KB, RAM 20 KB; neyin nereye konacağı | Hayır |
| `Binaries/led_blink.elf` | Derlenmiş program, karta yüklenen dosya | Hayır |

## 7. main.c'nin yapısı ve USER CODE kuralı

`main()` iki parçadan oluşur: ayarlar bir kere yapılır, sonra `while (1)` cihaz kapanana kadar döner.

```c
int main(void)
{
  HAL_Init();              // HAL'ı başlat, 1 ms'lik zamanlayıcıyı kur
  SystemClock_Config();    // Clock Configuration'daki 72 MHz ayarı
  MX_GPIO_Init();          // PC13'ü çıkış yapan ayar

  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
    HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);  // LED'in durumunu ters çevir
    HAL_Delay(500);                              // 500 ms bekle
  }
  /* USER CODE END 3 */
}
```

**USER CODE kuralı:** CubeMX kodu yeniden ürettiğinde dosyayı baştan yazar. Yalnızca `USER CODE BEGIN` ile `USER CODE END` arasındaki satırlara dokunmaz. Kod her zaman bu iki satırın arasına yazılır; dışına yazılan silinir.

**Döngünün içindeki yer:** `/* USER CODE BEGIN 3 */` satırı ile kapanan `}` arası.

**İlk koddaki iki fonksiyon**

| Fonksiyon | Ne yapar? | Arka planda |
| --- | --- | --- |
| `HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin)` | Pinin durumunu ters çevirir | `GPIOC->ODR ^= (1 << 13);` |
| `HAL_GPIO_WritePin(port, pin, GPIO_PIN_SET)` | Pini 1 yapar | Bit SET |
| `HAL_GPIO_WritePin(port, pin, GPIO_PIN_RESET)` | Pini 0 yapar | Bit CLEAR |
| `HAL_Delay(500)` | 500 milisaniye bekler | `HAL_Init()`'in kurduğu 1 ms'lik sayacı sayar |

**HAL neden var?** Register'lardaki bit işlemlerini okunaklı fonksiyonlarla senin yerine yapar. Sektörde günlük işte HAL kullanılır; bir şey çalışmayınca debugger'da register'a bakılır.

**Blue Pill notu:** PC13'teki LED ters bağlıdır; pin **0 olunca yanar**, 1 olunca söner.

## 8. Derleme çıktısı ve hafıza

LED projesi Flash'ın yaklaşık %7'sini, RAM'in yaklaşık %8'ini kullanıyor. Derleme başarılıysa Console'un sonunda `Build Finished. 0 errors, 0 warnings.` yazar.

```
   text    data     bss     dec     hex  filename
   4692      12    1572    6276    1884  led_blink.elf
```

| Sütun | Ne? | Nerede durur? |
| --- | --- | --- |
| text | Kodun kendisi ve sabitler | Flash |
| data | Başlangıç değeri olan global değişkenler (`int x = 5;`) | Flash'ta saklanır, açılışta RAM'e kopyalanır |
| bss | Değeri sıfır olan değişkenler + stack/heap için ayrılan yer | RAM |
| dec / hex | Toplam, onluk ve hex (0x1884 = 6276) | — |

**Hesap:**

- Flash = text + data = 4692 + 12 = 4704 bayt, 64 KB'ın yaklaşık %7'si.
- RAM = data + bss = 12 + 1572 = 1584 bayt, 20 KB'ın yaklaşık %8'i.

**data neden iki yerde?** "5" değeri elektrik kesilince kaybolmamalı, o yüzden Flash'ta durur. Ama çalışırken değişecek, Flash'a ise sürekli yazılamaz. Startup kodu açılışta bu değerleri RAM'e kopyalar.

**Build Analyzer'daki adresler**

| Bölge | Başlangıç | Bitiş | Boyut |
| --- | --- | --- | --- |
| FLASH | 0x08000000 | 0x0800FFFF | 64 KB |
| RAM | 0x20000000 | 0x20004FFF | 20 KB |

Çip her şeye bir adresle ulaşır: Flash 0x0800… ile, RAM 0x2000… ile başlar. Linker script (`.ld`) bu haritayı tutar.

## 9. Özet: yeni proje oluşturma kontrol listesi

Her yeni projede bu sırayı izle. Kutuları işaretleyerek ezberleyebilirsin.

**Hazırlık (bir kere yapılır)**

- [ ] CubeIDE'yi aç, workspace olarak `/home/KULLANICI_ADIN/STM32/workspace` seç (Türkçe karakter ve boşluk yok).

**CubeMX'te**

- [ ] CubeMX'i aç → **ACCESS TO MCU SELECTOR**.
- [ ] Commercial Part Number kutusuna `STM32F103C8` yaz → **STM32F103C8T6** seç → **Start Project**.
- [ ] **System Core → SYS → Debug: Serial Wire** (her projede ilk iş).
- [ ] **System Core → RCC → HSE: Crystal/Ceramic Resonator**.
- [ ] Kullanacağın pinlere görev ver (örnek: PC13 → GPIO\_Output), sağ tık → **Enter User Label** ile isim ver (örnek: `LED`).
- [ ] **Clock Configuration:** PLL Source = HSE, PLLMul = X9, System Clock = PLLCLK, APB1 = /2 → HCLK 72 MHz, kırmızı kutu yok.
- [ ] **Project Manager:** Project Name, Project Location (workspace), **Toolchain/IDE = STM32CubeIDE**.
- [ ] **GENERATE CODE** → "successfully generated" → Close.

**CubeIDE'de**

- [ ] **File → Import → General → Existing Projects into Workspace** → Browse ile proje klasörünü seç → **Copy projects into workspace işaretsiz** → Finish.
- [ ] `Core/Src/main.c` dosyasını aç, kodu **USER CODE BEGIN ile END arasına** yaz.
- [ ] **Ctrl + S** ile kaydet (sekmedeki `*` kaybolmalı).
- [ ] Projeyi seç → **çekiç** ile derle → Console'da `0 errors`.
- [ ] Build Analyzer'da RAM ve FLASH kullanımına bak.

## 10. Sık yapılan hatalar

| Hata | Sonuç | Doğrusu |
| --- | --- | --- |
| SYS → Debug ayarını Serial Wire yapmamak | Kart bir kez yüklendikten sonra zor programlanır | Her projede ilk iş: Serial Wire |
| Toolchain/IDE'yi STM32CubeIDE dışında seçmek | CubeIDE projeyi tanımaz | Project Manager → STM32CubeIDE |
| Kodu USER CODE bölgesinin dışına yazmak | Kod yeniden üretilince silinir | BEGIN ile END arasına yaz |
| Import'ta "Copy projects into workspace" işaretlemek | Proje kendi üstüne kopyalanmaya çalışır, hata verir | Kutu işaretsiz |
| Workspace yolunda Türkçe karakter ya da boşluk | Derleyici garip hatalar verir | `/home/KULLANICI/STM32/workspace` |
| APB1'i 72 MHz bırakmak | Clock ekranında kırmızı kutular (APB1 sınırı 36 MHz) | APB1 Prescaler = /2 |
| Dosyayı kaydetmeden derlemek | Eski kod derlenir | Ctrl + S, sekmede `*` kalmasın |
| `REG = (1 << 4);` | Diğer bütün bitler sıfırlanır | `REG \|= (1 << 4);` (oku-değiştir-yaz) |
| `if (x & (1 << 5) == 1)` | Sonuç 32 çıkar, 1'e eşit olmaz; ayrıca `==` önce işlenir | `if (x & (1 << 5))` |
| Biti silerken `~` işaretini unutmak | Bit silinmez, yanlış sonuç | `x &= ~(1 << n);` |
| Hex'i rakam rakam yazmak (`0xC6` yerine "126") | Yanlış sayı | 9'dan sonra harf: C = 12 |

## 11. Kendini test et

Soruyu oku, cevabı kafanda ya da kağıtta ver, sonra açıp kontrol et.

- 1\. CubeMX ile CubeIDE'nin farkı ne?

  CubeMX ayar programıdır (pinler, saat, kod üretimi). CubeIDE kod programıdır (yazma, derleme, yükleme, debug).
- 2\. Yeni projede CubeMX'te yapılan ilk ayar nedir ve neden?

  SYS → Debug: Serial Wire. ST-Link çiple PA13/PA14 üzerinden konuşur; açılmazsa kart sonradan zor programlanır.
- 3\. HSE ve HSI nedir, neden HSE seçtik?

  HSI çipin iç saati, HSE karttaki 8 MHz dış kristal. HSE daha hassas; UART ve CAN haberleşmesi için önemli.
- 4\. 72 MHz'e nasıl çıktık?

  HSE 8 MHz → PLL Source = HSE → PLLMul ×9 = 72 MHz → System Clock Mux = PLLCLK → HCLK 72 MHz. APB1 = /2 → 36 MHz.
- 5\. APB1 neden /2 yapıldı?

  APB1 en fazla 36 MHz kaldırır. 72 MHz verilirse kutular kırmızı olur.
- 6\. PC13'e verdiğimiz LED etiketi kodda nasıl görünür, hangi dosyada?

  `main.h` içinde: `#define LED_Pin GPIO_PIN_13` ve `#define LED_GPIO_Port GPIOC`.
- 7\. Kodu main.c'de nereye yazarsın, neden?

  USER CODE BEGIN ile END arasına. CubeMX kodu yeniden üretirken yalnızca bu bölgeleri korur.
- 8\. main() içindeki üç ayar fonksiyonu sırasıyla ne yapar?

  `HAL_Init()` HAL'ı ve 1 ms sayacını başlatır. `SystemClock_Config()` 72 MHz ayarını yapar. `MX_GPIO_Init()` pinleri ayarlar.
- 9\. text, data, bss nerede durur?

  text → Flash. data → Flash'ta saklanır, açılışta RAM'e kopyalanır. bss → RAM.
- 10\. Flash ve RAM hangi adreslerde başlar, ne kadar büyük?

  Flash 0x08000000, 64 KB. RAM 0x20000000, 20 KB.
- 11\. .elf ve .ioc dosyaları nedir?

  `.elf` derlenmiş program, karta yüklenen dosya. `.ioc` CubeMX ayar dosyası.
- 12\. x = 0101. 1 numaralı biti 1 yap. Kalıp ve sonuç?

  OR: `x | (1 << 1)` → 0101 | 0010 = **0111**.
- 13\. x = 0101. 2 numaralı biti 0 yap. Kalıp ve sonuç?

  AND + ters maske: `x & ~(1 << 2)` → 0101 & 1011 = **0001**.
- 14\. x = 0xFF. x &= \~(1 << 7) sonrası x kaç?

  \~1000 0000 = 0111 1111 → 1111 1111 & 0111 1111 = 0111 1111 = **0x7F**.
- 15\. x = 0x00. Önce x |= (1 << 1), sonra x |= (1 << 3). Sonuç?

  0000 0010 → 0000 1010 = **0x0A**.
- 16\. 0xB4 binary olarak nedir, hangi bitler 1?

  1011 0100 → bit 2, 4, 5, 7.
- 17\. Blue Pill'de LED neden ters davranır?

  LED ters bağlı: pin 0 olunca yanar, 1 olunca söner. Kod hatası değil, devre böyle.

* 18\. 0b11000110 sayısını onluk ve hex olarak yaz.

  Onluk: 128 + 64 + 4 + 2 = **198**. Hex: `1100` = C, `0110` = 6 → **0xC6**.
* 19\. 0x7F binary olarak nedir, hangi bitler 1?

  7 = `0111`, F = `1111` → `0111 1111`. Bit 0'dan 6'ya kadar hepsi 1, bit 7 sıfır.
* 20\. x = 0x0F. Her biri ayrı ayrı: x |= (1 << 7), x &= \~(1 << 0), x ^= (1 << 2). Sonuçlar?

  x = `0000 1111`. OR ile bit 7 → `1000 1111` = **0x8F**. Ters maske `1111 1110` ile AND → `0000 1110` = **0x0E**. XOR ile bit 2 → `0000 1011` = **0x0B**.
* 21\. Buton, uint32\_t giris değişkeninin 5. bitine bağlı. "Basılıysa LED'i yak" if satırı?

  `if (giris & (1 << 5))`. Yanlışı: `if (giris & (1 << 5) == 1)`; sonuç 32 çıkar ve `==` önce işlenir.
* 22\. REG = (1 << 4); yazmak neden yanlış, doğrusu ne?

  `=` register'ın tamamını değiştirir; diğer bitler sıfırlanır. Doğrusu `REG |= (1 << 4);` (read-modify-write).
* 23\. Program neden Flash'ta, değişkenler neden RAM'de?

  Flash kalıcı ama yavaş yazılır ve yazma ömrü sınırlı. RAM hızlı ve sınırsız yazılır ama elektrik kesilince silinir.
* 24\. Cam kaldırma sisteminde oku, karar ver, uygula adımları neler?

  Oku: düğme, sınır anahtarı, motor akımı. Karar: akım aniden arttıysa sıkışma var, dur ve geri indir; sınıra geldiyse dur. Uygula: motor sürücüye sinyal.

## 12. Kart gelince yapılacaklar

Kart geldiğinde `led_blink` projesi hazır; tek eksik karta yüklemek.

- [ ] Kartın hangisi olduğuna bak: Blue Pill mi, Nucleo mu? Nucleo ise LED pini farklı (örneğin Nucleo-F401RE'de PA5) ve proje o kart için yeniden oluşturulur.
- [ ] Blue Pill ise ST-Link'i 4 kabloyla bağla: SWDIO, SWCLK, GND, 3.3V. Nucleo'da programlayıcı kartın üstünde, USB yeterli.
- [ ] CubeIDE'de projeyi seç → **yeşil oynat (Run)**. İlk seferde açılan ayar penceresinde varsayılanlarla devam et.
- [ ] LED'in saniyede bir yanıp söndüğünü gör.
- [ ] `500`'ü `100` yap, kaydet, yeniden yükle; farkı gör.
- [ ] `HAL_GPIO_WritePin` ile LED 1 saniye yansın, 0.2 saniye sönsün (Blue Pill'de LED'in ters bağlı olduğunu unutma).
- [ ] **Böcek (Debug)** ile kodu adım adım çalıştır; debug ekranını birlikte tanıyacağız.

**Sıradaki dersler:** buton ile LED (GPIO giriş), timer, interrupt, ADC, PWM, UART/I2C/SPI, CAN.

## 13. Ders 4: Nucleo-F446RE ile ilk gerçek proje

Kendi kodumuzla karttaki LED'i yakıp söndürdük: proje CubeMX'te kart seçilerek açıldı, çip 180 MHz'e ayarlandı, kod 0.35 saniyede Flash'a yüklendi.

### Kartı tanımak

| Parça | Ne? |
| --- | --- |
| Üst kısım | Kartın üstüne gömülü ST-Link programlayıcı; mini-USB girişi burada (veri kablosu gerekir) |
| Alt kısım | Asıl çip: STM32F446RE |
| LD1 (COM) | ST-Link'in bilgisayarla konuştuğunu gösterir; yüklemede kırmızı-yeşil yanıp söner |
| LD3 (PWR) | Kırmızı; kart elektrik alıyor |
| LD2 (yeşil) | Kodla kontrol edilen LED, **PA5**. Normal bağlı: 1 = yanar |
| B1 (mavi) | Kullanıcı butonu, **PC13** |
| B2 (siyah) | Reset butonu; program baştan başlar |

**Bağlantı kontrolü:** Terminalde `lsusb` → `0483:374b STMicroelectronics ST-LINK/V2.1`. 0483 ST'nin, 374b ST-LINK/V2.1'in USB numarası (ikisi de hex).

|  | Blue Pill | Nucleo-F446RE |
| --- | --- | --- |
| Çip | STM32F103C8, Cortex-M3 | STM32F446RE, Cortex-M4 + FPU |
| En yüksek hız | 72 MHz | 180 MHz |
| Flash / RAM | 64 KB / 20 KB | 512 KB / 128 KB |
| LED | PC13, ters bağlı | PA5, normal bağlı |
| Programlayıcı | Ayrı ST-Link | Kartın üstünde |
| HSE ayarı | Crystal/Ceramic Resonator | BYPASS Clock Source |

### CubeMX: kart seçerek proje açmak

1. **ACCESS TO BOARD SELECTOR** → **Board Selector** sekmesi → `NUCLEO-F446RE` → Start Project. (MCU/MPU Selector sekmesi kart adını bulamaz; sadece çip adı arar.)
2. **Board Project Options** penceresi: **Unselect All** (BSP kullanmıyoruz), Generate demonstration code işaretsiz → OK.
3. "Initialize all peripherals with their default Mode?" → Yes.
4. **SYS → Debug: Serial Wire** (PA13, PA14 yeşil).
5. **RCC → HSE: BYPASS Clock Source**.
6. **GPIO** tablosunda kontrol: PA5 = Output Push Pull, etiket LD2; PC13 = External Interrupt, etiket B1.

**BSP (Board Support Package):** HAL'ın üstünde, karta özel hazır fonksiyonlar (`BSP_LED_Toggle(LED_GREEN)`). Pin bilgisini gizlediği için öğrenirken HAL kullanıyoruz.

**Neden BYPASS?** Nucleo'da çipin yanında kristal yok; ST-Link hazır 8 MHz saat sinyalini PH0'a veriyor. Crystal seçilirse çip açılışta kristali bekler ve `Error_Handler()`'da takılır kalır.

**Pin işaretleri:** Yeşil = görevi atanmış ve açık. Sarı = göreve ayrılmış ama birimi açılmamış (PA2/PA3 USART, PC14/PC15 LSE). Raptiye = pin kilitli, CubeMX yerini değiştirmez.

**SYS uyarısı (sarı üçgen):** "Partly disabled conflict with: PC13 mapped with GPIO\_EXTI13". SYS'in PC13'ü kullanan bir özelliği, pin butona ayrıldığı için kapatıldı. Hata değil; bir pin aynı anda tek görev alabilir.

### Saat ağacı: 180 MHz

| Kutu | Değer | Sonuç |
| --- | --- | --- |
| HSE giriş | 8 MHz | ST-Link'ten gelen saat |
| PLL Source Mux | HSE |  |
| PLLM (/M) | /4 | 2 MHz (PLL girişi en az 1 MHz olmalı; /16 pembe hata verdi) |
| \*N | ×180 | 360 MHz |
| /P | /2 | **180 MHz** |
| System Clock Mux | PLLCLK | HCLK = 180 MHz |
| APB1 Prescaler | /4 | 45 MHz (sınır 45), timer'lar ×2 = 90 |
| APB2 Prescaler | /2 | 90 MHz (sınır 90), timer'lar ×2 = 180 |

F4'te PLL üç adımlı: önce böl (/M), sonra çarp (×N), sonra böl (/P). /Q ve /R USB ve ses birimleri için.

**Kodda karşılığı (`SystemClock_Config`):** `PLLM = 4`, `PLLN = 180`, `PLLP = RCC_PLLP_DIV2`, `HSEState = RCC_HSE_BYPASS`, `APB1CLKDivider = RCC_HCLK_DIV4`, `APB2CLKDivider = RCC_HCLK_DIV2`. 180 MHz için CubeMX ayrıca voltajı en yüksek seviyeye (`VOLTAGE_SCALE1`) aldı ve **Over-Drive** modunu açtı.

**Wait state (bekleme durumu):** Flash 180 MHz'e yetişemez; işlemci Flash'tan okurken birkaç saat darbesi bekler. Kodda `FLASH_LATENCY_5` = 5 bekleme.

### Project Manager ve içe aktarma

- Project Name `nucleo_led`, Location `/home/main/STM32/workspace`, Toolchain STM32CubeIDE.
- "Generating under root may corrupt your previous generated project" uyarısı çıkarsa önce **Toolchain Folder Location** satırını kontrol et: yeni klasörü (`.../nucleo_led/`) gösteriyorsa Yes güvenli.
- CubeIDE: File → Import → Existing Projects into Workspace.

**main.h etiketleri:** `LD2_Pin` (GPIO\_PIN\_5), `LD2_GPIO_Port` (GPIOA), `B1_Pin` (GPIO\_PIN\_13), `B1_GPIO_Port` (GPIOC). Etiketteki köşeli parantez kısmı koda girmez.

**MX\_GPIO\_Init'te görülenler:** Kullanılan her portun saati açılır (`__HAL_RCC_GPIOA_CLK_ENABLE()` gibi). B1 `GPIO_MODE_IT_FALLING` modunda: butona basılınca pin 1'den 0'a düşer ve kesme oluşur. LD2 `GPIO_MODE_OUTPUT_PP`.

### Derleme sonucu

|  | Blue Pill | Nucleo |
| --- | --- | --- |
| text / data / bss | 4692 / 12 / 1572 | 7052 / 12 / 1572 |
| Flash kullanımı | 4.6 KB / 64 KB (\~%7) | 6.9 KB / 512 KB (\~%1.3) |
| RAM kullanımı | 1.5 KB / 20 KB (\~%8) | 1.55 KB / 128 KB (\~%1.2) |

F4'ün HAL'ı ve saat ayarı daha kapsamlı, kesme tablosu daha uzun; bu yüzden text büyüdü.

**Derleyici ayarları (Console):** `-mcpu=cortex-m4` hedef çekirdek, `-mfpu=fpv4-sp-d16 -mfloat-abi=hard` kayan nokta birimi, `-DSTM32F446xx` hangi çip, `-O0` optimizasyon kapalı (debug için).

### Karta ilk yükleme

1. Projeyi seç → **yeşil oynat (Run)**.
2. İlk seferde Edit Configuration: Debugger = ST-LINK (ST-LINK GDB server), Interface = SWD → OK.
3. ST-Link firmware güncellemesi sorarsa şimdilik No.

| Console satırı | Anlamı |
| --- | --- |
| `Voltage: 3.25V` | Çipin besleme voltajı |
| `SWD freq: 4000 KHz` | ST-Link çiple SWD üzerinden konuşuyor |
| `Device ID: 0x421` | Çipin kimlik numarası |
| `NVM size: 512 KBytes` | Kalıcı hafıza (Flash) boyutu |
| `Address: 0x08000000` | Program Flash'ın başına yazıldı |
| `Erasing internal memory sector 0` | Flash'a yazmadan önce silmek gerekir |
| `Download verified successfully` | Yazılan veri geri okunup karşılaştırıldı |

### Deneyler

| Deney | Sonuç | Neden? |
| --- | --- | --- |
| USB'yi çıkarıp takmak | LED yine yanıp sönüyor | Program Flash'ta; Flash kalıcı |
| B2 reset butonu | Program baştan başlıyor | Reset → startup → `main()` → ayarlar → `while(1)` |
| SET'ten hemen sonra RESET | LED hiç yanmıyor gibi | Yanık kalma süresi nanosaniyeler; göz göremez |

**Kural: her durumdan sonra bekleme gelir.** 1 s yanık, 0.2 s sönük:

```c
/* USER CODE BEGIN 3 */
HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);    // yak
HAL_Delay(1000);                                             // 1 s bekle
HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);  // söndür
HAL_Delay(200);                                              // 0.2 s bekle
```

### Nucleo için proje kontrol listesi

- [ ] CubeMX → Board Selector → NUCLEO-F446RE → Start Project
- [ ] Board Project Options → Unselect All → OK → default peripherals: Yes
- [ ] SYS → Serial Wire
- [ ] RCC → HSE: BYPASS Clock Source
- [ ] Clock: HSE → /4 → ×180 → /2 → PLLCLK, APB1 /4, APB2 /2 → HCLK 180
- [ ] Project Manager: ad, `/home/main/STM32/workspace`, STM32CubeIDE → Toolchain Folder Location'ı kontrol et → GENERATE CODE
- [ ] CubeIDE: Import → `main.c` USER CODE BEGIN 3 → Ctrl+S → çekiç
- [ ] Yeşil oynat → "Download verified successfully" → LED'e bak

### Ders 4 soruları

- 1\. Nucleo'da LED ve buton hangi pinlerde?

  LD2 = PA5, B1 = PC13.
- 2\. Nucleo'da HSE neden BYPASS seçilir?

  Çipin yanında kristal yok; ST-Link hazır 8 MHz sinyali veriyor. Crystal seçilirse çip Error\_Handler'da takılır.
- 3\. 8 MHz'ten 180 MHz'e PLL adımları?

  /4 → 2 MHz, ×180 → 360 MHz, /2 → 180 MHz.
- 4\. APB1 ve APB2 sınırları ve seçtiğimiz bölücüler?

  APB1 en çok 45 MHz → /4. APB2 en çok 90 MHz → /2.
- 5\. BSP nedir, neden kullanmadık?

  HAL'ın üstünde karta özel hazır fonksiyonlar. Pin bilgisini gizlediği için öğrenirken HAL kullanıyoruz.
- 6\. CubeMX'te sarı pin ve raptiye ne demek?

  Sarı: göreve ayrılmış ama birimi açılmamış. Raptiye: pin kilitli.
- 7\. Wait state nedir? Kodda nerede görülür?

  Flash yüksek hıza yetişemediği için işlemcinin beklediği saat darbeleri. `FLASH_LATENCY_5`.
- 8\. USB'yi çıkarıp takınca program neden duruyor?

  Program Flash'ta; Flash kalıcı hafıza.
- 9\. SET'ten hemen sonra RESET yazıp sonra beklersen ne olur?

  LED nanosaniyeler yanık kalır, göz göremez; sürekli sönük görünür. Her durumdan sonra bekleme gerekir.
- 10\. B1 butonu hangi modda ayarlı, ne anlama gelir?

  `GPIO_MODE_IT_FALLING`: butona basılınca pin 1'den 0'a düşer ve kesme (interrupt) oluşur.

## 14. Görev 1: for döngüsüyle LED (elle yazılan ilk kod)

Sıfırdan proje kurup kodu elle yazdık: LED 3 kez hızlı yanıp sönüyor, sonra 2 saniye dinleniyor. Bu görevde değişken, `for` döngüsü, port/pin mantığı ve derleme hatası okumayı öğrendik.

### Görev tanımı (tekrar için)

- [ ] Sıfırdan proje: `gorev1_for` (sonraki tekrarlarda `gorev1_for_2`, `_3`…). Kurulum adımları Bölüm 13'teki Nucleo kontrol listesinde.
- [ ] `USER CODE BEGIN PV` altına değişkeni, `USER CODE BEGIN 3` altına döngüyü **elle** yaz.
- [ ] Derle, yükle, analiz sorularını cevapla, değişiklikleri dene.
- [ ] Hedef: 1. tur listeye bakarak, 2. tur sadece takılınca bakarak, 3. tur hiç bakmadan. Kurulum 5 dakikanın altına inince ayarlar oturmuş demektir.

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

### Kurulum adımlarını neden yapıyoruz?

Kurulum bir araba yolculuğuna hazırlık gibi: aracı seç, servis bağlantısını aç, yakıt hattını bağla, hızı ayarla, yola çık.

| Adım | Ne yapıyoruz? | Neden? |
| --- | --- | --- |
| Board Selector → NUCLEO-F446RE | Kartı tanıtıyoruz | CubeMX LED'in PA5'te, butonun PC13'te olduğunu ve saatin ST-Link'ten geldiğini kendisi bilir |
| Unselect All | BSP'yi kapatıyoruz | BSP pin bilgisini gizler; biz HAL ile hangi pini kontrol ettiğimizi görmek istiyoruz |
| Default peripherals: Yes | Karttaki LED, buton ve seri hattı hazırlatıyoruz | PA5'i çıkış yapma ve `LD2` etiketini verme işini CubeMX yapar |
| SYS → Serial Wire | PA13/PA14'ü programlayıcıya ayırıyoruz | Yükleme ve debug bu hattan yapılır; açılmazsa kart zor programlanır (servis soketi) |
| RCC → HSE: BYPASS | Hassas saatin dışarıdan hazır geldiğini söylüyoruz | Nucleo'da kristal yok, ST-Link 8 MHz sinyal veriyor (yakıt hattı) |
| Clock → 180 MHz | 8 MHz'i PLL ile en yüksek hıza çıkarıyoruz | Hızlı çip aynı sürede daha çok iş yapar |
| Project Manager → GENERATE CODE | Ayarları C koduna çeviriyoruz | Clock ekranı `SystemClock_Config()`, pin ayarları `MX_GPIO_Init()` olur |
| CubeIDE → Import | Projeyi kod programına tanıtıyoruz | CubeMX dosyaları diske yazdı ama CubeIDE habersiz |

```
Kartı seç → Servis hattını aç → Saat kaynağını tanıt → Hızı ayarla → Kodu üret → IDE'ye aç
 (Board)      (Serial Wire)        (HSE Bypass)          (180 MHz)     (Generate)    (Import)
```

**PLL'de neden önce bölüp sonra çarpıyoruz?** PLL'in kuralları var: girişte 1–2 MHz, ×N sonrasında 100–432 MHz aralığı ister. Bu yüzden 8 → /4 → 2 → ×180 → 360 → /2 → 180.

### Karşılaştığım sorunlar

**1. /P yanlış seçildi (90 MHz).** /P kutusunda /4 seçiliydi: 360 / 4 = 90 MHz. Kırmızı kutu çıkmadı, çünkü 90 MHz de geçerli bir hız. Derleyici bunu yakalamaz, ancak dikkatli bakan görür. Düzeltme: /P = /2. Kodda kontrolü: `RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;`

**2. Derleme hatası: undeclared.**

```
../Core/Src/main.c:100:31: error: 'yanma_sayisi' undeclared (first use in this function);
did you mean 'yanma_suresi'?
```

| Parça | Anlamı |
| --- | --- |
| `main.c` | Hata bu dosyada |
| `100` | 100. satır |
| `31` | Satırın 31. karakteri |
| `error` | Hata; derleme durdu (warning olsaydı derleme devam ederdi) |
| `undeclared` | Bu isimde tanımlı bir değişken yok |
| `did you mean ...?` | Derleyicinin ipucu |

Sebep: değişkeni `yanma_suresi` diye tanımlayıp `yanma_sayisi` diye kullandım. C için tek harf farkı bile iki ayrı isim demek. Önlem: değişken adını yazarken **Ctrl + Boşluk** ile otomatik tamamla.

"3 errors" yazıyordu ama gerçek hata bir taneydi; diğerleri zincirleme (`make` durdu). **Her zaman ilk hatadan başla.**

**3. Edit Configuration penceresi yine çıktı.** Her yeni projede yeşil oynata ilk basışta açılır, çünkü yükleme ayarı projeye aittir. Kontrol: Main = doğru proje ve `.elf`, Debugger = ST-LINK GDB server + SWD → OK.

### Port ve pin: apartman ve daire benzetmesi

Bir mektup gönderirken sadece "Daire 5" yazarsan postacı bulamaz; her apartmanda bir Daire 5 var. Önce apartmanı, sonra daireyi söylemen gerekir. Çipte pinler 16'şarlı gruplara (**port**) ayrılmış:

```
Port A (apartman A):  PA0  PA1  PA2  PA3  PA4  [PA5]  PA6 ... PA15
Port B (apartman B):  PB0  PB1  PB2  PB3  PB4   PB5   PB6 ... PB15
Port C (apartman C):  PC0  PC1  PC2  PC3  PC4   PC5   PC6 ... PC15
```

"5 numaralı pin" üç portta da var (PA5, PB5, PC5); bu yüzden iki bilgi birden gerekir.

| Parametre | Benzetme | Soru | LED için |
| --- | --- | --- | --- |
| 1. `LD2_GPIO_Port` | Apartman | Hangi grup? | `GPIOA` |
| 2. `LD2_Pin` | Daire no | O gruptaki hangi pin? | `GPIO_PIN_5` |
| 3. `GPIO_PIN_SET` | Ne yapılacak | 1 mi, 0 mı? | 1 yap |

**Fonksiyonu cümle gibi oku:**

```c
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);    // "A portundaki 5 numaralı pine 1 yaz."
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);  // "A portundaki 5 numaralı pine 0 yaz."
```

Parametre sırası sabit: **port, pin, durum**.

**Pin adını çözümlemek (PB0 örneği):**

```
P  B  0
   │  └─ pin numarası 0 → GPIO_PIN_0
   └──── port B         → GPIOB
```

```c
HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_SET);    // PB0'ı yak
HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_RESET);  // PB0'ı söndür
```

| Kart parçası | Pin | Port | Pin numarası |
| --- | --- | --- | --- |
| LED (LD2) | PA5 | `GPIOA` | `GPIO_PIN_5` |
| Buton (B1) | PC13 | `GPIOC` | `GPIO_PIN_13` |

**`LD2_GPIO_Port` nereden çıktı?** CubeMX'in `main.h` içine yazdığı takma isimler: `#define LD2_Pin GPIO_PIN_5` ve `#define LD2_GPIO_Port GPIOA`. Yani `HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);` ile `HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);` aynı şey. Takma isim okunabilirlik için: `LD2` yazınca herkes LED olduğunu anlar.

### Kodun satır satır açıklaması

**`uint8_t yanma_sayisi = 3;`**

| Parça | Anlamı |
| --- | --- |
| `uint8_t` | Tip: işaretsiz 8 bit, 0–255, 1 bayt |
| `yanma_sayisi` | İsim |
| `= 3` | Başlangıç değeri |
| `;` | Komutun sonu |

`USER CODE BEGIN PV` (Private Variables) `main()`'in dışında olduğu için bu bir **global değişken**: her fonksiyon erişir, program boyunca yaşar. Başlangıç değeri olduğu için **data** bölümünde: 3 değeri Flash'ta saklanır, açılışta RAM'e kopyalanır.

**`for (uint8_t i = 0; i < yanma_sayisi; i++)`**

| Bölüm | Ne zaman? | Ne yapar? |
| --- | --- | --- |
| `uint8_t i = 0` | Bir kez, en başta | Sayaç oluşturur, 0 yapar |
| `i < yanma_sayisi` | Her turdan önce | Doğruysa blok çalışır, yanlışsa döngü biter |
| `i++` | Her turdan sonra | `i = i + 1` |

| Tur | i | i < 3? | Ne olur? |
| --- | --- | --- | --- |
| 1 | 0 | evet | yan-sön, i → 1 |
| 2 | 1 | evet | yan-sön, i → 2 |
| 3 | 2 | evet | yan-sön, i → 3 |
| – | 3 | hayır | döngü biter |

`i` bir **yerel değişken**: sadece döngü içinde yaşar, RAM'in stack bölgesinde durur. Döngü dışında kullanılırsa `undeclared` hatası verir.

**`{ }`** Blok: içindeki satırlar her turda birlikte çalışır. Girinti derleyici için önemsiz, insan için önemli.

**`HAL_GPIO_WritePin(...)`** Fonksiyon çağrısı, üç parametre (yukarıdaki tablo). `GPIO_PIN_5` aslında `0x0020` = `0000 0000 0010 0000` = `1 << 5`, yani Ders 2'deki maske. HAL bunu **BSRR** register'ına yazar: `GPIOA->BSRR = GPIO_PIN_5;` (1 yap) ve `GPIOA->BSRR = GPIO_PIN_5 << 16;` (0 yap). BSRR'nin alt 16 biti pini 1, üst 16 biti 0 yapar; önce okumak gerekmez, read-modify-write'a gerek kalmaz. `GPIO_PIN_SET` ve `GPIO_PIN_RESET`, `GPIO_PinState` enum'unun iki değeri. Fonksiyonun içini görmek için üzerine **Ctrl + tıkla**.

**`HAL_Delay(200);`** 200 ms bekler. `HAL_Init()` SysTick zamanlayıcısını her 1 ms'de sayaç artıracak şekilde kurar; `HAL_Delay` sayacın 200 artmasını bekler. Bu **bloklayan bekleme**: işlemci beklerken başka iş yapmaz (180 MHz'te 200 ms ≈ 36 milyon boşa giden saat darbesi). Timer ve interrupt bu yüzden öğrenilecek.

**`HAL_Delay(2000);`** Döngünün dışında; 3 tur bitince bir kez çalışır.

```
while (1) ──► for başlar: i = 0
  │            ├─ i < 3? evet → yak, 200 ms, söndür, 200 ms, i = 1
  │            ├─ i < 3? evet → yak, 200 ms, söndür, 200 ms, i = 2
  │            ├─ i < 3? evet → yak, 200 ms, söndür, 200 ms, i = 3
  │            └─ i < 3? hayır → for biter
  ├──► 2000 ms bekle
  └──► başa dön
```

### Analiz sonuçları

**Döngü süresi:** 1 tur = 200 (yanık) + 200 (sönük) = 400 ms. 3 tur = 1200 ms, + 2000 ms dinlenme = **3200 ms**. (İlk hesabımda 2400 bulmuştum; her turdaki iki beklemeden birini saymamıştım.) Kontrol: 10 döngü ≈ 32 saniye.

**Bellek:** RAM 1.55 KB (%1.21), Flash 6.9 KB (%1.35). Eklenen değişken sadece 1 bayt.

### Görev 1 soruları

- 1\. HAL\_GPIO\_WritePin'in üç parametresi sırayla ne?

  Port (hangi grup, örn. GPIOA), pin (o gruptaki numara, örn. GPIO\_PIN\_5), durum (GPIO\_PIN\_SET = 1, GPIO\_PIN\_RESET = 0).
- 2\. PC7 pinini 1 yapan satırı yaz.

  `HAL_GPIO_WritePin(GPIOC, GPIO_PIN_7, GPIO_PIN_SET);`
- 3\. Neden sadece pin numarası yetmez?

  Aynı numara her portta var (PA5, PB5, PC5). Apartman ve daire gibi: önce port, sonra pin.
- 4\. for (uint8\_t i = 0; i < 5; i++) kaç tur döner? i hangi değerleri alır?

  5 tur; i = 0, 1, 2, 3, 4.
- 5\. Global ve yerel değişken farkı?

  Global (USER CODE BEGIN PV): main'in dışında, her yerden erişilir, program boyunca yaşar. Yerel (i): sadece tanımlandığı blokta yaşar, stack'te durur.
- 6\. "undeclared" hatası ne demek, ilk ne yaparsın?

  Bu isimde tanımlı değişken yok. Satır numarasına git, tanımdaki ve kullanımdaki ismi karşılaştır; ilk hatadan başla.
- 7\. Her tur 200 + 200 ms, 4 tur ve 1 s dinlenme: toplam?

  4 × 400 = 1600, + 1000 = 2600 ms.
- 8\. HAL\_Delay neden "bloklayan" bekleme?

  İşlemci beklerken başka iş yapmaz, sadece SysTick sayacının dolmasını bekler.
- 9\. /P = /4 seçilince neden hata çıkmadı?

  90 MHz de geçerli bir hız, sınır aşılmadı. Mantık hatası; derleyici değil dikkatli göz yakalar.

## 15. Görev 2: if/else ile buton ve LED

Butona basılıyken LED yanıyor, bırakınca sönüyor. Bu görevde pinden okuma (`HAL_GPIO_ReadPin`), `if / else`, `==` ile `=` farkı, aktif düşük buton ve polling öğrenildi.

### Görev tanımı (tekrar için)

- [ ] Sıfırdan proje: `gorev2_if`. Kurulum Bölüm 13’teki Nucleo kontrol listesiyle aynı, ek olarak:
- [ ] **PC13** → sol tık → **GPIO\_Input** (varsayılanı kesme modu, GPIO\_EXTI13). Etiketin **B1** kaldığını kontrol et.
- [ ] **System Core → GPIO** → PC13: Input mode, **No pull-up and no pull-down**.
- [ ] Kodu `USER CODE BEGIN 3` altına elle yaz, derle, yükle, test et.

```c
/* USER CODE BEGIN 3 */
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

### Karşılaştığım sorun: /P yine /4’te kaldı

Görev 1’deki hatanın aynısı: /P kutusu /4 → HCLK 90 MHz, APB1 22.5, APB2 45. CubeMX bu kutuyu varsayılan olarak /4 getiriyor olabilir.

**Son kontrol (sanity check) alışkanlığı:** Clock ayarı bitince tek bir kutuya bak: **HCLK = 180 mi?** Değilse /P’ye bak. Kodda kontrol: `RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2;`

### CubeMX ayarının koddaki karşılığı

|  | Görev 1 | Görev 2 |
| --- | --- | --- |
| B1’in modu (`MX_GPIO_Init`) | `GPIO_MODE_IT_FALLING` (kesme) | `GPIO_MODE_INPUT` (düz giriş) |

```c
/*Configure GPIO pin : B1_Pin */
GPIO_InitStruct.Pin  = B1_Pin;            // hangi pin?      → 13
GPIO_InitStruct.Mode = GPIO_MODE_INPUT;   // ne iş yapacak?  → giriş
GPIO_InitStruct.Pull = GPIO_NOPULL;       // iç direnç?      → yok (kartta var)
HAL_GPIO_Init(B1_GPIO_Port, &GPIO_InitStruct);   // ayarları C portuna uygula
```

`GPIO_InitStruct` bir **struct**, yani bir ayar formu: önce kutucuklar doldurulur (Pin, Mode, Pull), sonra `HAL_GPIO_Init` ile form çipe teslim edilir.

**`static void MX_GPIO_Init(void)`:** Baştaki `void` = fonksiyon geriye değer döndürmüyor. Parantez içindeki `void` = parametre almıyor.

**main.h:** `#define B1_Pin GPIO_PIN_13` ve `#define B1_GPIO_Port GPIOC` → B1 = PC13 (C apartmanı, 13 numaralı daire).

### Elektrik: buton neden basılınca 0 veriyor?

```
   3.3 V
     │
    [R]  ← direnç (kartın üstünde, pull-up)
     │
     ├────────► PC13 (çipin girişi)
     │
   [B1]  ← buton
     │
    GND (0 V)
```

| Buton | Ne oluyor? | PC13 okur |
| --- | --- | --- |
| Boşta | Direnç pini 3.3 V’a çekiyor | **1** |
| Basılı | Buton pini toprağa bağlıyor | **0** |

Buna **aktif düşük (active low)** denir. CubeMX’te “No pull” seçilmesinin sebebi: direnç kartta zaten var. Bağlı olmayan bir giriş pini havada kalır (floating) ve rastgele 0/1 okur; pull-up/pull-down direnci bunu önler.

|  | LED (PA5) | Buton (PC13) |
| --- | --- | --- |
| Mod | Output | Input |
| Yön | Çip → dışarı | Dışarı → çip |
| Kodda | `WritePin` (yaz) | `ReadPin` (oku) |
| Aktiflik | Aktif yüksek (1 = yanar) | Aktif düşük (0 = basılı) |

### Kodun satır satır açıklaması

**`GPIO_PinState buton = HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);`**

Cümle olarak: *“C portunun 13. pinini oku, sonucu `buton` adlı kutuya koy.”*

| Parça | Anlamı |
| --- | --- |
| `GPIO_PinState` | Tip, bir **enum**: sadece `GPIO_PIN_RESET` (0) ya da `GPIO_PIN_SET` (1) |
| `buton` | Değişkenin adı |
| `HAL_GPIO_ReadPin(port, pin)` | Pinin o anki değerini okur ve geri döndürür |
| `=` | Okunan değeri değişkene koy (atama) |

Enum’un HAL’daki tanımı (`stm32f4xx_hal_gpio.h`):

```c
typedef enum
{
  GPIO_PIN_RESET = 0,
  GPIO_PIN_SET          // otomatik olarak 1
} GPIO_PinState;
```

`buton == 0` yerine `buton == GPIO_PIN_RESET` yazmak niyeti okunur kılar.

**`HAL_GPIO_ReadPin` içeride ne yapıyor?** (Üzerine Ctrl + tıkla)

```c
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef* GPIOx, uint16_t GPIO_Pin)
{
  GPIO_PinState bitstatus;
  if ((GPIOx->IDR & GPIO_Pin) != (uint32_t)GPIO_PIN_RESET)
  {
    bitstatus = GPIO_PIN_SET;
  }
  else
  {
    bitstatus = GPIO_PIN_RESET;
  }
  return bitstatus;
}
```

| Parça | Anlamı |
| --- | --- |
| `GPIOx->IDR` | Input Data Register: portun 16 pininin o anki durumu, her bit bir pin |
| `GPIO_Pin` | `GPIO_PIN_13` = `1 << 13`, maske |
| `IDR & GPIO_Pin` | Ders 2’deki **“biti oku” kalıbı**: AND ile sadece 13. bite bak |
| `!= 0` | Sonuç 0 değilse bit 1 |
| `return bitstatus;` | Değeri çağıran yere geri döndür |

Kağıtta çözülen `if (giris & (1 << 5))` alıştırması HAL’ın içinde birebir böyle kullanılıyor.

|  | WritePin | ReadPin |
| --- | --- | --- |
| Ne yapar? | Pine yazar | Pinden okur |
| Parametre | Port, pin, durum (3) | Port, pin (2) |
| Geri döndürür mü? | Hayır (`void`) | Evet (`GPIO_PinState`) |
| Register | BSRR | IDR |

**`if (buton == GPIO_PIN_RESET) { ... } else { ... }`**

`if` = “eğer”, `else` = “değilse”. Koşul doğruysa ilk blok, yanlışsa `else` bloğu çalışır; ikisinden **sadece biri** çalışır.

| Yazım | Adı | Anlamı |
| --- | --- | --- |
| `=` | Atama | Sağdakini soldakine koy |
| `==` | Karşılaştırma | İkisi eşit mi? (doğru/yanlış) |

**Klasik tuzak:** `if (buton = GPIO_PIN_RESET)` yazılırsa `buton`’a 0 konur, ifadenin değeri 0 = yanlış olur ve `if` her seferinde `else`’e gider; LED hiç yanmaz. Derleyici genelde sadece **uyarı** verir, kod derlenir ve sessizce yanlış çalışır.

**Ters eşleşme:** Buton basılıyken 0 okunuyor ama LED’e 1 yazılıyor. Buton aktif düşük, LED aktif yüksek; kod iki dünya arasında çevirmen.

| Buton | Okunan | LED’e yazılan |
| --- | --- | --- |
| Basılı | `GPIO_PIN_RESET` (0) | `GPIO_PIN_SET` → yanar |
| Boşta | `GPIO_PIN_SET` (1) | `GPIO_PIN_RESET` → söner |

**`buton` nerede yaşıyor?** `while(1)` içinde tanımlandığı için **yerel**: stack’te, her turda yeniden oluşur ve tur bitince yok olur. Görev 1’deki `yanma_sayisi` ise global idi.

### Polling

```
while (1) ─► IDR'yi oku (13. bit) ─► buton == 0 mı?
   ▲                                    │
   │                    evet ◄──────────┴──────────► hayır
   │                     │                             │
   │              BSRR: PA5 = 1                 BSRR: PA5 = 0
   └─────────────────────┴─────────────────────────────┘
```

Döngüde `HAL_Delay` olmadığı için saniyede milyonlarca kez dönüp butonu soruyor: “Basıldın mı?” Buna **polling (sürekli sorgulama)** denir. Basit ve güvenilir, ama işlemci bütün zamanını butona bakarak geçirir. **Interrupt** bunun tersi: “Sen işini yap, basılınca ben haber veririm.” Görev 1’deki `GPIO_MODE_IT_FALLING` buydu.

### Görev 2 analiz soruları

- 1\. if içinde GPIO\_PIN\_RESET yerine GPIO\_PIN\_SET yazarsan?

  LED ters çalışır: boştayken yanar, basılıyken söner. Çünkü boştaki buton 1 (SET) okur.
- 2\. == yerine = yazarsan ne olur?

  Derleyici genelde uyarı verir (Problems’te görülür). `buton`’a 0 atanır, koşul hep yanlış olur, LED hiç yanmaz.
- 3\. if'e dokunmadan LED'i ters çalıştır (basılıyken sönsün).

  İlk bloğa `GPIO_PIN_RESET`, else bloğuna `GPIO_PIN_SET` yaz.
- 4\. Basılıyken LED yanıp sönsün, bırakınca sönük kalsın.

  İlk bloğa `HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin); HAL_Delay(100);`, else bloğu aynı kalır (RESET).
- 5\. Buton boştayken PC13 neden 1 okur?

  Karttaki pull-up direnci pini 3.3 V’a çeker. Basılınca buton pini toprağa bağlar ve 0 okunur (aktif düşük).
- 6\. HAL\_GPIO\_ReadPin hangi register'ı okur, hangi Ders 2 kalıbını kullanır?

  IDR’yi okur; `IDR & GPIO_PIN_13` ile “biti oku” (AND maske) kalıbını kullanır.
- 7\. Polling nedir, dezavantajı ne?

  Döngüde bir şeyi sürekli sorgulamak. İşlemci bütün zamanını sormakla geçirir; interrupt bunun alternatifi.
- 8\. GPIO\_PinState nedir?

  HAL’da tanımlı bir enum: GPIO\_PIN\_RESET = 0, GPIO\_PIN\_SET = 1.

## 16. Yol haritası

Yol altı fazdan oluşuyor: şu an Faz 0'dayız, kart gelince her konu kartta küçük bir uygulamayla işlenecek.

*Diagram: Tekrardan portföy projesine altı faz (Yol haritası · 6 faz)*

Faz 1'in sonunda GitHub'da 5-6 çalışan uygulama olacak; staj başvuruları portföy bitmeden o noktada başlayabilir.

**Faz 5 kavramları**

| Kavram | Ne? |
| --- | --- |
| MISRA C | Otomotivde güvenli C yazım kuralları |
| AUTOSAR | Otomotiv yazılım mimarisi standardı |
| ISO 26262 | Fonksiyonel güvenlik standardı |
| UDS | Arıza teşhis protokolü (servisin araca bağlanıp hata okuması) |

## 17. Sıradaki fazların sözlüğü

Bu kelimeleri şimdilik sadece tanımak yeterli; her biri kart üzerinde uygulamayla oturacak.

### Faz 1: Temel birimler

| Kelime | Ne demek? |
| --- | --- |
| Debugger | Programı kartta durdurup satır satır çalıştırmaya ve değişkenleri izlemeye yarayan araç |
| Breakpoint | Programın durmasını istediğin satıra koyduğun işaret |
| Step (adım) | Durmuş programı bir satır ilerletmek |
| Live Expressions | Değişkenlerin değerini program çalışırken canlı izleme penceresi |
| GPIO Input | Pinin dışarıyı dinlediği mod; buton okumak için |
| Floating (boşta) | Hiçbir yere bağlı olmayan giriş pininin rastgele 0/1 okuması |
| Pull-up / Pull-down | Boştaki pini dirençle 1'e (up) ya da 0'a (down) çeken ayar; floating'i önler |
| Debounce | Mekanik buton basılırken birkaç milisaniye 0-1 arasında sıçrar; bu sıçramayı yazılımla süzmek |
| Polling | Bir şeyi döngüde sürekli kontrol etmek ("butona basıldı mı?") |
| Timer | Saat darbelerini sayan sayaç; zamanlama `HAL_Delay` olmadan yapılır |
| Prescaler (PSC) | Timer'ın saymasını yavaşlatan bölücü |
| Period (ARR) | Timer'ın kaça kadar sayıp başa döneceği |
| Interrupt (kesme) | Bir olay olunca CPU'nun işini bırakıp özel bir fonksiyonu çalıştırması |
| ISR / Callback | Kesme gelince çalışan fonksiyon (HAL'da örneğin `HAL_GPIO_EXTI_Callback`) |
| EXTI | Dış pinden gelen kesme (butona basılınca) |
| NVIC | Kesmeleri ve önceliklerini yöneten birim (CubeMX'teki NVIC) |
| `volatile` | Derleyiciye "bu değişken her an dışarıdan değişebilir" der; kesmeyle paylaşılan değişkenlerde şart |
| UART | İki kabloyla (TX gönderir, RX alır) seri haberleşme |
| Baud rate | UART'ın saniyede gönderdiği bit sayısı; yaygın değer 115200 |
| USB-TTL dönüştürücü | Kartın UART'ını bilgisayarın USB'sine bağlayan küçük modül |
| ADC | Voltajı sayıya çevirir; STM32F103'te 12 bit, yani 0–4095 |
| Çözünürlük | ADC'nin kaç adıma böldüğü; 3.3 V / 4096 ≈ 0.8 mV bir adım |
| PWM | Pini çok hızlı açıp kapatarak ortalama gücü ayarlamak (LED parlaklığı, motor hızı) |
| Duty cycle | PWM'de pinin açık kaldığı sürenin yüzdesi; %25 = çeyrek güç |

Timer frekansı = timer saati / ((PSC + 1) × (ARR + 1)). Örnek: 72 MHz / (7200 × 10000) = 1 Hz, yani saniyede bir.

### Faz 2: Haberleşme

| Kelime | Ne demek? |
| --- | --- |
| Master / Slave (Controller / Target) | Haberleşmeyi başlatan taraf ve ona cevap veren taraf |
| I2C | 2 kablolu haberleşme: SDA (veri), SCL (saat). Her cihazın adresi var; birçok cihaz aynı hatta durur. Hatta pull-up direnci gerekir |
| SPI | 4 kablolu, I2C'den hızlı haberleşme: MOSI, MISO, SCK, CS. Her cihaza ayrı CS hattı |
| Sensör register'ı | Sensörün içindeki ayar ve ölçüm kutucukları; I2C/SPI ile bunlar okunup yazılır |
| CAN | Araçlarda ECU'ların konuştuğu, iki kablolu (CAN\_H, CAN\_L), gürültüye dayanıklı hat |
| ECU | Araçtaki her bir kontrol kartı (motor, fren, kapı, gösterge...) |
| CAN transceiver | Çipin CAN sinyalini hatta uygun voltaja çeviren ek entegre (örneğin SN65HVD230) |
| Terminasyon direnci | CAN hattının iki ucuna konan 120 Ω direnç; yansımaları önler |
| CAN ID | Mesajın kimliği; mesajlar adrese değil ID'ye göre gönderilir. Küçük ID = yüksek öncelik |
| Arbitration | İki kart aynı anda konuşursa küçük ID'li kazanır, diğeri bekler; veri kaybolmaz |
| DLC ve data | Mesajdaki veri uzunluğu ve verinin kendisi (klasik CAN'de 0–8 bayt) |
| Bit rate | CAN hattının hızı; araçlarda 500 kbit/s yaygın |
| DMA | CPU'yu meşgul etmeden çevre birimi ile RAM arasında veri taşıyan birim |
| Lojik analizör | Haberleşme hatlarındaki 0/1 sinyallerini bilgisayar ekranında gösteren cihaz |

### Faz 3: Profesyonel iş

| Kelime | Ne demek? |
| --- | --- |
| Driver (sürücü) | Bir donanımı (sensör, ekran) kullanmayı sağlayan, kendi `.c`/`.h` dosyasında duran kod |
| Modüler kod / API | Kodu görevlere göre dosyalara ayırmak; dışarıya açılan fonksiyonlar o modülün API'sidir |
| Datasheet | Çipin özellikleri, pinleri ve elektriksel değerleri |
| Reference Manual | Çevre birimlerinin nasıl çalıştığı ve bütün register'ları (STM32F103 için RM0008) |
| Bare-metal / register seviyesi | HAL kullanmadan doğrudan register'lara bit yazarak programlamak |
| Clock enable | Bir çevre birimini kullanmadan önce RCC'den saatini açmak (örneğin GPIOC saati) |
| Git: commit, branch, push | Kod geçmişini kaydetme, ayrı dalda deneme, GitHub'a gönderme |
| RTOS | Birden çok görevi zamanlayan küçük işletim sistemi (FreeRTOS) |
| Task / Scheduler | RTOS'ta her ayrı iş bir task; hangisinin çalışacağına scheduler karar verir |
| Queue / Mutex / Semaphore | Task'lar arası veri gönderme ve ortak kaynağı sırayla kullanma araçları |
| Race condition | İki iş aynı veriye aynı anda dokununca ortaya çıkan, ara sıra görülen hata |
| Stack / Heap | Fonksiyonların geçici alanı / programın çalışırken istediği esnek alan |
| Watchdog (IWDG) | Kod kilitlenirse çipi otomatik resetleyen bekçi sayaç |
| Low power modları | Pil ömrü için çipi uyutma modları (Sleep, Stop, Standby) |
| Bootloader | Asıl programdan önce çalışıp yeni yazılım yüklemeye izin veren küçük program |

### Faz 4: Portföy projesi

| Kelime | Ne demek? |
| --- | --- |
| Gereksinim (requirement) | Sistemin ne yapması gerektiğini anlatan madde ("Hız 0.1 s içinde gösterilmeli") |
| Sistem mimarisi | Hangi kartın ne iş yaptığını ve birbirleriyle nasıl konuştuğunu gösteren şema |
| CAN mesaj tablosu (DBC) | Hangi ID'de hangi verinin, hangi birimde gönderildiğini tanımlayan tablo/dosya |
| Entegrasyon testi | Ayrı ayrı çalışan kartların birlikte de doğru çalıştığını göstermek |
| README | GitHub'da projeyi anlatan sayfa: ne yapar, nasıl bağlanır, nasıl çalıştırılır |

## 18. Sektöre hazırlık

Bir gömülü mühendisin zamanının en büyük kısmı kod yazmaya değil, "neden çalışmıyor?" sorusunu sistematik biçimde çözmeye gider.

**Bir gömülü mühendisin günü**

| İş | Ne yapılıyor? |
| --- | --- |
| Debug (en büyük pay) | Debugger, osiloskop ve lojik analizörle sorun avlamak |
| Kod yazmak | Yeni özellik ya da sürücü yazmak, var olan kodu düzeltmek |
| Doküman okumak | Datasheet, reference manual (İngilizce, yüzlerce sayfa), gereksinim dokümanları |
| Donanım ekibiyle çalışmak | Yeni kartı ilk kez çalıştırmak (bring-up), sorun yazılımda mı kartta mı tartışmaları |
| Test | Kodun gereksinimleri karşıladığını kanıtlamak; otomotivde HIL test düzenekleri |
| Ekip işleri | Sabah kısa toplantı (standup), Jira'da görev takibi, Git'te code review |
| Dokümantasyon | Ne yapıldığını ve nedenini yazmak; otomotivde süreç (ASPICE) yüzünden payı büyük |

**Hazırlık listesi**

- [ ] Her uygulamayı GitHub'a koy: README, bağlantı şeması, çalıştığını gösteren kısa video ya da GIF.
- [ ] Mülakatın klasik sorularını uygulamalı öğren: `volatile`, interrupt içinde neden uzun iş yapılmaz, pointer'lar, bit işlemleri, I2C/SPI/UART farkı, CAN arbitration, stack ve heap farkı.
- [ ] Teknik İngilizceyi datasheet okuyarak geliştir; akıcı konuşma değil, rahat okuma hedef.
- [ ] Ucuz bir 8 kanallı lojik analizör al; UART, I2C, SPI ve CAN sinyallerini görmeni sağlar. Okulda osiloskopa erişimin varsa kullan.
- [ ] Faz 1 bitince staj başvurularına başla; portföyün tamamlanmasını bekleme.

  ```
  uint8_t kapi_acik = 0;
  
  if (kapi_acik = 1) {
      uyari_v
  ```

## 19. Yazılım dili: neye odaklanmalı?

Gömülü yazılımın ana dili C; zamanın büyük kısmını C'ye ayır, Python'u yardımcı olarak öğren, C++'ı sonraya bırak.

| Öncelik | Dil / araç | Nerede kullanılır? |
| --- | --- | --- |
| 1 | C | Kartın üzerinde çalışan her şey: STM32, HAL, otomotiv ECU'ları, MISRA kuralları |
| 2 | Python | Bilgisayar tarafı: UART verisini okuyup grafiğe dökmek, CAN mesajı göndermek (`python-can`), test script'leri |
| 3 | C++ | Yeni otomotiv projeleri ve yeni nesil AUTOSAR (Adaptive); C sağlamlaştıktan sonra |
| Araç | Git, Linux komut satırı, Makefile/CMake | Her şirkette; kodun nasıl derlendiğini anlamak için |
| Bilgi | MATLAB/Simulink | Bazı otomotiv firmalarında modelden otomatik C kodu üretimi |
| Okuma | Assembly | Yalnızca okuyup anlamak (startup dosyası gibi) |

**C'de bilmen gereken kısım**

| Konu | Neden? |
| --- | --- |
| Değişken tipleri (`uint8_t`, `uint32_t`) | Register'lar ve bellek boyutu |
| Bit işlemleri | Register ayarları (başladın) |
| Pointer'lar | Register'a erişim (`GPIOC->ODR`), fonksiyonlara veri geçirme; mülakatın bir numaralı konusu |
| Diziler ve `struct` | Sensör verisi, CAN mesajı, ayar yapıları (`GPIO_InitTypeDef` bir struct) |
| `enum`, `typedef` | Okunaklı kod (`GPIO_PIN_SET` bir enum değeri) |
| `static`, `const`, `volatile` | Gömülüye özgü anahtar kelimeler; mülakatta mutlaka sorulur |
| `#define`, `#include`, `.h` / `.c` ayrımı | Modüler kod (`LED_Pin` bir `#define`) |
| Fonksiyon pointer'ları | Callback'ler (interrupt'larda) |

Gerekmeyenler: grafik arayüz, web, büyük veri yapıları, `malloc` ile yoğun dinamik bellek (gömülüde çoğu zaman yasak).

**Nasıl çalışılır?**

1. C'yi kartla birlikte öğren: her yeni C konusunu bir STM32 uygulamasında kullan.
2. Kart beklerken Ubuntu'da `gcc` ile kısa C programları yaz; pointer ve struct alıştırmaları kart istemez.
3. HAL'ın kodunu oku: bir fonksiyonun üzerinde **Ctrl + tıkla** yapınca CubeIDE seni koduna götürür.
