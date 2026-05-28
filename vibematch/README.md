# VibeMatch — Deploy Rehberi

## 🚀 GitHub Pages ile Deploy (Önerilen)

### Adım 1 — GitHub'a yükle
1. [github.com/new](https://github.com/new) → repo adı: `vibematch` → **Public** → **Create repository**
2. Aşağıdaki komutları çalıştır (bilgisayarında Git kuruluysa):

```bash
cd vibematch-klasoru
git init
git add .
git commit -m "🚀 VibeMatch launch"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADIN/vibematch.git
git push -u origin main
```

### Adım 2 — GitHub Pages'i aç
1. Repo → **Settings** → **Pages**
2. Source: **GitHub Actions** seç
3. 2-3 dakika bekle → site `https://KULLANICI_ADIN.github.io/vibematch` adresinde!

### Adım 3 — Kendi domain'ini bağla (Netgly)
1. GitHub → Settings → Pages → **Custom domain**: `vibematch.com` yaz → Save
2. Netgly DNS paneline gir → **A Record** ekle:
   ```
   Type: A      Name: @     Value: 185.199.108.153
   Type: A      Name: @     Value: 185.199.109.153
   Type: A      Name: @     Value: 185.199.110.153
   Type: A      Name: @     Value: 185.199.111.153
   Type: CNAME  Name: www   Value: KULLANICI_ADIN.github.io
   ```
3. **Enforce HTTPS** kutusunu işaretle ✅

DNS yayılması 5-30 dakika sürebilir. Sonra `https://vibematch.com` hazır!

---

## ⚡ Cloudflare Pages ile Deploy (Alternatif — Daha Hızlı CDN)

1. [pages.cloudflare.com](https://pages.cloudflare.com) → Create a project → **Direct Upload**
2. Tüm dosyaları sürükle-bırak
3. Deploy et → `vibematch.pages.dev`
4. Custom domain: Settings → Custom Domains → `vibematch.com`
5. Netgly DNS → CNAME: `@ → vibematch.pages.dev`

---

## 🔑 Claude API Key — Zorunlu değil ama Önerilen

Vibe Finder (AI eşleştirme) için Anthropic API key gerekiyor:
1. [console.anthropic.com](https://console.anthropic.com) → API Keys → Create Key
2. Sitede "⚙️ Setup" butonuna tıkla → key'i yapıştır
3. Key sadece kullanıcının tarayıcısında saklanır, hiçbir yere gönderilmez

---

## 📁 Dosya Yapısı

```
vibematch/
├── index.html          ← Tüm site (tek dosya)
├── manifest.json       ← PWA desteği
├── robots.txt          ← SEO
├── sitemap.xml         ← SEO
├── CNAME               ← Custom domain (GitHub Pages)
├── _headers            ← Cloudflare güvenlik başlıkları
└── .github/
    └── workflows/
        └── deploy.yml  ← Otomatik deploy
```

---

## ✅ Kontrol Listesi

- [ ] GitHub repo oluşturuldu
- [ ] Dosyalar push edildi
- [ ] GitHub Pages aktif
- [ ] CNAME dosyasında doğru domain
- [ ] Netgly DNS A records eklendi
- [ ] HTTPS enforce edildi
- [ ] Admitad affiliate kodları aktif (`ad06224843`, `8cea1032eb`)
- [ ] Claude API key bağlandı

---

*VibeMatch v2 — 2026*
