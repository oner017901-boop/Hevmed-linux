# Arayüz ve giriş ekranı

Grafik oturumu LightDM tarafından başlatılır ve Openbox oturumu kullanılır. Eski özel `xinit` servisi, `startx` profil otomatiği ve nodm kullanılmaz. Canlı sistemin `hevmed` kullanıcısı LightDM üzerinden otomatik oturum açar.

Görsel tema gece göğü, ay ışıklı dağlar, mor vurgular ve kurt silüeti kullanır. SVG kaynak görsel derleme sırasında hafif PNG duvar kâğıdına dönüştürülür.

Yaklaşık 512 MB RAM hedefi tasarım hedefidir; gerçek bellek kullanımı ve fiziksel donanım uyumluluğu henüz ölçülmemiştir.

Önceki ISO'da LightDM yerine özel `xinit`/`startx` yolları etkinleştirildiği için siyah ekran görüldü. Yeni ISO'da LightDM tek grafik oturum yöneticisidir; doğrulama sonucu yeni derleme ve önyükleme testinden sonra raporlanmalıdır.
