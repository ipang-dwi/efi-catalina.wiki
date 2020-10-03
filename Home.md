Welcome to the efi-catalina wiki!

[![FIRSTPLATO](https://www.firstplato.com/img/logo.png)](https://www.firstplato.com)

Welcome to the efi-catalina wiki! Craft a perfect Hackintosh for daily used. By [ipang-dwi](https://wwww.firstplato.com)

> Kita masih berusaha bertahan dari Covid-19 di Indonesia dan negara lainnya, bersama kita bisa melewati ini..

![My Asus X45C Hackintosh](https://raw.githubusercontent.com/ipang-dwi/efi-catalina/master/img/v6/2.png)

> masih dalam proses penulisan yak, jadi bila ada yang belum lengkap atau sempurna, harap dimaklumi.. meskipun untuk membangun Hackintosh PC/Laptop, namun sangat disarankan memakai tools dan kext yang free dan opensource..

Repo ini dibuat untuk memudahkan bagi yang ingin mempelajari dan mencoba menginstall Mac OS Catalina pada PC/Laptop non Apple. Bisa juga diterapkan pada versi sebelum, maupun sesudahnya, semua langkah-langkahnya sama. Hanya perlu penyesuaian kextnya saja.

**Pra Install**
* Pastikan PC/Laptop kamu memenuhi [Minimum Requirements](https://support.apple.com/en-us/HT210222). Pada repo ini, dipergunakan media laptop Asus X45C.
* Download installer MacOS yang sudah include clover bootloader di [sini](https://mirrors.dtops.cc/iso/MacOS/daliansky_macos/) atau dari forum olarila di [sini](https://www.olarila.com/topic/6278-new-vanilla-olarila-images/). Dan buat bootable USB dengan flashdisk minimal 16GB, bisa dengan menggunakan [Transmac](https://www.acutesystems.com/scrtm.htm) atau [Etcher](https://www.balena.io/etcher/). Caranya baca [di sini](https://github.com/ipang-dwi/efi-high-sierra/wiki/Cara-create-bootable-installer-MacOS-dengan-Transmac) yang menggunakan Transmac, dan [di sini]() yang menggunakan Etcher.
* Replace isi dari partisi EFI dengan file EFI dari [sini](https://www.olarila.com/topic/5676-folders-for-all-chipsets-clover-and-opencore/). Sesuaikan sama chipset yang dipakai yaa. Search aja di google tipe sama merk Laptop atau Motherboard yang dipakai, bila tidak tahu chipset yang dipakai saat ini.
* Buat file config untuk Clover dengan [cara ini](https://github.com/ipang-dwi/efi-catalina/wiki/Membuat-file-config.plist-untuk-Clover).
* Pastikan di dalam folder EFI/Clover/ACPI/Patched/ ada file ini SSDT-EC.aml, jika tidak ada, download dan pastekan di folder tersebut dari [sini](https://github.com/ipang-dwi/efi-catalina/raw/master/EFI/EFI/CLOVER/ACPI/patched/SSDT-EC.aml).
* Untuk mempercepat proses installasi [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Essential-Kext).
* Disable secure boot pada BIOS/UEFI, dan boot dari USB.

**Install**
* Lakukan proses installasi pada PC/Laptop.
* Karena versi yang dipakai ini adalah versi 10.15, maka secara otomatis format yang dipakai untuk partisinya adalah APFS. Jadi saat kamu memilih jenis partisi lain, tetap akan diformat APFS oleh installernya. 
* Saat installasi pastikan untuk tidak terkoneksi dengan internet, dan tidak perlu setup jaringan, baik LAN maupun WAN.
* Saat create user baru, masukkan password 4 karakter saja. Fungsinya agar saat butuh installasi kext atau app, atau akses lain yang memerlukan password, tidak ribet untuk ketik panjang-panjang. Tapi setelah setup selesai, bisa diganti password sepanjang-panjangnya.
* Jika ada message warning atau error, atau terhenti di tengah jalan ketika installasi, silahkan post masalahnya di grup [FB Forum Hackintosh Indonesia](https://www.facebook.com/groups/259810757548439/), bisa tag @ipang dwi agar saya response. *saya response jika lagi tidak crowded yaa.

**Pasca Install**
* Setelah proses installasi selesai, saatnya menginstall semua kext yang diperlukan.
* Install DPCI Manager, untuk mengetahui semua detail setiap hardware yang kamu pakai. Karena setiap hardware memerlukan kext yang sesuai untuk bisa berjalan dengan baik.
* Silahkan install satu per satu kext yang dibutuhkan sesuai dengan vendor dan type hardware yang kamu pakai, search kextnya di Google, atau bisa juga tanya di grup FB [Forum Hackintosh Indonesia](https://www.facebook.com/groups/259810757548439/).
* Lakukan [ini](https://gist.github.com/ipang-dwi/c4f25da302ebb8f537c67c7b51df6ff9), agar bisa memakai password kurang dari 4 karakter di Mac OSX Mojave ke atas, termasuk Catalina. Saya terbiasa memakai password hanya 1 huruf soalnya, ini mempercepat proses kalau kita lagi butuh install kext dan butuh beberapa kali restart untuk mencobanya.
* Kext apa saja yang dipakai di Asus X45C ini, bisa dilihat [di sini](https://github.com/ipang-dwi/efi-catalina/wiki/Kext-Asus-X45C---Catalina).
* Untuk mengaktifkan IGPU atau VGA Intel HD 3000 [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Install-Kext-Intel-HD-3000).
* Untuk mengaktifkan Wifi Atheros AR9485 pada Asus X45C [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Mengaktifkan-Wifi-Atheros-AR9485-di-MacOS-Catalina-FullSpeed).
* Untuk mengaktifkan Backlight atau setting brightness [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Mengaktifkan-Backlight-atau-setting-brightness).
* Untuk menggunakan tombol Alt+F5 dan Alt+F6, sebagai tombol Brightness Up and Down, [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Remapping-tombol-Brightness-Up-and-Down-di-MacOS).
* Untuk mengaktifkan Audio [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Mengaktifkan-Audio-dengan-AppleALC-di-MacOS).
* Untuk mengakses dan transfer data ke perangkat Android di MacOS, [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/File-transfer-Android-di-MacOS).
* Terbiasa memakai Windows atau Linux, [lakukan ini](https://github.com/ipang-dwi/efi-catalina/wiki/Nyamankan-diri-di-MacOS) agar kalian nyaman di MacOS.
* [Install Al Qur'an Digital di MacOSX](https://github.com/ipang-dwi/efi-catalina/wiki/Al-Qur'an-Digital-di-MacOSX-dengan-xCHM)

Logs :
- Now on 10.15.6 Build 19G2021, DMG by Daliansky
- 10.15.3 : https://github.com/ipang-dwi/efi-catalina/wiki/10.15.3
- 10.15.1 : https://github.com/ipang-dwi/efi-catalina/wiki/10.15.1

Feel free to reach me on :
- https://firstplato.com
- email : admin@firstplato.com
- WhatsApp : 0856-48587-856
- Yang area Sidoarjo dan sekitarnya, bisa main ke tempat saya bila mau sharing atau butuh bantuan untuk install hackintoshnya, sambil ngopi :coffee:.. :sunglasses:

[![FIRSTPLATO](https://www.firstplato.com/img/logo.png)](https://www.firstplato.com)

> Happy Hackintoshing... :)