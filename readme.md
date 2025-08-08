---

## Project Structure Suggestion


hackrf-wifijammer-setup/
│
├── install_hackrf.sh
├── install_gr_osmosdr.sh
├── install_glfw.sh
├── install_wifi_drivers.sh
├── install_wifijammer.sh
├── run_wifijammer.sh
└── README.md


---

### Example `README.md`

````markdown
# HackRF + GNU Radio + WiFiJammer Setup

This project provides step-by-step scripts to install and configure **HackRF**, **GNU Radio**, and **WiFiJammer** with the required drivers and dependencies.

> ⚠️ For **educational and research purposes only**. Using WiFi jamming or interfering with wireless networks without permission is illegal in most countries.

---

## 1. Requirements

- Ubuntu / Debian-based Linux
- Internet connection
- `sudo` privileges
- Compatible hardware:
  - [HackRF One](https://greatscottgadgets.com/hackrf/)
  - TL-WN722N V2/V3 WiFi adapter or compatible chipset

---

## 2. Installation Steps

### Install HackRF
```bash
git clone https://github.com/mossmann/hackrf.git
cd hackrf/host/
mkdir build && cd build
cmake ../ -DINSTALL_UDEV_RULES=ON
make && sudo make install
sudo ldconfig
````

---

### Install GNU Radio with gr-osmosdr

```bash
git clone https://github.com/osmocom/gr-osmosdr.git
cd gr-osmosdr/
git checkout origin/gr3.8
git submodule update --init --recursive
mkdir build && cd build
cmake ../
make && sudo make install
sudo ldconfig
```

---

### Install GLFW (Optional for some graphics features)

```bash
sudo apt-get install cmake xorg-dev libglu1-mesa-dev
cd ~/src
git clone https://github.com/glfw/glfw
```

---

### Install WiFi Drivers for TL-WN722N V2/V3

```bash
sudo apt -y install linux-headers-generic build-essential dkms git
cd /usr/src
sudo git clone https://github.com/abhijeet2096/TL-WN722N-V2
sudo dkms add ./TL-WN722N-V2
sudo dkms build -m 8188eu -v 1.2
sudo dkms install -m 8188eu -v 1.2
sudo modprobe 8188eu
```

---

### Install WiFiJammer

```bash
pip3 install scapy==2.4.3
git clone https://github.com/hash3liZer/wifijammer.git
cd wifijammer
python3 wifijammer.py --help
```

---

## 3. Usage

Run GNU Radio Companion:

```bash
gnuradio-companion &
```

Run WiFiJammer:

```bash
sudo python3 wifijammer.py -i wlan1mon -c 6 --aggressive
```

---

## 4. Troubleshooting

* If HackRF is not detected:

```bash
hackrf_info
```

* If WiFi adapter is not in monitor mode:

```bash
sudo airmon-ng start wlan1
```

---

## 5. Disclaimer

This project is for **learning purposes**. Do not use for unauthorized network interference.

```

```
---

1. **`install_hackrf.sh`** – builds and installs HackRF
2. **`install_gr_osmosdr.sh`** – builds GNU Radio osmocom blocks
3. **`install_glfw.sh`** – installs GLFW dependencies
4. **`install_wifi_drivers.sh`** – installs TL-WN722N V2/V3 drivers
5. **`install_wifijammer.sh`** – installs WiFiJammer and dependencies
6. **`run_wifijammer.sh`** – example runner script

---

### `install_hackrf.sh`

```bash
#!/bin/bash
set -e

echo "[*] Installing HackRF..."
sudo apt-get update
sudo apt-get install -y git cmake build-essential libusb-1.0-0-dev pkg-config

git clone https://github.com/mossmann/hackrf.git
cd hackrf/host/
mkdir -p build && cd build
cmake ../ -DINSTALL_UDEV_RULES=ON
make -j$(nproc)
sudo make install
sudo ldconfig

echo "[+] HackRF installation complete!"
```

---

### `install_gr_osmosdr.sh`

```bash
#!/bin/bash
set -e

echo "[*] Installing gr-osmosdr..."
sudo apt-get install -y gnuradio-dev libboost-all-dev libusb-1.0-0-dev libusb-dev

git clone https://github.com/osmocom/gr-osmosdr.git
cd gr-osmosdr/
git checkout origin/gr3.8
git submodule update --init --recursive
mkdir -p build && cd build
cmake ../
make -j$(nproc)
sudo make install
sudo ldconfig

echo "[+] gr-osmosdr installed!"
```

---

### `install_glfw.sh`

```bash
#!/bin/bash
set -e

echo "[*] Installing GLFW..."
sudo apt-get install -y cmake xorg-dev libglu1-mesa-dev

mkdir -p ~/src
cd ~/src
git clone https://github.com/glfw/glfw

echo "[+] GLFW cloned successfully!"
```

---

### `install_wifi_drivers.sh`

```bash
#!/bin/bash
set -e

echo "[*] Installing TL-WN722N V2/V3 drivers..."
sudo apt -y install linux-headers-generic build-essential dkms git

cd /usr/src
if [ ! -d "TL-WN722N-V2" ]; then
    sudo git clone https://github.com/abhijeet2096/TL-WN722N-V2
fi

sudo dkms add ./TL-WN722N-V2
sudo dkms build -m 8188eu -v 1.2
sudo dkms install -m 8188eu -v 1.2
sudo modprobe 8188eu

echo "[+] WiFi driver installed!"
```

---

### `install_wifijammer.sh`

```bash
#!/bin/bash
set -e

echo "[*] Installing WiFiJammer..."
sudo apt-get install -y python3-pip
pip3 install scapy==2.4.3

git clone https://github.com/hash3liZer/wifijammer.git
cd wifijammer
python3 wifijammer.py --help || true

echo "[+] WiFiJammer installed!"
```

---

### `run_wifijammer.sh`

```bash
#!/bin/bash
set -e

if [ -z "$1" ]; then
    echo "Usage: $0 <interface> [channel]"
    exit 1
fi

IFACE=$1
CHANNEL=${2:-6}

echo "[*] Starting WiFiJammer on $IFACE channel $CHANNEL..."
sudo python3 wifijammer/wifijammer.py -i "$IFACE" -c "$CHANNEL" --aggressive
```

---



```bash
chmod +x *.sh
./install_hackrf.sh
./install_gr_osmosdr.sh
./install_wifi_drivers.sh
./install_wifijammer.sh
```


