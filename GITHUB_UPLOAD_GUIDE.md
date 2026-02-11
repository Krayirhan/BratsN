# 🚀 GitHub'a Yükleme Rehberi

Bu dosya, projenizi GitHub'a nasıl yükleyeceğinizi adım adım anlatır.

## 📋 Ön Hazırlık (Sadece Bir Kez)

### 1. GitHub Hesabı Oluşturun (Eğer yoksa)
- [github.com](https://github.com) adresine gidin
- "Sign up" ile hesap oluşturun
- Email'inizi doğrulayın

### 2. Git Kurulumu (Eğer yoksa)
Windows için:
```powershell
# Git indirilmiş mi kontrol edin
git --version

# Eğer yoksa: https://git-scm.com/download/win adresinden indirin
```

### 3. Git Konfigürasyonu
```powershell
# Terminal'de çalıştırın (isim ve email'inizi yazın)
git config --global user.name "Adınız Soyadınız"
git config --global user.email "email@example.com"

# Kontrol edin
git config --list
```

## 🌐 GitHub'da Yeni Repo Oluşturma

### Adım 1: GitHub'da Yeni Repository
1. GitHub'da giriş yapın
2. Sağ üstteki **"+"** → **"New repository"** tıklayın
3. Formu doldurun:
   - **Repository name**: `BratsN` (veya istediğiniz isim)
   - **Description**: "BraTS 2020 Brain Tumor Segmentation using 2D U-Net"
   - **Public** veya **Private** seçin
   - **✅ ÖNEMLI**: "Add a README file", ".gitignore", "license" seçmeyin (zaten var)
4. **"Create repository"** tıklayın

### Adım 2: Repository URL'sini Kopyalayın
Oluşturulan sayfada göreceğiniz URL'yi kopyalayın:
```
https://github.com/KULLANICI_ADINIZ/BratsN.git
```

## 💻 Terminal/PowerShell Komutları

### Yöntem 1: HTTPS ile (Önerilen - Kolay)

```powershell
# 1. Proje klasörüne gidin
cd d:\BratsN

# 2. Git repository başlatın
git init

# 3. Dosyaları staging area'ya ekleyin
git add .

# 4. İlk commit yapın
git commit -m "Initial commit: BraTS 2020 U-Net project with 86.91% Dice score"

# 5. Main branch oluşturun (eğer master ise)
git branch -M main

# 6. Remote repository ekleyin (URL'yi kendinize göre değiştirin)
git remote add origin https://github.com/KULLANICI_ADINIZ/BratsN.git

# 7. GitHub'a push edin
git push -u origin main
```

**İlk push'ta GitHub kullanıcı adı ve şifre/token isteyecek.**

### Yöntem 2: SSH ile (Gelişmiş)

SSH key kurulumu gerekir. [GitHub SSH Rehberi](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

## 🔑 GitHub Token Oluşturma (HTTPS için)

Eğer şifre çalışmazsa, Personal Access Token gerekir:

1. GitHub → Settings (sağ üst profil fotoğrafı)
2. Sol menüden **Developer settings**
3. **Personal access tokens** → **Tokens (classic)**
4. **Generate new token** → **Generate new token (classic)**
5. Ayarlar:
   - **Note**: "BratsN Project"
   - **Expiration**: 90 days (veya istediğiniz)
   - **Scopes**: ✅ `repo` (tüm kutucuklar)
6. **Generate token**
7. **Token'ı kopyalayın** (bir daha göremezsiniz!)

Push sırasında **şifre yerine bu token'ı kullanın**.

## 📤 Sonraki Güncellemeler (Değişiklikler Sonrası)

```powershell
# 1. Değişiklikleri kontrol edin
git status

# 2. Değişen dosyaları ekleyin
git add .
# veya sadece belirli dosyalar
git add README.md BraTS2020_Colab_Training.ipynb

# 3. Commit yapın (açıklayıcı mesaj yazın)
git commit -m "Update: Added data augmentation, improved to 90% Dice"

# 4. GitHub'a push edin
git push origin main
```

## 🌿 Branch Kullanımı (Opsiyonel)

Yeni özellikler denemek için:

```powershell
# Yeni branch oluştur ve geç
git checkout -b feature/data-augmentation

# Değişiklikler yap, commit et
git add .
git commit -m "Add data augmentation"

# GitHub'a push et
git push origin feature/data-augmentation

# GitHub'da Pull Request aç (web arayüzünde)
```

## 🔍 Yararlı Git Komutları

```powershell
# Mevcut durumu görüntüle
git status

# Commit geçmişini görüntüle
git log --oneline

# Remote repository'leri görüntüle
git remote -v

# Son commit'i geri al (dosyalar değişmez)
git reset --soft HEAD~1

# Değişiklikleri geri al (dikkatli kullanın!)
git checkout -- .

# Branch'leri listele
git branch -a

# Clone (başka bilgisayarda kullanmak için)
git clone https://github.com/KULLANICI_ADINIZ/BratsN.git
```

## 📊 Büyük Dosyalar (Model Checkpoints)

Checkpoint dosyaları çok büyükse (>100MB), Git LFS kullanın:

```powershell
# Git LFS kur
# https://git-lfs.github.com/

# Git LFS başlat
git lfs install

# .pth dosyalarını track et
git lfs track "*.pth"
git add .gitattributes

# Normal şekilde commit ve push et
git add checkpoints/best_model.pth
git commit -m "Add best model checkpoint"
git push origin main
```

**Alternatif**: Checkpoint'leri GitHub Releases'e ekleyin (web arayüzünde).

## 🎯 README'yi Güncelleme

1. `README.md` dosyasını düzenleyin
2. **YOUR_USERNAME** kısımlarını GitHub kullanıcı adınızla değiştirin
3. Colab badge URL'sini güncelleyin:
```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KULLANICI_ADINIZ/BratsN/blob/main/BraTS2020_Colab_Training.ipynb)
```

## 🐛 Sorun Giderme

### Problem: "git is not recognized"
**Çözüm**: Git'i yükleyin ve terminal'i yeniden başlatın.

### Problem: "Permission denied (publickey)"
**Çözüm**: HTTPS kullanın veya SSH key ekleyin.

### Problem: "Authentication failed"
**Çözüm**: Personal Access Token kullanın (şifre yerine).

### Problem: "Large files detected"
**Çözüm**: Git LFS kullanın veya .gitignore'a ekleyin.

### Problem: "Merge conflict"
**Çözüm**: 
```powershell
git pull origin main --rebase
# Conflict'leri manuel çözün
git add .
git rebase --continue
git push origin main
```

## 📱 GitHub Desktop (GUI Alternatifi)

Terminal kullanmak istemiyorsanız:

1. [GitHub Desktop](https://desktop.github.com/) indirin
2. Uygulamayı açın, GitHub hesabınızla giriş yapın
3. "Add" → "Add existing repository" → `d:\BratsN` seçin
4. Değişiklikleri görsel olarak commit ve push edin

## ✅ Kontrol Listesi

Upload öncesi kontrol edin:

- [ ] `.gitignore` dosyası var mı?
- [ ] Büyük dosyalar (.h5, .pth) ignore edilmiş mi?
- [ ] README.md'de YOUR_USERNAME değiştirilmiş mi?
- [ ] Commit mesajı açıklayıcı mı?
- [ ] License dosyası var mı?
- [ ] requirements.txt güncel mi?

## 🎉 Başarılı Upload Sonrası

1. GitHub repository sayfanızı ziyaret edin
2. README'nin doğru göründüğünü kontrol edin
3. "Open in Colab" butonunu test edin
4. Repository'yi Public yaptıysanız, arkadaşlarınızla paylaşın!

## 📚 Ek Kaynaklar

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Interactive Git Tutorial](https://learngitbranching.js.org/)

---

**Başarılar! 🚀**
