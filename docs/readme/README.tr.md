# Octoffice (Türkçe)

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Türkçe**

**Kendi yapay zekâ ekibinizi kurmanızı sağlayan bir PC uygulaması: Claude, ChatGPT, Gemini, DeepSeek ve diğer yapay zekâları istediğiniz yapıda düzenleyin.**

> **Bu, ücretsiz bir önizlemedir (test sürümü).** Uygulama hâlâ geliştiriliyor; özellikler ve ekranlar sık sık değişir, hatalar olabilir. Tam sürümün fiyatı ve koşulları önizlemeden farklı olabilir.

## Octoffice nedir?

Octoffice; Claude, ChatGPT/Codex, Gemini ve DeepSeek gibi **birden çok yapay zekâyı bir şirketin departmanları gibi düzenlemenizi** sağlayan bir Windows PC uygulamasıdır. Yeni yapay zekâlar eklemeye devam etmeyi planlıyoruz.

- **Kendi yapınız:** Departman klasörleri oluşturun, içlerine yönetici ve çalışan sohbetleri yerleştirin, her çalışan sohbetinin altına asıl işi yapan sohbetleri ekleyin. Ekibinizi bir organizasyon şeması çizer gibi kurun.
- **Her göreve uygun yapay zekâ:** Her sohbet için işine uygun yapay zekâyı seçin ve istediğiniz zaman değiştirin.
- **Yöneticiler işi dağıtır:** Yönetici yapay zekâ, altındaki sohbetlere talimat gönderir. Her sohbet hemen işe başlar ve bitirdiğinde raporu kendiliğinden yukarı iletilir. İş birkaç kademe aşağıya ve aynı anda birçok sohbete verilebilir.
- **Önemli kararlar sizin:** Yapay zekâların birbirine verdiği talimatlar sizin onayınız sayılmaz. Varsayılan olarak uygulama yükleme, gönderme, ödeme ve silme işlemlerinden önce size sorar. Ne sıklıkta soracağı, seçtiğiniz izin moduna ve "Always allow" olarak ayarladıklarınıza bağlıdır; "Ignore permissions" modunda çoğu işlem sorulmadan çalışır.
- **Her görev kendi bağlamını korur:** Her sohbetin kendi konuşma geçmişi ve çalışma klasörü vardır.
- **Tek ekran, ayrıca telefonunuz:** Kimin çalıştığını, kimin onay beklediğini bir bakışta görün; telefonunuzdan da kontrol edip onaylayın.
- **Uygulama ücreti yok (önizleme):** Octoffice, her yapay zekâ için zaten sahip olduğunuz abonelikleri, kredileri veya API anahtarlarını kullanır. Uygulama için ayrıca ödeme yapmazsınız.

### Örnek yapı

```
📁 Şirketim
 ├─ 🧑‍💼 Genel yönetici (Claude)
 │
 ├─ 📁 Pazarlama ekibi
 │   ├─ 🧑‍💼 Pazarlama yöneticisi (Claude)
 │   ├─ ✍️ Blog sorumlusu (Gemini)
 │   │   └─ 🛠 Blog yazısı hazırlama (DeepSeek)
 │   └─ 🎬 YouTube sorumlusu (Claude)
 │       ├─ 🛠 Senaryo yazma (Claude)
 │       └─ 🛠 Küçük resim hazırlama (Gemini)
 │
 └─ 📁 Geliştirme ekibi
     ├─ 🧑‍💼 Geliştirme yöneticisi (Claude)
     └─ 📱 Alışveriş uygulaması sorumlusu (Claude)
         ├─ 🛠 Uygulama geliştirme (Codex)
         └─ 🛠 Uygulama inceleme (Gemini)
```

Talimatlar aşağı iner, raporlar yukarı döner.

## İndirme

En son sürümü [Releases](https://github.com/RyanLRyou/octoffice/releases) sayfasından indirin.

| Dosya | Açıklama |
|---|---|
| `Octoffice-PC-r169-….exe` | Windows PC uygulaması |
| `Octoffice-Phone-….apk` | Android telefon uygulaması (isteğe bağlı) |

## Gereksinimler

- Windows 10 veya 11 (64 bit). Ekran kartı yoksa veya sürücüsünde sorun varsa uygulama ekranı işlemciyle çizer (başlık çubuğunda "WARP" görünür ve biraz daha yavaş olabilir).
- Kullanmak istediğiniz her yapay zekâ için bir hesap (abonelik, kredi veya API anahtarı): Claude, ChatGPT, Gemini, DeepSeek ve diğerlerinden en az biri
- Telefon uygulaması için: Android telefon

## Kurulum ve ilk çalıştırma

1. PC için `.exe` dosyasını Releases sayfasından indirip çalıştırın.
2. Uygulamanın henüz kod imzası olmadığı için Windows "Windows kişisel bilgisayarınızı korudu" uyarısını gösterebilir. "Ek bilgi"ye, ardından "Yine de çalıştır"a tıklayın.
3. İlk ekranda, kullanmak istediğiniz her yapay zekâ için "Sign in" düğmesine tıklayın. İlgili şirketin resmî oturum açma sayfası açılır. Gerekli bir yapay zekâ aracı eksikse uygulama nasıl kurulacağını gösterir.
4. Uygulama 12 dilde kullanılabilir (bu README ile aynı diller). İngilizce ve Korece dışındakiler yapay zekâ çevirisi taslaklardır. Başlangıçta Windows dilini izler; Ayarlar › Ekran dili (Settings › Display language) bölümünden değiştirebilirsiniz.

## Telefon uygulaması (isteğe bağlı)

1. `.apk` dosyasını Releases sayfasından indirip telefonunuza kurun. Bilinmeyen kaynaklardan uygulama yüklemeye izin vermeniz gerekebilir.
2. PC uygulamasında Settings › Phone & other PCs bölümünü açıp "Start remote connection" düğmesine tıklayın.
3. Şu iki yoldan biriyle eşleştirin.
   - **QR:** "Connect with the phone QR" düğmesine tıklayın ve telefonunuzun kamerasını PC ekranındaki QR koduna tutun.
   - **USB:** Telefonu USB ile bağlayın, USB hata ayıklamasına izin verin ve "Send the invitation to the Galaxy connected by USB" düğmesine tıklayın.
4. Telefon aynı Wi-Fi ağında değilken de bağlanmak için "Connect from anywhere" seçeneğini açın.

## Daha eski bir önizleme (r169-273 veya öncesi) kullandıysanız

- Yeni PC sürümü ilk kez çalıştığında verileriniz yeni bir klasöre (`%LOCALAPPDATA%\Octoffice`) kopyalanır. Eski klasör (`%LOCALAPPDATA%\WoneLabsWorkspace`) silinmez, olduğu gibi kalır.
- Telefon uygulamasının adı değişti; bu nedenle **yeni telefon uygulamasını kurup yeniden eşleştirmeniz gerekir.** Eskisini, yenisinin çalıştığından emin olduktan sonra kaldırın.

## Veriler ve gizlilik

- Konuşmalarınız ve ayarlarınız yalnızca bilgisayarınızda (`%LOCALAPPDATA%\Octoffice`) saklanır. Geliştiricinin sunucularına gönderilmez.
- "Connect from anywhere" açıkken telefon bağlantısı herkese açık bir aktarma sunucusundan geçebilir. İçerik şifrelidir ve bu sunucu tarafından okunamaz. Telefonu uyandıran bildirimler konuşma içeriği olmadan yalnızca bir sinyal gönderir.
- Oturum açma işlemini her yapay zekâ şirketinin resmî aracı yürütür. Uygulama, Claude Code'un kayıtlı oturum bilgilerini yalnızca Claude kullanım sınırı sıfırlama haklarını kontrol etmek veya kullanmak için okur, yalnızca Anthropic'e gönderir ve saklamaz. Başka hesaplar eklerseniz bunların oturum dosyaları bilgisayarınızdaki uygulama veri klasöründe tutulur.
- Bir yapay zekâya gönderdikleriniz, o şirketin koşullarına ve gizlilik politikasına tabidir.

## Önizleme koşulları

- Bu önizleme kişisel deneme amacıyla ücretsiz olarak, **olduğu gibi ve garantisiz** sunulur.
- Uygulamanın kullanımından doğan veri kaybından veya zarardan geliştirici sorumlu değildir. Önemli dosyalarınızı kendiniz yedekleyin.
- Kurulum dosyalarını yeniden dağıtmayın, satmayın, kaynak koduna dönüştürmeyin veya değiştirmeyin. Paylaşmak için bu deponun adresini verin.
- Önizleme önceden bildirilmeden değişebilir veya sona erebilir.

## İletişim

Sorunları ve önerileri bu deponun [Issues](https://github.com/RyanLRyou/octoffice/issues) bölümünden iletebilirsiniz. Issues herkese açıktır; lütfen kişisel bilgilerinizi ve ekran görüntülerindeki hassas içeriği gizleyin.

---

© WoneLabs. Bu depoda yalnızca kurulum dosyaları bulunur; kaynak kod yayımlanmaz.
