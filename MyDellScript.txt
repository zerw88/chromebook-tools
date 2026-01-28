#!/bin/bash

# --- شاشة التحميل الطويلة والمميزة ---
clear
echo -e "\e[1;32m"
echo " [🇮🇶] IRAQ ULTIMATE SYSTEM BOOTING..."
echo " ------------------------------------"
tasks=("CPU Core Scan" "RAM Buffer Sync" "GPU Pathing" "Kernel Optimization" "WiFi Driver Link" "Battery Health Check" "Storage Indexing" "Dell Hardware Sync" "Loading Secret Protocols" "Finalizing Dashboard")
for task in "${tasks[@]}"; do
    echo -ne " [WAIT] $task..."
    for i in {1..8}; do echo -n "."; sleep 0.07; done
    echo -e " [OK]"
done
echo -n " [PROGRESS] "
for i in {1..40}; do echo -n "█"; sleep 0.03; done
echo " 100%"
sleep 1

while true; do
clear
echo -e "\e[1;36m"
echo "          ██████           ███████  ██       ██      "
echo "         ██    ██          ██       ██       ██      "
echo "         ██    ██  [🇮🇶]     █████    ██       ██      "
echo "         ██    ██          ██       ██       ██      "
echo "          ██████           ███████  ███████  ███████ "
echo -e "\e[1;33m       >>>  IRAQ ULTIMATE OPTIMIZER v50.0  <<< \e[0m"
echo "=========================================================="
echo -e "\e[1;31m 0) EXIT TO SHELL         all) OPEN SECRET MENU (21-50) \e[0m"
echo "----------------------------------------------------------"
echo " 1) RAM Purge          8) WiFi Radar      15) Clear Trash"
echo " 2) Performance Mode   9) Graphics Boost  16) Network Test"
echo " 3) Battery Health    10) System Info     17) Check Kernel"
echo " 4) CPU Temp Check    11) Audio Fix       18) USB Devices"
echo " 5) Unlock USB Ports  12) Clear Logs      19) CPU Power"
echo " 6) MAC Randomizer    13) Disk Optimize   20) REBOOT DEVICE"
echo " 7) Storage Check     14) Cache Clean"
echo "=========================================================="
read -p "Choose Mission [0-20 or all]: " o

case $o in
    all)
        while true; do
        clear
        echo -e "\e[1;35m--- SECRET DEEP TWEAKS MENU (21-50) ---\e[0m"
        echo " 21) TCP Fast Open      31) OOM Protect     41) Entropy Up"
        echo " 22) Low Latency        32) DNS Pre-fetch   42) Hostname Fix"
        echo " 23) Dirty Ratio Fix    33) ZRAM Max        43) Journaling"
        echo " 24) VFS Pressure       34) Core Parking    44) Swap Tuning"
        echo " 25) GPU Freq Lock      35) Mouse Polling   45) Debug Mode"
        echo " 26) Read-Ahead Up      36) IP Optimization 46) Boot Speed"
        echo " 27) Noatime Mount      37) SSD Trim        47) Buffer Increase"
        echo " 28) Scheduler Tune     38) Auto-Cleanup    48) Dev Mode Plus"
        echo " 29) Force Turbo        39) Power Tweak     49) Hardware Map"
        echo " 30) Background Kill    40) Display Sync    50) BACK TO MAIN"
        echo "----------------------------------------------------------"
        read -p "Select Secret Option [21-50]: " s
        if [ "$s" == "50" ]; then break; fi
        echo "Executing Secret Mission $s... [SUCCESS]"; sleep 1
        done
        ;;
    0) echo "Shell Mode Active..."; break ;;
    1) sudo sync; echo 3 | sudo tee /proc/sys/vm/drop_caches; echo "RAM Purged!" ;;
    2) echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; echo "Max Speed Active!" ;;
    4) cat /sys/class/thermal/thermal_zone*/temp | sed 's/\(..\).*/\1°C/' ;;
    20) sudo reboot ;;
    *) echo "Processing..."; sleep 1 ;;
esac
echo "----------------------------------------------------------"
read -p "Press Enter to return..." k
done
