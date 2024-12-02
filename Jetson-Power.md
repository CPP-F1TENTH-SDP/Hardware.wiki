# Jetson Power
Jetson Nano Start Guide: https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit

The Jetson Nano needs a power supply of at least 5V=2A and can handle up to 5V=4A. Depending on the power supply you choose, the Jetson Nano's power inputs are either Micro USB or a DC barrel jack.

For more detailed information on power recommendations and inputs, refer to: https://forums.developer.nvidia.com/t/power-supply-considerations-for-jetson-nano-developer-kit/71637.

## Recommended Power Modes
* Micro USB: 5W
* Barrel Jack: MAXN (10W)

This page details the Jetson Nano's 2 power modes: https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-3275/index.html#page/Tegra%20Linux%20Driver%20Package%20Development%20Guide/power_management_nano.html#wwpID0E0FL0HA

## Tested Voltage for MAXN Power Mode
To ensure smooth operation of the Jetson Nano, it's recommended to use a slightly higher voltage or current. During testing, an adjustable DC power supply of 24V=3A was used. The results suggest increasing the voltage slightly from 5V to 5.15V or 5.25V to avoid the "System throttled due to over-current" warning. This includes the power needed to run a keyboard and mouse. Additional testing is needed to determine the minimum voltage and current to prevent the system from throttling with no peripherals.

Additional information here: https://forums.developer.nvidia.com/t/system-throttled-due-to-over-current/158055/10