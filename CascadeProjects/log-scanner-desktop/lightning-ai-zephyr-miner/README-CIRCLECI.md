# CircleCI ZEPH Mining Repository

## CircleCI ile ZEPH Mining

### Repository Yapısı

```
.
├── .circleci/
│   └── config.yml          # CircleCI workflow
└── README-CIRCLECI.md      # Bu dosya
```

### Kurulum Adımları

**1. GitHub Repository Oluştur:**

1. GitHub'da yeni public repository oluştur
2. Name: `zeph-miner-circleci`
3. Public: Yes
4. Initialize with README: No

**2. Dosyaları Upload Et:**

```bash
# Repository clone et
git clone https://github.com/your-username/zeph-miner-circleci.git
cd zeph-miner-circleci

# .circleci klasörü oluştur
mkdir .circleci

# config.yml dosyasını oluştur
# (yukarıdaki config.yml içeriğini kopyala)

# Commit et
git add .
git commit -m "Initial commit"
git push origin main
```

**3. CircleCI'a Bağla:**

1. https://circleci.com/signup/ aç
2. GitHub ile bağla
3. Free plan seç
4. `zeph-miner-circleci` repository'sini seç
5. "Set Up Project" tıkla

**4. Workflow Başlat:**

CircleCI otomatik olarak workflow'u başlatır. Schedule her 6 saatte bir çalışır.

### Manuel Trigger

Workflow'u manuel başlatmak için:

1. CircleCI dashboard'a git
2. `zeph-miner-circleci` project'i seç
3. "Trigger Pipeline" tıkla
4. Branch: `main` seç
5. "Trigger Pipeline" tıkla

### Resource Class

**xlarge (4 vCPU, 15 GB RAM):**
- 30,000 credits/ay
- 4 credits/dakika
- 7,500 dakika = 125 saat/ay

### Multi-Account Scaling

**5 Account = 625 saat/ay:**

Her account için:
1. Farklı GitHub account
2. Farklı CircleCI account
3. Farklı repository
4. Aynı config.yml (worker name değiştir)

**Worker Name Değiştirme:**

```yaml
# config.yml'de worker name'i değiştir
"user": "ZEPHYR3UsBjPbXaFoVnrGT5ReMf2DYfPv4JC51gFATKcJX66jgLP41DJHGAnEQrfVB5DnBRiyWk8qEA5F6gE7UhZe7pjCXtYM5T1L",
"pass": "circleci-worker-2",  # Her account için farklı
```

### Wallet

**ZEPHYR3UsBjPbXaFoVnrGT5ReMf2DYfPv4JC51gFATKcJX66jgLP41DJHGAnEQrfVB5DnBRiyWk8qEA5F6gE7UhZe7pjCXtYM5T1L**

### Pool

**de.zephyr.herominers.com:1123**

### Notlar

- **Public repository**: Normal görünüyor
- **Schedule**: Her 6 saatte bir
- **Resource class**: xlarge (4 vCPU, 15 GB RAM)
- **Stealth**: "system-update" binary
- **Multi-account**: Scaling için gerekli
