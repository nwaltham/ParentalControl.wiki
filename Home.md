Welcome to the ParentalControl wiki!

Just some notes on raspberry pi specifics

`sudo apt-get install libnotify-bin`

`sudo apt-get install notification-daemon`

`sudo apt install at-spi2-core`


`~/.config/autostart $ cat notification.desktop `

`[Desktop Entry] `

`Type=Application`

`Exec=/usr/lib/notification-daemon/notification-daemon`

`DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1001/bus notify-send Hello`


https://github.com/makubi/bash-helper-scripts/blob/master/libnotify/notify-send-as-root.sh


