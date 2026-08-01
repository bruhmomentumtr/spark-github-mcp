# spark-github-mcp

**Gemini Spark** ile **GitHub MCP (Model Context Protocol)** entegrasyonunun sıfırdan ve sorunsuz kurulumu için adım adım resmî rehber.

Bu rehber, herhangi bir takılma veya hata yaşamadan tek seferde Gemini ile GitHub hesabınızı bağlamanız için hazırlanmıştır.

---

## 📋 Ön Gereksinimler

- Aktif bir **GitHub** hesabı
- Gemini özel uygulama bağlama ekranı

---

## 🚀 Adım Adım Kurulum Rehberi

### Adım 1: Doğru Uzaktan MCP Sunucu Bağlantısını Girin
1. Gemini arayüzünde **Özel bağlı uygulama oluşturun** ekranını açın.
2. **Özel uygulama bağlantısı ekleyin** alanına aşağıdaki resmî GitHub Copilot MCP sunucu adresini yapıştırın:
   ```text
   https://api.githubcopilot.com/mcp/
   ```
   > ⚠️ **Uyarı:** `https://mcp.github.com/mcp` veya farklı bir rastgele adres girerseniz *"MCP sunucusuna ulaşılamadı. URL'yi kontrol edin."* hatası alırsınız.

---

### Adım 2: Yönlendirme URI (Redirect URI) Adresini Kopyalayın
1. Aynı ekranda alt kısımda bulunan **Gelişmiş Ayarlar** sekmesini genişletin.
2. **"Yönlendirme URI'sini kopyala"** butonuna tıklayarak bağlantı adresini panonuza kopyalayın.

---

### Adım 3: GitHub Üzerinde OAuth Uygulaması (OAuth App) Oluşturun
1. İnternet tarayıcınızda [GitHub Developer Settings](https://github.com/settings/developers) sayfasına gidin.
2. Sol menüden **OAuth Apps** sekmesini seçin ve **New OAuth App** butonuna tıklayın.
3. Form alanlarını şu şekilde doldurun:
   - **Application name:** `Gemini Spark MCP` *(veya istediğiniz bir isim)*
   - **Homepage URL:** `https://api.githubcopilot.com/mcp/`
   - **Authorization callback URL:** **(Kritik Adım)** 2. adımda Gemini'dan kopyaladığınız Yönlendirme URI adresini buraya yapıştırın.
4. **Register application** butonuna basarak uygulamayı kaydedin.

---

### Adım 4: Client ID ve Client Secret Bilgilerini Alın
1. Kayıttan sonra ekranda görünen **Client ID** değerini kopyalayın.
2. Gemini kurulum ekranındaki **"İstemci Kimliği"** kutusuna yapıştırın.
3. GitHub ekranına dönüp **Generate a new client secret** butonuna tıklayın.
4. Ekranda tek seferlik gösterilen **Client Secret** değerini kopyalayın.
5. Gemini kurulum ekranındaki **"İstemci gizli anahtarı"** kutusuna yapıştırın.

---

### Adım 5: Kurulumu Tamamlayın
1. Gemini kurulum ekranındaki **Sonraki** butonuna tıklayın.
2. Açılan GitHub yetkilendirme penceresinde **Authorize** *(Yetkilendir)* butonuna basarak erişim izni verin.
3. Entegrasyon başarıyla tamamlanacaktır!

---

## 🛠️ Sık Karşılaşılan Hatalar ve Çözümleri

### 1. *"MCP sunucusuna ulaşılamadı. URL'yi kontrol edin."*
- **Nedeni:** Yanlış sunucu adresi kullanımı.
- **Çözümü:** "Özel uygulama bağlantısı" alanına tam olarak `https://api.githubcopilot.com/mcp/` yazıldığından emin olun.

### 2. *"The redirect_uri is not associated with this application."*
- **Nedeni:** GitHub OAuth App'e yazılan *Authorization callback URL* ile Gemini'ın verdiği adresteki karakter uyuşmazlığı.
- **Çözümü:** Gemini'daki **"Yönlendirme URI'sini kopyala"** butonuna tekrar basıp GitHub OAuth App ayarlarınızdaki *Authorization callback URL* kutusunu güncelleyin ve kaydedin. Sonunda fazladan boşluk veya karakter olmamasına dikkat edin.

---

## ✨ Entegrasyon Sonrası Neler Yapılabilir?

Entegrasyon kurulduktan sonra yapay zeka asistanınız doğrudan şunları yapabilir:
- Özel (private) ve kamuya açık (public) depolarınızı tarama,
- Sıfırdan yeni depolar oluşturma,
- Kod incelemesi (Code Review), refactoring ve hata tespiti yapma,
- Issue ve Pull Request süreçlerini yönetme,
- Otomatik dokümantasyon ve `README.md` güncelleme.

---

## 🤝 Katkıda Bulunanlar

- **Kullanıcı:** Fatih KARTAL ([@bruhmomentumtr](https://github.com/bruhmomentumtr))
- **Asistan:** Gemini Spark 🤖
