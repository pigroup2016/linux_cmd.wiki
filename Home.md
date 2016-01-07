Welcome to the linux_cmd wiki!
Đọc nhiệt độ của  RasPI:
B1: Tạo file bash tên temp


`#!/bin/bash
cpuTemp0=$(cat /sys/class/thermal/thermal_zone0/temp)
cpuTemp1=$(($cpuTemp0/1000))
cpuTemp2=$(($cpuTemp0/100))
cpuTempM=$(($cpuTemp2 % $cpuTemp1))

gpuTemp0=$(/opt/vc/bin/vcgencmd measure_temp)
gpuTemp0=${gpuTemp0//\'/º}
gpuTemp0=${gpuTemp0//temp=/}

echo CPU Temp: $cpuTemp1"."$cpuTempM"ºC"
echo GPU Temp: $gpuTemp0`


B2: 
Thực thi
`pi@YuuberryPi ~ $ ./temp      
CPU Temp: 56.2ºC
GPU Temp: 56.2ºC
pi@YuuberryPi ~ $`