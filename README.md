# -Garmin-n-vi-200-como-Dashboard-USB-en-Linux-WSL-Port-Comunitario-
Este repositorio documenta cómo portar y ejecutar el proyecto original AZ0228/garmin-nuvi-lab y la bifurcación de Iemand005/garmin-nuvi-lab en Linux , usando libusb en lugar de IOKit (macOS), para convertir un Garmin nüvi 200 en un monitor de PC (CPU, RAM, GPU, Batería, Clima) con pantallas táctiles por swipe.


📋 Requisitos
Hardware
Garmin nüvi 200 (probado con HWID 0660, Software 5.00).

Tarjeta microSD con adaptador SD (FAT16/FAT32, ≤ 32 GB).

Lector de tarjetas SD (para grabar la SD desde la PC).

Cable USB mini-USB (el del nüvi).

PC con Windows 10/11 + WSL2 (Ubuntu) o Linux nativo con acceso a USB.

Software (Ubuntu/WSL)
bash
sudo apt update
sudo apt install -y gcc libusb-1.0-0-dev llvm usbutils python3 python3-pip python3-venv
Para WSL2, necesitas pasar el dispositivo USB a Linux:

powershell
# En PowerShell como Administrador (Windows)
winget install usbipd
usbipd list
usbipd bind --busid=<BUSID>
usbipd attach --wsl --busid=<BUSID>
🛠️ Paso 1: Preparar el entorno Python
bash
git clone https://github.com/TU_USUARIO/garmin-nuvi-lab.git # o el repo base
cd garmin-nuvi-lab
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install psutil  # para leer CPU/RAM/Batería en el dashboard
Nota: Si trabajas en WSL y VS 2022, puedes editar los scripts desde Windows en \\wsl$\Ubuntu\home\TU_USUARIO\garmin-nuvi-lab\scripts\.

📦 Paso 2: Extraer el firmware del nüvi 200
Conecta el nüvi a Windows en modo Mass Storage, monta la unidad en WSL y copia el .GCD:

bash
sudo mkdir -p /mnt/f
sudo mount -t drvfs F: /mnt/f
cp /mnt/f/Garmin/GUPDATE.GCD ~/garmin-nuvi-lab/analysis/gcd/
Inspecciona y extrae el boot candidato:

bash
python3 scripts/inspect_gcd.py analysis/gcd/GUPDATE.GCD analysis/gcd/inspect_out/
cp analysis/gcd/inspect_out/boot-candidate.bin analysis/gcd/boot-candidate.bin
python3 scripts/extract_nested_boot.py
Debe reportar hwid: 660, software_version: 500 y generar resident-boot-candidate.bin.

🔨 Paso 3: Compilar el payload del reproductor
El proyecto original usa xcrun (macOS). En Linux edita scripts/build_rectangle_probe.py y scripts/disasm_window.py reemplazando:

['xcrun', 'clang', ...] → ['clang', ...]

['xcrun', 'llvm-objdump', ...] → ['llvm-objdump', ...]

Luego:

bash
python3 scripts/build_rectangle_probe.py --experiment player
python3 scripts/audit_player_probe.py
Esto genera analysis/player-probe/player-candidate.bin (base 0x10040000, handoff mode 12).

💾 Paso 4: Preparar la tarjeta SD
El stager original (stage_player_probe.py) exige un loader antiguo (OLD) con hash de macOS que no se puede reproducir en Linux. Solución práctica para SD nueva:

bash
sudo mkdir -p /mnt/g
sudo mount -t drvfs G: /mnt/g   # ajusta la letra de tu SD
mkdir -p /mnt/g/Garmin/Updater/0660
cp analysis/player-probe/player-candidate.bin /mnt/g/Garmin/Updater/0660/ldr.bin
sync
Verifica el hash:

bash
sha256sum /mnt/g/Garmin/Updater/0660/ldr.bin
# debe coincidir con el sha256 de player-candidate.bin
Expulsa la SD correctamente desde Windows. Insértala en el nüvi apagado y enciéndelo. Debería aparecer la interfaz "SPOTIFY / LAB".

🔌 Paso 5: Portar el puente USB (IOKit → libusb)
Crea scripts/player_usb_host_linux.c (traducción directa de player_usb_host.c). Puntos clave:

IOUSBDevRequestTO → libusb_control_transfer.

find_lab(): buscar VID 0x091e, PID 0xfffe.

⚠️ Fix crítico: en chunk, el firmware espera wValue=0 y wIndex=a (índice del bloque). En macOS se pasaba value=a, index=0, pero en Linux/libusb debe invertirse:

c
failed = control(dev, 0x40, 0x57, 0, a, block, 64); // wValue=0, wIndex=a
Compila:

bash
gcc -O2 -o scripts/player-usb-host scripts/player_usb_host_linux.c -lusb-1.0
mkdir -p analysis/player
cp scripts/player-usb-host analysis/player/player-usb-host
Regla udev (opcional, para permisos):

bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="091e", ATTR{idProduct}=="fffe", MODE="0666"' | sudo tee /etc/udev/rules.d/99-garmin-nuvi.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
Verifica con el nüvi encendido en modo lab:

bash
lsusb | grep 091e   # debe mostrar 091e:fffe
./scripts/player-usb-host serve
# Debe responder: {"ready":true,"text_pairs":48,"queue":8}
Prueba manual (dentro de serve):

text
status
chunk 0 0000... (128 ceros)
Ambos deben responder ok.

🖥️ Paso 6: Dashboard personalizado (Hora, Clima, PC)
Creamos scripts/dashboard_ui.py y scripts/dashboard.py con:

Modo 0 (Tarjetas): 6 tarjetas con Hora/Fecha, CPU, RAM, GPU, Batería, Clima.

Modo 1 (Overlay): imagen de fondo (experiments/dashboard/fondo.png) + textos con sombra.

Swipe horizontal en la pantalla táctil para alternar modos.

Hilo en segundo plano (threading) que consulta a Windows vía powershell.exe cada 3 s para CPU/RAM/GPU/Batería reales (evita bloquear el envío de imagen).

Clima vía Open-Meteo cada 10 min.

Nota para Windows en español: los contadores de rendimiento usan nombres en español (\Procesador(_Total)\% de tiempo de procesador). El código intenta ese nombre y cae a WMI (Win32_PerfFormattedData_PerfOS_Processor) si falla.

Ejecuta:

bash
python3 scripts/dashboard.py
🧯 Solución de problemas comunes
Problema	Causa / Solución
No lab USB device (091e:fffe)	El nüvi no arrancó el payload desde SD, o usbipd no está attached. Revisa pantalla "SPOTIFY / LAB" y usbipd list.
rc=-9 (LIBUSB_ERROR_PIPE) en chunk 1	Falta el fix de wValue/wIndex en player_usb_host_linux.c.
No module named 'PIL'	No activaste .venv (source .venv/bin/activate).
Get-Counter ... no se encontró	Contadores de rendimiento corruptos. Ejecuta como Admin: lodctr /R (en System32 y SysWOW64) y WINMGMT.EXE /RESYNCPERF. O usa el fallback WMI del código.
Garmin lento / se traba	PowerShell tarda ~1 s. El código ya usa hilo aparte; si sigue lento, sube STATS_INTERVAL a 5 s.
Swipe no cambia de pantalla	Ajusta SWIPE_THRESHOLD (40 por defecto) o invierte ejes si el táctil reporta X/Y rotados.
Al apagar el nüvi se pierde todo	Es normal: el payload es RAM-only. Enciende de nuevo con la SD insertada.
🧹 Limpieza y créditos
Proyecto original: AZ0228/garmin-nuvi-lab (concepto, payload ARM, protocolo USB, auditorías).

Bifurcación con soporte nüvi 200/200W/660: Iemand005/garmin-nuvi-lab.

Port a Linux/WSL, puente libusb y dashboard personalizado: [Tu Usuario].

Referencias: Foro GPS Power sobre ldr.bin, documentación de libusb, usbipd-win
