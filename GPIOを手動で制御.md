GPIOをデバイスに直で読み書きして制御する方法。
どの言語でも基本はこれをコード化したものである。

> あああ

`pi@raspberrypi:~ $ ls -l /sys/class/gpio
合計 0
-rwxrwx--- 1 root gpio 4096  5月 26 18:50 export
lrwxrwxrwx 1 root gpio    0  5月 26 18:50 gpiochip0 -> ../../devices/platform/soc/3f200000.gpio/gpio/gpiochip0
-rwxrwx--- 1 root gpio 4096  5月 26 18:50 unexport
pi@raspberrypi:~ $ sudo echo "18" > /sys/class/gpio/export 
pi@raspberrypi:~ $ ls -l /sys/class/gpio
合計 0
-rwxrwx--- 1 root gpio 4096  6月 23 11:52 export
lrwxrwxrwx 1 root gpio    0  6月 23 11:52 gpio18 -> ../../devices/platform/soc/3f200000.gpio/gpiochip0/gpio/gpio18
lrwxrwxrwx 1 root gpio    0  5月 26 18:50 gpiochip0 -> ../../devices/platform/soc/3f200000.gpio/gpio/gpiochip0
-rwxrwx--- 1 root gpio 4096  5月 26 18:50 unexport
pi@raspberrypi:~ $ cd /sys/class/gpio/gpio18
pi@raspberrypi:/sys/class/gpio/gpio18 $ ls -la
合計 0
drwxrwx--- 3 root gpio    0  6月 23 11:52 .
drwxr-xr-x 3 root root    0  6月 23 11:52 ..
-rwxrwx--- 1 root gpio 4096  6月 23 11:52 active_low
lrwxrwxrwx 1 root gpio    0  6月 23 11:52 device -> ../../../gpiochip0
-rwxrwx--- 1 root gpio 4096  6月 23 11:52 direction
-rwxrwx--- 1 root gpio 4096  6月 23 11:52 edge
drwxrwx--- 2 root gpio    0  6月 23 11:52 power
lrwxrwxrwx 1 root gpio    0  6月 23 11:52 subsystem -> ../../../../../../../class/gpio
-rwxrwx--- 1 root gpio 4096  6月 23 11:52 uevent
-rwxrwx--- 1 root gpio 4096  6月 23 11:52 value
pi@raspberrypi:/sys/class/gpio/gpio18 $ cat active_low direction edge value 
0
in
none
0
pi@raspberrypi:/sys/class/gpio/gpio18 $ sudo echo out > direction 
pi@raspberrypi:/sys/class/gpio/gpio18 $ cat active_low direction edge value 
0
out
none
0
`