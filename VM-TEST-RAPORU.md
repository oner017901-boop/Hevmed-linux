# HevMed Linux Sanal Makine Test Raporu



- QEMU `qemu-system-i386`
- Makine: `pc`
- CPU: Pentium III uyumluluğu
- RAM: 1024 MB
- BIOS: SeaBIOS
- Ağ: QEMU user-mode networking, e1000
- ISO: `HevMed-Linux-i386.iso`


| Test | Sonuç |
|---|---|
| ISO 9660 ve BIOS önyükleme | Başarılı |
| Syslinux önyükleme modülleri | Başarılı; eksik `ldlinux.c32` düzeltildi |
| Live boot menüsü | Başarılı |
| Kernel ve initramfs yükleme | Başarılı |
| Live squashfs bağlama | Başarılı |
| systemd başlatma | Başarılı |
| Sanal makinenin 5 dakika çalışması | Başarılı |
| LightDM grafik giriş ekranı | Başarısız; son görüntü siyah ekran |
| Masaüstü oturumu | Doğrulanamadı |


İlk testte ISO, `ldlinux.c32` bulunamadığı için önyüklemiyordu. Syslinux modülleri ISO’ya eklenerek bu hata giderildi. İkinci testte ISO önyükleme menüsüne ulaştı ve Live sistemi başlattı.

Daha sonra sistemin `sysvinit` ile başladığı ve `user-setup` betiğinin systemd beklediği görüldü. Derleme `systemd` kullanacak şekilde düzeltildi. Güncel ISO systemd servislerini başlatıyor, live squashfs dosya sistemini bağlıyor ve sanal makinede çalışır durumda kalıyor.

Buna rağmen yaklaşık beş dakikalık QEMU testinin sonunda LightDM giriş ekranı görünmedi; ekran siyah kaldı. Bu nedenle mevcut sürüm **önyükleme ve Live sistem seviyesi testini geçti, ancak grafik masaüstü testi başarısız olduğu için tam kullanılabilir sürüm olarak onaylanmadı**.


![QEMU son ekranı](hevmed-vm-test-final.png)

Güncel ISO SHA-256:

```text
ed334ca0a1de8c6a04e936e7d52fbbbefc69a478be407b69bb9c4aec6b3b50c4
```

## Güncel kaynak değişiklikleri

Yukarıdaki sonuçlar önceki ISO'ya aittir; yeni kaynakla oluşturulacak ISO için test sonucu değildir. Önceki yapılandırma LightDM'i maskeliyor, özel `xinit` servisini görüntü yöneticisi olarak bağlıyor ve ayrıca TTY profilinden `startx` çalıştırıyordu. Yeni kaynakta LightDM tek grafik oturum yöneticisi olarak etkinleştirildi ve bu çakışan yollar kaldırıldı.

Bu rapor bölümü ilk yazıldığında yeni ISO'nun Actions derlemesi ve BIOS/QEMU başlatma smoke testi henüz tamamlanmamıştı. Bu testler LightDM ekranını, Openbox masaüstünü veya gerçek fiziksel donanım uyumluluğunu tek başına doğrulamaz.

## Yeni i386 ISO doğrulaması

GitHub Actions derlemesi 10 Aralık 2026 tarihinde başarıyla tamamlandı:

- Çalıştırma: [48630759681](https://github.com/oner017901-boop/Hevmed-linux/actions/runs/48630759681)
- ISO: `HevMed-Linux-i386.iso` (i386, yaklaşık 1090 MiB)
- ISO yapısı: BIOS ve UEFI El Torito önyükleme girdileri ile `/live/filesystem.squashfs` doğrulandı.
- QEMU: 512 MiB RAM ile başlatıldı ve 90 saniyelik headless smoke testi boyunca çalıştı.
- SHA-256: `e3f3fd7449bc05a86d76df0db20c132a6c0857c50cbdfdd01d7b7f354927516d`

Bu headless test, ISO'nun önyüklenebilir olduğunu ve sanal makinenin erken kapanmadığını doğrular; LightDM giriş ekranının göründüğünü veya masaüstü oturumunun kullanılabilir olduğunu doğrulamaz. Grafik masaüstü ve fiziksel donanım testleri hâlâ ayrıca yapılmalıdır.
