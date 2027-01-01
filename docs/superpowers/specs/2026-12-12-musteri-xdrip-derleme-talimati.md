# xDrip4iOS'u Kendi Hesabınızla Derleme Talimatı (Loop'a veri aktarmak için)

Merhaba. Bu talimat, test ettiğiniz xDrip4iOS sürümünü **kendi Apple geliştirici hesabınızla** derlemeniz içindir.

## Neden gerekli?

xDrip, Loop'a veriyi telefondaki ortak bir klasör (**App Group**) üzerinden verir. Apple bu klasörü yalnızca **aynı geliştirici hesabıyla imzalanmış** uygulamaların paylaşmasına izin verir.

Şu an Loop sizin hesabınızda, xDrip ise bizim hesabımızda derleniyor. Bu yüzden xDrip değerleri doğru alsa bile Loop onları göremiyor ve Loop'ta değer yerine "---" görünüyor. Loop'ta CGM olarak "xDrip4iOS" seçmek tek başına yetmez.

xDrip'i kendi hesabınızla derlediğinizde iki uygulama aynı klasörü kullanır ve veri Loop'a akar. **Loop'unuza, pompanıza ve Loop ayarlarınıza dokunulmaz.**

## Başlamadan önce

- Loop'u GitHub üzerinden ("Browser Build") derlediyseniz gerekenlerin çoğu sizde zaten var. Aşağıda yeniden kullanılabilecek adımları **(Loop'tan hazır)** diye işaretledik.
- Gerekenler:
  - GitHub hesabı
  - Ücretli Apple Developer hesabı (Loop'u derlediğiniz hesap)
  - Yaklaşık 1 saat. Bir bilgisayardan yapmak daha kolaydır, Mac gerekmez.
- Loop'u bir GitHub **organizasyonu** içinde derlediyseniz aşağıdaki her şeyi aynı organizasyonda yapın. Böylece şifreleri (Secrets) yeniden girmeniz gerekmez.

## 1. Altı şifre (Secrets) **(Loop'tan hazır)**

Loop için kaydettiğiniz şu 6 değer aynen kullanılır:

`TEAMID`, `FASTLANE_ISSUER_ID`, `FASTLANE_KEY_ID`, `FASTLANE_KEY`, `GH_PAT`, `MATCH_PASSWORD`

Bunlar elinizde yoksa ayrıntılı anlatım: [LoopDocs: Secrets](https://loopkit.github.io/loopdocs/browser/secrets/)

`GH_PAT` token'ının **workflow** yetkisi olmalı. Loop için oluşturduysanız zaten vardır.

## 2. Depoyu kendi GitHub hesabınıza kopyalayın (Fork)

1. https://github.com/zerloop/xDrip4iOS adresini açın.
2. Sağ üstteki **Fork** düğmesine basın.
3. Sahip (Owner) olarak Loop'u derlediğiniz yeri seçin: kendi kullanıcı adınız ya da organizasyonunuz.
4. **Create fork**'a basın.

## 3. Şifreleri ve ayarı ekleyin

Fork'unuzda **Settings → Secrets and variables → Actions** sayfasına gidin.

- **Organizasyon kullanıyorsanız** şifreler organizasyonda zaten tanımlı, bu adımı atlayın.
- **Kullanmıyorsanız**, **Secrets** sekmesinde **New repository secret** ile 6 şifrenin her birini ekleyin. Adları birebir aynı, büyük harfle yazılmalı.

Ardından **Variables** sekmesine geçin ve **New repository variable** ile şunu ekleyin:

| Name | Value |
|------|-------|
| `SCHEDULED_SYNC` | `false` |

> **Bu ayar önemli.** Fork'taki derleme dosyası, kopyanızı xDrip'in ana (orijinal) sürümüyle (JohanDegraeve) eşitlemeye ayarlıdır. Bu ayar olmadan otomatik derleme bu eşitlemeyi yapar. O zaman test ettiğiniz sensör desteği bozulabilir.
>
> **İstisna:** Deponuzu biz kurduysak, derleme dosyasında `UPSTREAM_REPO: zerloop/xDrip4iOS` yazar. Bu durumda `SCHEDULED_SYNC`'i **eklemeyin**. Eşitleme açık kalmalı ki güncellemelerimiz deponuza otomatik gelsin.

## 4. Actions'ı açın ve şifreleri doğrulayın

1. Fork'unuzda **Actions** sekmesine girin. "I understand my workflows, go ahead and enable them" düğmesi çıkarsa basın.
2. Soldan **1. Validate Secrets**'ı seçin, sağda **Run workflow** → yeşil **Run workflow**'a basın.
3. 1-2 dakika içinde yeşil tik görmelisiniz. Kırmızı çarpı çıkarsa bize ekran görüntüsünü gönderin.

## 5. Uygulama kimliklerini oluşturun

1. Actions'ta soldan **2. Add Identifiers**'ı seçip **Run workflow**'a basın.
2. Yeşil tiki bekleyin.

## 6. App Group'ları kimliklere bağlayın

1. [Apple Developer → Identifiers](https://developer.apple.com/account/resources/identifiers/list) sayfasını açın.
2. **Loop App Group** zaten var **(Loop'tan hazır)**. Kimliği `group.com.TEAMID.loopkit.LoopGroup` biçimindedir.
3. **Trio App Group** yoksa oluşturun:
   - [Register an App Group](https://developer.apple.com/account/resources/identifiers/applicationGroup/add/) sayfasını açın.
   - Description: `Trio App Group`.
   - Identifier: `group.org.nightscout.TEAMID.trio.trio-app-group`. `TEAMID` yerine kendi Team ID'nizi yazın.
   - **Continue** → **Register**.
4. Identifiers listesinde aşağıdaki 5 kimliğin her birine tıklayın:

   | Ad | Kimlik |
   |----|--------|
   | xdrip | com.TEAMID.xdripswift |
   | xDrip Notification Context Extension | com.TEAMID.xdripswift.xDripNotificationContextExtension |
   | xDrip Watch App | com.TEAMID.xdripswift.watchkitapp |
   | xDrip Watch Complication Extension | com.TEAMID.xdripswift.watchkitapp.xDripWatchComplication |
   | xDrip Widget Extension | com.TEAMID.xdripswift.xDripWidget |

5. Her birinde **App Groups** satırındaki **Configure**'a basın ve **Loop App Group**'u seçin.
6. Yalnızca **xdrip** kimliği için **Trio App Group**'u da seçin.
7. Sırayla **Continue → Save → Confirm** deyin. Bunu 5 kimliğin hepsi için yapın.
8. **Kontrol:** **xdrip** kimliğini tekrar açın. App Groups altında **iki grup** görünmeli: Loop App Group ve Trio App Group. Biri eksikse derleme 9. adımda şu hatayla durur: `Provisioning profile "match AppStore com.….xdripswift" doesn't match the entitlements file's value for the com.apple.security.application-groups entitlement`.

> Aşağıdaki "8. Sertifikaları oluşturun" bölümünü yaptıktan **sonra** App Group'ları değiştirirseniz, derlemeden önce **3. Create Certificates**'ı yeniden çalıştırın. Apple eski izin profilini geçersiz sayar ve bu iş akışı yenisini üretir.

## 7. App Store Connect'te uygulamayı oluşturun

Daha önce kendi hesabınızda xDrip4iOS derlediyseniz bu adımı atlayın.

1. [App Store Connect → Uygulamalar](https://appstoreconnect.apple.com/apps) sayfasında mavi **+** → **New App**'e basın.
2. Alanları şöyle doldurun:
   - Platform: **iOS**
   - Name: benzersiz herhangi bir ad, örneğin "xDrip Ayşe". Telefonda görünen ad bu değildir.
   - Dil: istediğiniz
   - Bundle ID: `com.TEAMID.xdripswift`
   - SKU: herhangi bir şey, örneğin `123`
   - User Access: **Full Access**
3. **Create**'e basın. Sonra açılan formu doldurmanıza gerek yok.

## 8. Sertifikaları oluşturun

Actions'ta soldan **3. Create Certificates**'ı seçip **Run workflow**'a basın ve yeşil tiki bekleyin.

## 9. Derleyin

1. Actions'ta soldan **4. Build xDrip4iOS**'u seçip **Run workflow**'a basın.
2. Derleme yaklaşık 20-30 dakika sürer.
3. Bittikten sonra uygulama birkaç dakika içinde App Store Connect'te ve **TestFlight**'ta görünür. TestFlight'ta kendinizi Internal Testing grubuna ekleyin. Loop'ta nasıl yaptıysanız aynısı.

Sık görülen hatalar:

- **"job was not acquired by Runner"**: GitHub'ın kapasite sorunudur. Bir saat sonra yeniden **Run workflow** deyin.
- **"application-groups entitlement" hatası**: 6. adımdaki 8. kontrolü yapın, eksik grubu ekleyin. Sonra **3. Create Certificates**'ı ve ardından **4. Build xDrip4iOS**'u yeniden çalıştırın.
- **"Create alive branch" adımında "At least 40 characters are required"**: Deponuzdaki derleme dosyası eskidir. Fork'unuzda **Sync fork → Update branch** deyin ve derlemeyi yeniden başlatın. Biz kurduysak bize haber verin.

## 10. Telefonda geçiş

1. Önce şu anda kullandığınız xDrip test sürümünü (bizim TestFlight'tan gelen) **silin**. Telefonda iki xDrip birlikte çalışmamalı.
2. TestFlight'tan **kendi derlediğiniz** xDrip'i yükleyin.
3. Bu yeni bir uygulamadır, eski ayarlar ve geçmiş gelmez. Sensörü test talimatındaki gibi yeniden ekleyin: Cihazlar → **+** → CGM → sensörünüz. Resmi uygulama açık ve bağlı olmalı.
4. **Doğrulama anahtarını ("Değerleri doğruladım — Loop ve paylaşımı aç") biz onay verene kadar açmayın.**
5. xDrip'te **Loop paylaşımını açın** (varsayılan olarak kapalıdır, açılmazsa Loop'a hiç veri gitmez):
   - Ayarlar → **Paylaşım ve Servisler** → **Loop/Trio Paylaşımı (OS-AID)**'na girin. Eski sürümlerde bu satırın adı **"OS-AID Paylaşımı"**dır.
   - **"Loop/Trio ile paylaş"** satırını **Loop/iAPS** yapın. Eski sürümlerde bu satır İngilizce **"Share with OS-AID"** olarak görünür. **Trio**'yu seçmeyin; Trio seçilirse veri Loop'a gitmez.
   - Ayarı açtığınız anda veri gönderilmez; ilk veri **bir sonraki okumayla**, 5–10 dakika içinde gider.
6. Loop'ta **Ayarlar → CGM**'de **xDrip4iOS** seçili olsun.

Doğrulama anahtarı açıldıktan sonraki ilk okumada (birkaç dakika içinde) Loop'ta değer görünmelidir. Anahtar açılmadan önceki geçmiş değerler Loop'a gönderilmez; bu bilerek böyle yapıldı.

## Güncellemeler

Biz yeni bir sürüm çıkardığımızda size haber vereceğiz. Güncellemek için:

1. GitHub'da kendi fork'unuzu açın.
2. **Sync fork** → **Update branch** deyin.
3. Actions'ta **4. Build xDrip4iOS**'u yeniden çalıştırın.

TestFlight sürümlerinin süresi 90 günde dolar. Ayın 1'inde otomatik derleme yapılır. Yine de 90 gün dolmadan en az bir kez elle derlemeniz güvenlidir.

## Takılırsanız

Hangi adımda takıldığınızı ve hata ekranının görüntüsünü bize gönderin. GitHub Actions hatalarında kırmızı çarpılı adıma tıklayıp log'un son satırlarının görüntüsünü almanız yeterli.
