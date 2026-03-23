# App Store Submission Guide

Bu rehber, bir iOS uygulamasını App Store'a submit etmek icin gereken tum adimlari icerir.

---

## Onkoşullar

- [x] Apple Developer hesabi ($99/yil)
- [x] Xcode'da code signing ayarlari (Team ID, Bundle ID)
- [x] En az bir TestFlight build'i yuklenmis olmali
- [x] App Store Connect'te uygulama kaydi olusturulmus olmali

---

## Adim 1: GitHub Pages Hazırlığı

App Store icin 3 sayfa gerekli:

### 1.1 Privacy Policy (Zorunlu)
- `docs/privacy-policy.html` — Veri toplama politikasi
- Veri toplamiyorsaniz bunu acikca belirtin
- URL: `https://<username>.github.io/<repo>/privacy-policy.html`

### 1.2 Support Page (Zorunlu)
- `docs/support.html` — SSS ve iletisim bilgileri
- Email ve/veya sosyal medya iletisim
- URL: `https://<username>.github.io/<repo>/support.html`

### 1.3 Landing Page (Opsiyonel)
- `docs/index.html` — Marketing sayfasi
- App Store linki, ozellikler, ekran goruntuleri

### 1.4 GitHub Pages Aktifleştirme
- Repo Settings → Pages → Source: `main` branch, `/docs` folder → Save
- Birkaç dakika icerisinde yayinlanir

---

## Adim 2: Simulator Screenshots

### 2.1 Zorunlu Boyutlar
| Cihaz | Boyut (px) | Gerekli |
|-------|-----------|---------|
| iPhone 6.5" | 1284 x 2778 | Evet |
| iPad 13" | 2048 x 2732 | Evet |

### 2.2 Screenshot Alma
```bash
# iPhone 17 Pro Max simulatorde screenshot
xcrun simctl io <DEVICE_ID> screenshot screenshot.png

# Boyut kontrol
sips -g pixelWidth -g pixelHeight screenshot.png

# iPhone boyutuna resize
sips -z 2778 1284 screenshot.png --out screenshot_iphone.png

# iPad boyutuna resize
sips -z 2732 2048 screenshot.png --out screenshot_ipad.png
```

### 2.3 Dikkat Edilecekler
- En az 2 screenshot (max 10) gerekli
- Onboarding, ana ekran ve onemli ozellikler gosterilmeli
- Eger uygulama kodunda gecici degisiklik yapildiysa (ornegin onboarding'i devre disi birakma), screenshot sonrasi geri alinmali

---

## Adim 3: App Store Connect — Version Page

URL: `https://appstoreconnect.apple.com/apps/<APP_ID>/distribution/ios/version/inflight`

### 3.1 Screenshots
- iPhone tab → "Choose File" → iPhone screenshot'larini yukle
- iPad tab → "Choose File" → iPad screenshot'larini yukle
- Yukledikten sonra "App Previews, Screenshots, and Localizations" dialog'unda OK'a bas

### 3.2 Metin Alanlari
| Alan | Aciklama | Ornek |
|------|----------|-------|
| **Promotional Text** | 170 karakter, dilediginiz zaman degistirebilirsiniz | "Discover the stories behind every building..." |
| **Description** | Detayli uygulama aciklamasi (4000 karakter) | Ozellikler, nasil calisir, vs. |
| **Keywords** | Virgülle ayrilmis (100 karakter) | "landmark,city guide,AI,travel" |
| **Support URL** | GitHub Pages support sayfasi | `https://xxx.github.io/repo/support.html` |
| **Marketing URL** | Landing page (opsiyonel) | `https://xxx.github.io/repo/` |
| **Copyright** | Telif hakki | "2026 App Name" |
| **Version** | Surum numarasi | "1.0" |

> **Not:** Promotional Text ve Description alanlari `contenteditable` div olarak render ediliyor. Form fill calismaz — JavaScript ile `textContent` set edilmeli.

### 3.3 Build Secimi
- Build section'da mevcut TestFlight build'lerinden birini sec
- Build numarasi ve version'un dogru oldugunu kontrol et

### 3.4 App Review Information
| Alan | Aciklama |
|------|----------|
| **Sign-in required** | Uygulama giris gerektiriyorsa isaretle |
| **Contact Info** | Ad, soyad, telefon, email |
| **Notes** | Review ekibine ozel notlar (test talimatlari) |

### 3.5 App Store Version Release
- **Automatically release** — Onaylandiktan sonra otomatik yayinla
- **Manually release** — Onaylandiktan sonra siz yayinlayin
- **Scheduled release** — Belirli bir tarihte yayinla

---

## Adim 4: App Store Connect — App Information

URL: `https://appstoreconnect.apple.com/apps/<APP_ID>/distribution/info`

| Alan | Aciklama |
|------|----------|
| **Subtitle** | 30 karakter — App Store'da ismin altinda gorulur |
| **Primary Category** | Ana kategori (Travel, Utilities, vs.) |
| **Secondary Category** | Ikincil kategori (opsiyonel) |
| **Content Rights** | Ucuncu parti icerik kullanip kullanmadiginiz |
| **Age Rating** | 7 adimli wizard — icerige gore yas sinifi belirlenir |

### 4.1 Age Rating Wizard
1. Features (unrestricted web access, gambling, vs.)
2. Mature Themes
3. Medical/Treatment Info
4. Sexuality
5. Violence
6. Chance-Based Activities
7. Additional Info

Tum sorulara "None/No" cevabi → **4+** yas sinifi

---

## Adim 5: Pricing and Availability

URL: `https://appstoreconnect.apple.com/apps/<APP_ID>/distribution/pricing`

| Alan | Aciklama |
|------|----------|
| **Base Price** | Fiyat secimi ($0 ucretsiz, $0.99 minimum ucretli) |
| **Countries** | Varsayilan: 175 ulke |
| **Mac Availability** | Mac'te kullanilabilir mi (opsiyonel) |
| **Vision Pro** | Vision Pro'da kullanilabilir mi (opsiyonel) |

---

## Adim 6: App Privacy

URL: `https://appstoreconnect.apple.com/apps/<APP_ID>/distribution/privacy`

### 6.1 Privacy Policy URL
- Edit → Privacy Policy URL'i gir → Save

### 6.2 Data Collection
- "Do you collect data?" → "No, we do not collect data" sec → Save
- Veri topluyorsaniz, hangi verileri topladiginizi belirtin

### 6.3 Publish
- "Publish" butonuna bas → Confirm dialog'da tekrar "Publish"
- Status: "Published by [Name]"

---

## Adim 7: Submit for Review

### 7.1 Pre-flight Check
Version sayfasinda "Add for Review" butonuna tikla. Eksik bir sey varsa hata mesaji gorulur:
- "You must upload a screenshot for 13-inch iPad displays"
- "Description is required"
- vs.

### 7.2 Add for Review
- Tum eksikler giderildikten sonra "Add for Review" → Draft submission olusturulur
- Status: **"Ready for Review"**

### 7.3 Submit
- Draft Submissions panel'inde "Submit for Review" butonuna bas
- Status: **"Waiting for Review"**
- Review suresi: genellikle 24-48 saat

---

## Adim 8: Sonrasi

### Olasi Durumlar
| Status | Anlami |
|--------|--------|
| **Waiting for Review** | Sirada bekliyor |
| **In Review** | Inceleniyor |
| **Approved** | Onaylandi — otomatik veya manuel yayinlanir |
| **Rejected** | Reddedildi — nedeni email ile bildirilir |

### Rejection Durumunda
1. Rejection nedenini oku (App Store Connect → Resolution Center)
2. Gereken degisiklikleri yap
3. Yeni build yukle (build number artir)
4. Tekrar submit et

---

## Hizli Referans: Archive & Upload

```bash
# 1. Build number artir (project.pbxproj'da CURRENT_PROJECT_VERSION)

# 2. Archive
xcodebuild -scheme <SCHEME> -sdk iphoneos -configuration Release \
  -archivePath ./build/App.xcarchive archive \
  CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO \
  DEVELOPMENT_TEAM=<TEAM_ID>

# 3. ExportOptions.plist olustur
cat > /tmp/ExportOptions.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store-connect</string>
    <key>destination</key>
    <string>upload</string>
    <key>teamID</key>
    <string><TEAM_ID></string>
    <key>signingStyle</key>
    <string>automatic</string>
</dict>
</plist>
EOF

# 4. Export & Upload
xcodebuild -exportArchive \
  -archivePath ./build/App.xcarchive \
  -exportPath ./build/export \
  -exportOptionsPlist /tmp/ExportOptions.plist \
  -allowProvisioningUpdates
```

---

## Checklist

```
[ ] GitHub Pages: privacy policy, support page
[ ] Screenshots: iPhone 6.5" + iPad 13"
[ ] Version Page: description, keywords, screenshots, build, contact info
[ ] App Information: subtitle, categories, age rating
[ ] Pricing: fiyat ve ulke secimi
[ ] App Privacy: privacy policy URL, data collection declaration, publish
[ ] Submit for Review
```
