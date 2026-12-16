# MeduzaVPN · Türkçe

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/tr.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [İş için tek bir IP adresini nasıl kullanırım?](https://www.meduzavpn.com/tr/personal#work-ip)

MeduzaVPN PERSONAL ile şirketiniz yönetilen VPN sunucusunun özel genel IP adresini izin listesine ekleyebilir. Linux yönetimiyle uğraşmazsınız. Önce iş trafiğinin çıkış IP adresini kontrol edin. Sunucuyu başka bir ülkeye taşırsanız IP değişir ve listeyi güncellemeniz gerekir.

## [İki siteye aynı anda farklı ülkelerden nasıl bağlanırım?](https://www.meduzavpn.com/tr/split-tunneling#two-countries)

MeduzaVPN ULTRA ile Almanya’ya bağlanın ve iş alan adını Hollanda üzerinden yönlendirin. Varsayılan çıkış Almanya olsun. İki konum da etkin olmalı. Yerel bir site üçüncü sunucu olmadan Direct ile VPN dışında kalabilir. Özel kuralları üste alın, kaydedin ve yeniden bağlanın.

## [Şifremi vermeden ailemle VPN’i nasıl paylaşırım?](https://www.meduzavpn.com/tr/sharing#guest-access)

Bir MeduzaVPN sunucusu için tek kullanımlık davet gönderin. Yakınınız daveti 24 saat içinde kendi hesabından kabul eder. Erişimi iptal edince ULTRA cihazlarının bağlantısı birkaç dakika içinde kesilir. Ortak anahtarla kaydedilen profili geçersiz kılmak için sunucu IP adresini değiştirin ve IP izin listelerini güncelleyin.

## [Yönlendiricime hangi OpenWrt paketi uygun?](https://www.meduzavpn.com/tr/devices/router#openwrt)

opkg kullanan OpenWrt 24.10 için hedefi ve paket mimarisini karşılaştırın. Boyutlara ULTRA içeren tam MeduzaVPN istemcisi ve LuCI paneli dahildir. Bağımlılıklar ve güncellemeler için ek alan gerekir. Lite sürümünde ULTRA yoktur.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Kaynak](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Kurulu boyut 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Kurulu boyut 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Kurulu boyut 46.0 MiB

Grafik arayüzü olmayan Linux sistemlerinde CLI kullanın. Apple TV için ayrı bir tvOS uygulaması vardır. [Linux CLI](https://www.meduzavpn.com/tr/devices/linux) · [Apple TV](https://www.meduzavpn.com/tr/devices/apple-tv)

## [Protokol karşılaştırması](https://www.meduzavpn.com/tr/benchmarks)

Bu Linux testinde ilk yanıta kadar geçen sürenin medyanı WireGuard’da en düşüktü. ULTRA v1, 1 MiB indirmede en yüksek medyan hıza ve en kısa medyan toparlanma süresine ulaştı. %2 kayıpta WireGuard bir kez 10 saniye içinde yanıt vermedi. Bu koşulda ULTRA ve MeduzaVPN’in medyan hızları için %95 aralıkları örtüşüyor. İkisinden birinin sürekli üstün olduğu gösterilemedi. Kısa aktarımları kendi laboratuvarımızda test ettik. Mobil ağlarda, Wi-Fi değişimlerinde ve uzun indirmelerde sonuçlar değişebilir. En yüksek hızı ölçmedik. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/tr/personal)

Sıradan bir VPN’de onlarca veya yüzlerce yabancı aynı sunucuyu ve IP adresini paylaşır. PERSONAL ile yalnızca sizin hizmetiniz için özel IP’ye sahip ayrı bir sunucuyu otomatik olarak kuruyoruz — 400 Mbps’ye kadar hız, 13 protokol ve tam kontrol.

## [SHARED](https://www.meduzavpn.com/tr/shared)

Sunucuyu paylaşın, erişiminiz yine size ait olsun. SHARED, günlük gezinme ve uygulamalar için ayrı bir VPN planıdır: ULTRA ile, bir sunucuda en fazla 10 müşteri.

## [FREE](https://www.meduzavpn.com/tr/free)

FREE, MeduzaVPN'in ayrı bir planıdır: 10 Mbps'ye kadar hız, veri sınırı yok ve ULTRA protokolü. Kanalı ve IP adresini diğer müşterilerle paylaşırsınız. · 1 ay (30 gün) · 1 aktif cihaz

## [BUSINESS](https://www.meduzavpn.com/tr/business)

Merkezi ekip çalışma alanı: gruplar, split tunneling, hız sınırları ve cihaz başına anahtar

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/tr/protocols/meduza-ultra)

ULTRA her cihaz için ayrı bir anahtar kullanır ve otomatik olarak yeniden bağlanır. PERSONAL ayrıca WireGuard çekirdeği, ek paket başlığı koruması ve sunucuya özel parametreler içeren MeduzaVPN modunu sunar. SHARED ve FREE, ULTRA kullanır.

## [MeduzaVPN](https://www.meduzavpn.com/tr/protocols/meduza)

MeduzaVPN, başka bir yerden alınmayan, bizim geliştirdiğimiz kendi bağlantı modumuzdur. WireGuard çekirdeği üzerinde çalışır, paket başlıklarını şifreler ve kararsız ve yoğun ağlar dahil olmak üzere kararlı kalacak şekilde tasarlanmıştır.

## [Sunucuyu kurmak için teknik bilgiye veya Linux komutlarına ihtiyacım var mı?](https://www.meduzavpn.com/tr/personal)

Hayır. Sunucu kurulumu, yapılandırması ve bakımı tamamen otomatiktir. MeduzaVPN uygulamasını tek bir Bağlan düğmesiyle kullanırsınız.

## [Birden fazla VPN'e ihtiyacım var mı?](https://www.meduzavpn.com/tr/split-tunneling)

Farklı ülkelerden trafiği yönlendirmek, evet – bir rota, yalnızca sahip olduğunuz bir yere işaret edebilmelidir, bu yüzden en az ikiye ihtiyacınız vardır. Tek bir VPN ile, belirli trafiği doğrudan, VPN üzerinden geçirmek için split tunneling'i kullanabilirsiniz. Bu, genellikle bankacılık veya yabancı adresleri reddeden iş sistemleri için istenen şeydir.

## [Tek giriş, birçok çıkış](https://www.meduzavpn.com/tr/split-tunneling)

Tek ülke ve doğrudan erişim için bir VPN yeterlidir. Aynı anda iki ülkeden çıkış için iki etkin konum gerekir. Doğrudan trafik VPN dışında kalır.

## [Nasıl iptal ederim ve bunun sonrasında ne olur?](https://www.meduzavpn.com/tr/sharing)

Bir davet sadece bir kez geçerlidir ve 24 saat sürer. Sadece MeduzaVPN hesabınız üzerinden kabul edilebilir; kendi hesabınızla paylaşmanız mümkün değildir. Aynı paylaşım listesinde "İptal etmek" düğmesine basın. MeduzaVPN ULTRA'da misafirin cihazları hemen iptal edilir ve birkaç dakika içinde sunucuya erişimini kaybeder. Diğer protokoller sunucu başına tek bir anahtar kullanır, bu yüzden misafirinizin önceden kaydettiği yapılandırma siz IP’yi değiştirene kadar çalışmaya devam eder — erişimin kesin olarak kapanması gerekiyorsa arayüz tam olarak bunu önerir.

## [“En fazla 10”, on cihazım anlamına mı geliyor?](https://www.meduzavpn.com/tr/shared)

Hayır. Bu, tek bir paylaşımlı sunucudaki müşteri yerlerini ifade eder; hesabınızda on cihazlık bir sınır değildir. ULTRA'da cihaz sayısı sınırı yoktur; her cihaz kendi profilini alır.

## [Daha özgür bir internet FREE ile başlar](https://www.meduzavpn.com/tr/free)

Profil ülkesini kendiniz seçersiniz. Yayımlanmış listesindeki siteler, VPN koruması olmadan normal bağlantınız üzerinden açılır. Kaydetmeden önce listeyi inceleyebilirsiniz.

## [Ekipler ve şirketler için VPN](https://www.meduzavpn.com/tr/business)

Merkezi ekip çalışma alanı: gruplar, split tunneling, hız sınırları ve cihaz başına anahtar

## [OpenWrt](https://www.meduzavpn.com/tr/devices/router)

Tamamen kontrol edilen daemon: tüm protokoller, MeduzaVPN ULTRA dahil. Ayrıca, tüm ayarları buradan router'ın web arayüzünden yapılabileceği bir sayfa.

## [Planınızı seçin](https://www.meduzavpn.com/tr/pricing)

Tüm dönem için indirimsiz temel fiyat. Güncel teklifleri ve uygunluğu sipariş sırasında kontrol edin.

**PERSONAL** · 1 ay — USD 5.99 · 3 ay — USD 16.99 · 6 ay — USD 31.99 · 12 ay — USD 54.99

**SHARED** · 1 ay — USD 1.99 · 3 ay — USD 5.59 · 6 ay — USD 10.49 · 12 ay — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/tr/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/tr/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/tr/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/tr/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/tr/protocols/vless) · [V2Ray](https://www.meduzavpn.com/tr/protocols/v2ray) · [Xray](https://www.meduzavpn.com/tr/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/tr/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/tr/protocols/outline) · [Hysteria](https://www.meduzavpn.com/tr/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/tr/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/tr/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/tr/protocols/softether)
