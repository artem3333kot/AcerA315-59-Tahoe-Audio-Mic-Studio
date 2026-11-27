# Настройка встроенного микрофона Acer Aspire 3 A315-59-53ER на macOS Tahoe 26 (SimpleHDA + AppleALC)

## 1. Аудит работы кекста на macOS Tahoe 26 (Darwin 25.x)
Начиная с **macOS Tahoe 26**, Apple полностью удалила системный `AppleHDA.kext` из `/System/Library/Extensions`.
Вы используете **`SimpleHDA.kext`** (плагин Lilu от *laobamac*), который динамически поднимает стек `AppleHDA` в памяти при загрузке.

### Что важно знать, чтобы кекст работал без ошибок и не ломал звук:
1. **Codeless-кекст с `AppleHDAHardwareConfigDriver` на Tahoe сам по себе НЕ загрузится**, так как на диске в Tahoe больше нет бандла `com.apple.driver.AppleHDAHardwareConfigDriver`. А перехват `AppleHDAController` на PCI `0x51C88086` конфликтует с `SimpleHDA` + `AppleALC`.
2. Поэтому для **macOS Tahoe 26 + SimpleHDA** рабочая связка без ошибок такая:
   - **Порядок в `Kernel -> Add`**:
     1) `Lilu.kext` (v1.7.1+)
     2) `AppleALC.kext`
     3) `SimpleHDA.kext` (`MinKernel: 25.0.0`)
   - **Обязательный Quirk**: `Kernel -> Quirks -> DisableLinkeditJettison = true`.
   - **Аргументы загрузки (`boot-args`)**: `keepsyms=1 shda-lang=en` (для SimpleHDA).
   - **Только ОДИН источник `layout-id`**: либо `DeviceProperties -> PciRoot(0x0)/Pci(0x1F,0x3) -> layout-id`, либо `alcid=21` в `boot-args`, но **не оба сразу** (требование SimpleHDA).
   - **Скрипт `apply_alc_verbs_tahoe.sh` + `alc-verbs=1`**: если стандартный `layout-id` (21) завёл динамики, но встроенный микрофон тих или молчит, включите `alc-verbs=1` и отправьте вербы пин-карты ALC256 (`NID 0x12 / 0x19 / 0x1A`) через `alc-verb`.

## 2. Критическая проверка для Acer A315-59-53ER (HDA vs Intel SST)
На ноутбуках Acer с Intel Core i5-1235U (Alder Lake) микрофон может быть разведён двумя способами:
- Если в Windows в Диспетчере устройств микрофон висит на **Realtek(R) Audio** — его заведёт связка **SimpleHDA + AppleALC** (подбор `layout-id`: `13`, `21`, `56`, `66`, `11`, `28`) + вербы `alc-verb`.
- Если в Windows указано **«Технология Intel Smart Sound (Intel SST) для цифровых микрофонов»** — цифровой массив DMIC физически подключён к Intel DSP (`8086:51C8`), а не к кодеку Realtek. Ни `SimpleHDA`, ни `AppleALC` не умеют читать Intel SST DMIC: для него в архиве есть шаблон C++ IOKit-драйвера `AcerA315SSTDMIC_Source/` (требует загрузки прошивки SOF на базе проектов *OhMyDSP* / *IntelSSTDMIC*), либо используется микрофон 3.5 мм гарнитуры (который работает через ALC256!).
