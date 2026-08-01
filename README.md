# spark-github-mcp

Gemini Spark ile GitHub MCP (Model Context Protocol) entegrasyonu kurulum rehberi ve canlı test günlüğü.

## 🚀 Ne Yaptık?

Bu depoda, **Gemini Spark** kişisel yapay zeka asistanı ile **GitHub MCP Server** arasındaki canlı bağlantının adım adım nasıl kurulduğu belgelenmiştir.

### 1. Kurulum Adımları
1. **Uzaktan MCP Sunucu Adresi:**
   - Resmî GitHub Copilot MCP sunucusu adresi tanımlandı:
     `https://api.githubcopilot.com/mcp/`
2. **OAuth Uygulamasının Oluşturulması:**
   - GitHub Developer Settings üzerinden yeni bir **OAuth App** oluşturuldu.
   - Yönlendirme adresi (Redirect URI / Authorization callback URL) Gemini arayüzünden kopyalanarak GitHub OAuth ayarlarına tanımlandı.
3. **Kimlik Doğrulama:**
   - Oluşturulan **Client ID** ve **Client Secret** bilgileri Gemini özel bağlı uygulama arayüzüne girilerek OAuth yetkilendirmesi başarıyla tamamlandı.

---

## 🛠️ Neler Başardık?

Entegrasyon tamamlandıktan sonra Gemini Spark doğrudan GitHub API / MCP protokolü üzerinden:
- Kullanıcı profil bilgilerini doğruladı (`bruhmomentumtr`).
- Mevcut kamuya açık (public) ve özel (private) depoları taradı.
- Bu **`spark-github-mcp`** deposunu tamamen otonom olarak sıfırdan oluşturdu ve bu `README.md` dokümanını depoya commit etti.

---

## 🤝 Katkıda Bulunanlar

- **Kullanıcı:** Fatih KARTAL ([@bruhmomentumtr](https://github.com/bruhmomentumtr))
- **Asistan:** Gemini Spark 🤖
