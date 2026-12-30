# EternalOS 1.0

Небольшая ОС с графическим рабочим столом. Лицензия: Boost Software License 1.0.

## Требования
- 64-битный процессор с включённой виртуализацией (Intel VT-x / AMD SVM) в BIOS
- Linux с рабочим столом (X11 или XWayland)
- curl для браузера и магазина

## Запуск из архива
unzip EternalOS_v1.zip -d EternalOS_v1
cd EternalOS_v1
chmod +x eternalos
./eternalos
## Запуск из GitHub
git clone https://github.com/Cocowet/EternalOS.git
cd EternalOS
chmod +x eternalos
./eternalos
## Если нет доступа к /dev/kvm
sudo usermod -aG kvm $USER
Выйдите из системы и войдите снова.

## Память
От 32 МБ до 32 ГБ, по умолчанию 64 МБ:
./eternalos --ram 256
## Управление
- ПКМ: меню
- Alt+F4 или Ctrl+W: закрыть окно
- Alt+Tab или Alt+: следующее окно
- Ctrl+D: показать стол
- F5: выровнять значки
- F10: меню окна

## Магазин
В терминале EternalOS:
``
store https://raw.githubusercontent.com/Cocowet/EternalOS/main/store/
get hello-elf

## Установка в загрузчик (по желанию)
Сначала сделайте загрузочную флешку с Linux и выключите Secure Boot.
sh
./eternalos --setup

## Сборка из исходников
Нужны gcc и python3:
sh
sh build.sh
`
