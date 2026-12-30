## Установка

Нужен 64-битный Linux с рабочим столом (X11 или XWayland) и включённой виртуализацией в BIOS.

### Из архива
unzip EternalOS_menu.zip -d EternalOS_menu
cd EternalOS_menu
chmod +x eternalos
./eternalos
### Из GitHub
git clone https://github.com/Cocowet/EternalOS.git
cd EternalOS
chmod +x eternalos
./eternalos
### Если нет доступа к /dev/kvm
sudo usermod -aG kvm $USER
Затем выйдите из системы и войдите снова.

### Выбор памяти (от 32 МБ до 32 ГБ, число в МБ)
./eternalos --ram 256
### Установка в загрузчик (по желанию)
./eternalos --setup
Сначала сделайте загрузочную флешку с Linux и выключите Secure Boot.

### Сборка из исходников (нужны gcc и python3)
sh build.sh
