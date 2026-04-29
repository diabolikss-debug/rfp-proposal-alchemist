# GitHub'a Yükleme ve Kullanım Rehberi

Bu dosya, skill'i GitHub'da host etmek ve Claude'da kullanmak için adım adım talimatları içerir.

## 1. GitHub Repository Oluşturma

### Web arayüzünden

1. github.com'a giriş yap
2. Sağ üstteki `+` ikonuna tıkla, `New repository` seç
3. Bilgileri doldur:
   - **Repository name:** `rfp-proposal-alchemist`
   - **Description:** "Claude skill for turning RFPs and tender documents into professional integrator proposals"
   - **Visibility:** Public (genel kullanım) veya Private (sadece sen)
   - **Initialize:** Hiçbir kutuyu işaretleme (README, .gitignore, license zaten elimizde)
4. `Create repository` tıkla

### Komut satırından (alternatif)

GitHub CLI kuruluysa:
```bash
gh repo create rfp-proposal-alchemist --public --description "Claude skill for RFP responses"
```

## 2. Yerel Klasörü GitHub'a Push Etme

Skill klasörünün olduğu yerde terminal aç:

```bash
cd /path/to/rfp-proposal-alchemist

# Git başlat
git init

# Tüm dosyaları ekle
git add .

# İlk commit
git commit -m "Initial release: v1.0.0"

# Ana branch'i main olarak ayarla
git branch -M main

# Remote ekle (kendi kullanıcı adını yaz)
git remote add origin https://github.com/[KULLANICI-ADIN]/rfp-proposal-alchemist.git

# Push
git push -u origin main
```

İlk push'ta GitHub kullanıcı adı ve Personal Access Token (parola değil) sorulacak. Token oluşturma:
- github.com → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token
- Yetki olarak `repo` tam yetki yeterli
- Tokeni güvenli bir yere kaydet, bir daha gösterilmez

## 3. Repository Ayarları

### Topics ekle (keşfedilebilirlik için)

Repository ana sayfasında `About` bölümünden `⚙️` tıkla, Topics ekle:

- `claude`
- `claude-skill`
- `anthropic`
- `rfp`
- `proposal`
- `tender`
- `procurement`
- `system-integrator`
- `turkish`

### Release oluştur

İlk release'i çıkar:
1. Repository ana sayfasında sağdan `Releases` → `Create a new release`
2. Tag: `v1.0.0`
3. Title: `v1.0.0 - Initial release`
4. Description: CHANGELOG.md'deki ilgili bölümü kopyala
5. `Publish release` tıkla

## 4. Claude'da Kullanma

### Yöntem A: Claude.ai'a yükleme

1. Skill klasörünü bir `.zip` dosyasına sıkıştır:
   ```bash
   cd /path/to/parent-of-skill
   zip -r rfp-proposal-alchemist.zip rfp-proposal-alchemist/ -x "*.git*"
   ```
   
2. Claude.ai → Settings → Capabilities → Skills → Upload

3. ZIP dosyasını yükle

### Yöntem B: Claude Code'da kullanma

1. Skill'i klonla:
   ```bash
   git clone https://github.com/[KULLANICI-ADIN]/rfp-proposal-alchemist.git
   ```

2. Skills klasörüne kopyala (genelde `~/.claude/skills/` veya proje bazlı `.claude/skills/`):
   ```bash
   cp -r rfp-proposal-alchemist ~/.claude/skills/
   ```

3. Claude Code başlat. Skill otomatik tanınır.

## 5. Güncelleme Akışı

Skill'de değişiklik yapınca:

```bash
cd rfp-proposal-alchemist

# Değişiklikleri gör
git status

# Stage et
git add .

# Commit (anlamlı mesaj)
git commit -m "Add new vendor: [vendor name] storage family"

# Push
git push

# CHANGELOG.md güncellendi mi kontrol et
# Yeni release çıkarmaya değer mi karar ver
```

Sürüm numarası kuralı (semantik versiyonlama):
- **Major (X.0.0):** Geri uyumlu olmayan büyük değişiklikler
- **Minor (1.X.0):** Yeni özellik, geri uyumlu
- **Patch (1.0.X):** Hata düzeltme, küçük iyileştirme

## 6. Repository'yi Profesyonel Tutma

### Issues template'i

`.github/ISSUE_TEMPLATE/bug_report.md` ve `feature_request.md` ekleyebilirsin. (V2'de eklenebilir.)

### Pull request template

`.github/pull_request_template.md` ekleyebilirsin.

### Branch protection

Settings → Branches → Add branch protection rule:
- Branch: `main`
- Require pull request before merging
- Require approvals (1)

(Sadece sen çalışıyorsan bu adımı atla.)

## 7. Topluluk Görünürlüğü (opsiyonel)

Skill'i tanıtmak istersen:

- **r/ClaudeAI** subreddit'inde paylaş
- **Anthropic Discord** community-skills kanalında paylaş
- **LinkedIn** profilinde teknik iş post'u olarak paylaş - Türkiye'deki entegratör topluluğu için değerli
- **Diabolikss** marka üzerinden tanıtım yapma (bu profesyonel/iş tarafı, kişisel branding'inle ayrı tut)

## 8. Sorun Giderme

**Push reddediliyor (403):** Personal Access Token süresi dolmuş veya yetki eksik. Yeni token oluştur, `git remote set-url origin https://[KULLANICI]:[TOKEN]@github.com/[KULLANICI]/rfp-proposal-alchemist.git`

**Skill Claude'da tanınmıyor:** SKILL.md'nin frontmatter'ı doğru mu? `name` ve `description` alanları var mı? YAML syntax hatası var mı?

**Reference dosyalar yüklenmiyor:** SKILL.md'de `references/dosya.md` referansı yolu doğru mu? Klasör yapısı bozulmuş olabilir.
