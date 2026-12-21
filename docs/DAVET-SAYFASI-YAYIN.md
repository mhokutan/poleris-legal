# Davet sayfası (get/) A1-A3: ne değişti, nasıl yayınlanır, nasıl geri alınır

Dal: `claude/davet-sayfasi-a1-a3`. Taban: `main` @ `5c6cd52`. Sadece `get/index.html` ve bu belge değişti.
Bu dal `main`'e birleşene kadar canlı siteyi (GitHub Pages, `main`) ETKİLEMEZ.

Kaynak: `docs/ceo/DAVET-DENETIMI-2026-12-21.md` (chartly, dal `ceo/davet-denetimi`), "Fixable today" A1, A2, A3 ve
"Second reviewer > Review of the proposed fixes".

## Ne değişti

Sayfa bağlantıdaki parametreye göre beş durumdan birini seçer:

| Bağlantı | Telefonda (iPhone / Android) | Bilgisayarda |
|---|---|---|
| `?circle=<10 hex>` (Niyet Çemberi daveti) | Kod, "48 saat geçerli. Tek kişi için. Hesap gerekir.", iki ayrı yol: "Poleris sende var mı? Uygulamada aç" (aç düğmesi) ve "Yeni misin? Önce kodu kopyala, sonra kur" (1. kopyala, 2. mağaza düğmeleri, 3-4. uygulamadaki yol). Mağazaya otomatik gitmez. | Aynısı + QR |
| `?ref=<kullanıcı adı>&ct=invite` (arkadaş daveti) | YENİ: mağazaya otomatik gitmez. "@x seni davet etti", kullanıcı adı, "Uygulamada aç" (`poleris://friends/hub?ref=<ad>`), "Kullanıcı adını kopyala", mağaza düğmeleri, Profil > Arkadaşlar > "Seni kim davet etti?" adımları. | Aynısı + QR |
| `?ct=share_<tür>` (paylaşım kartları), `ct=invite`/`ct=circle` ama geçersiz/eksik ref ya da kod, geçersiz `circle` | YENİ: mağazaya otomatik gitmez. Kısa tanıtım, "Uygulamada aç" (`poleris://`) ve mağaza düğmeleri. Geçersiz `circle` ise uygulamanın kendi hata cümlesi gösterilir ("Bu kod doğru görünmüyor..."). | Aynısı + QR |
| Parametresiz ya da başka `ct` (`bio_tiktok`, `pin_03` ...) | Eskisi gibi: App Store / Play'e otomatik yönlendirme (kaynak etiketi korunur). | Eskisi gibi: düz sayfa ve mağaza düğmeleri |

Ayrıntılar:

- A1, arkadaş daveti: `ref`, uygulamadaki kuralla aynı doğrulanır (`poleris/src/lib/friends/invite.ts` `parseInviteRef` +
  `friends-api.ts` `HANDLE_PATTERN`): baştaki `@` atılır, boşluk kırpılır, küçük harfe çevrilir, `^[a-z0-9_]{3,20}$`
  olmalıdır. Geçmezse ad hiç gösterilmez (genel sayfa). Tüm değerler `textContent` ile yazılır; `innerHTML` yok.
  Android: `intent://friends/hub?ref=<ad>#Intent;scheme=poleris;package=com.miapera.poleris;S.browser_fallback_url=<Play>;end`.
  Uygulama `ref`'i her açılış URL'sinden okur (`src/app/_layout.tsx` `captureInviteRefFromUrl`) ve Arkadaşlar ekranında
  "Invited by @x" + "Add @x" gösterir (`components/friends/invite-panel.tsx`).
- Paylaşım kartı kararı: otomatik yönlendirme kaldırıldı. Kartı alan kişinin uygulaması zaten varsa mağaza sayfası işe
  yaramaz (sorun tam olarak buydu: "mağaza, Aç, hiçbir şey"); sayfa iki seçeneği yan yana sunar, yeni kişi için bir dokunuş
  fazladır ama kayıp yoktur. Kart linki kimseyi tanımlamaz, sadece `ct` mağaza referansına gider (eskisi gibi).
- Parametresiz linkler: denetim bunlara itiraz etmiyor (bio/pin gibi pazarlama linkleri, amaç mağaza). Otomatik
  yönlendirme korundu.
- A2: çember sayfasında "48 saat geçerli. Tek kişi için." (`cember210.sheet.sub`) ve "Niyet Çemberi için hesap gerekir"
  (`cember210.out.title`). "Uygulaman var mı? Aç" ile "Yeni misin? Önce kodu kopyala, sonra kur" ayrı bloklar; mağaza
  düğmeleri yalnız ikinci blokta ve kopyala düğmesinden sonra.
- A3: 9 dil (en, tr, fr, es, pt, de, it, ja, ko). Dil `navigator.languages` sırasıyla ilk iki harften seçilir
  (`pt-BR` -> `pt`, bilinmeyen -> `en`). Uygulamaya ait etiketler i18n dosyalarından BİREBİR kopyalandı
  (dal `claude/poleris-2.10-ui` @ `6b9c12cd`, `claude/poleris-2.10.1` ile aynı): `tabs.profile`, `profile.friends.title`,
  `cember210.title`, `.code.label`, `.code.submit`, `.invited.title`, `.invited.join`, `.sheet.sub`, `.out.title`,
  `.code.invalid`, `invite.invitedBy.title`, `.invitedBy.submit`, `invite.pending.title`, `friends.search.title`.
  Uygulamada bu metinler değişirse sayfadaki `A` tablosu da güncellenmeli.
- Sabit Open Graph / Twitter etiketleri: başlık "You’re invited to Poleris", açıklama sabit, `og:url` parametresiz.
  Kod ya da kullanıcı adı önizlemede ASLA yer almaz. Repoda görsel olmadığı için `og:image` yok.
- Masaüstü QR: dış betik olmadan sayfanın içinde üretilir (bayt kipi, hata düzeltme M, sürüm 1-6, SVG). Yalnız
  doğrulanmış değerlerden kurulan sabit URL'yi kodlar. Testte `jsQR` ile çözüldü (aşağıda).
- iPad (iPadOS Safari masaüstü kipi, "Macintosh" + dokunmatik) artık iOS sayılır.
- Bilerek eklenmedi: Smart App Banner (yeni kullanıcıya kodu kopyalamadan "GET" ile mağazaya giden bir yol daha açar),
  `.well-known` dosyaları (ayrı karar), çerez, izleme, dış betik.

## Uygulamanın desteklemediği / bilinmesi gerekenler

- `poleris://friends/hub?ref=<ad>`: rota var (`src/app/friends/hub.tsx`), `ref` her URL'den okunur. Ama uygulama
  yalnız İLK `ref`'i saklar (`captureInviteRefFromUrl`: zaten bir ref varsa yenisini yok sayar). Cihazda gerçek test yapılmadı.
- "Seni kim davet etti?" kutusu yalnız hesap açıldıktan sonraki 14 gün içinde ve daha önce kapatılmadıysa görünür
  (`shouldShowInvitedByPrompt`). Sayfa bunu söyler ve sonrası için "Arkadaş ekle" bölümünü gösterir.
- Mağazadan kurulumda kod da ref de taşınmaz (pano / Install Referrer okuma yok). Bu yüzden "önce kopyala" adımı var.
- iPhone'da uygulama yoksa "Poleris'te aç" Safari'de "adres geçersiz" uyarısı verir; sayfa "Hiçbir şey olmazsa Poleris bu
  telefonda henüz kurulu değildir" der. Universal Links gelene kadar bu kalır.
- Instagram/Facebook/TikTok içi tarayıcılarda özel şema düğmesi çalışmayabilir; görünür kod + kopyala düğmesi yedektir.

## Test

Playwright (Chromium), `file://` üzerinden, `https://` istekleri yakalanarak. iPhone ve Android UA, yerel ayarlar
tr, fr, ja, pt-BR, de, ko, it, nl. 39 kontrol, hepsi geçti: geçerli/geçersiz circle, geçerli/geçersiz ref (`<script>`,
kısa, uzun), sadece `ct=share_*`, parametresiz (iPhone -> App Store, Android -> Play), `ct=bio_tiktok` / `pin_03`
yönlendirmesi, iPad, masaüstünde yönlendirme yok, QR çözümü (circle, 20 karakter ref, share), kopyala geri bildirimi,
yatay kaydırma yok, sayfa hatası yok.

## Yayınlama

GitHub Pages `main` dalından yayınlar. Yayın = `main`'i bu dalın commit'ine ileri sarmak (fast-forward). Zorla itme yok.

```bash
git clone https://github.com/mhokutan/poleris-legal.git && cd poleris-legal   # ya da mevcut kopyada:
git fetch origin main claude/davet-sayfasi-a1-a3
git checkout main
git merge --ff-only origin/main
git merge --ff-only origin/claude/davet-sayfasi-a1-a3   # main hâlâ 5c6cd52 ise ileri sarar; değilse durur
git push origin main
```

`--ff-only` durursa (`main` bu arada ilerlediyse): `git rebase origin/main` ile dalı güncelleyip tekrar deneyin ya da
normal bir birleştirme yapın; asla `--force` kullanmayın.

GitHub Pages dağıtımı genelde 1-3 dakika sürer (repo > Actions > "pages build and deployment").

Doğrulama:

```bash
U=https://mhokutan.github.io/poleris-legal/get/
curl -sI "$U" | head -5                                   # HTTP/2 200
curl -s "$U" | grep -c 'og:title'                         # 1
curl -s "$U" | grep -o "friends/hub?ref=" | head -1       # friends/hub?ref=  (yeni sürüm)
curl -s "$U" | grep -o "cember210.sheet.sub\|48 saat geçerli" | head -1
curl -s "$U?circle=a1b2c3d4e5&ct=circle" | grep -c a1b2c3d4e5   # 0: kod HTML'de yok, yalnız betikle yazılır
```

Önbellek yüzünden eski sayfa gelirse `?v=2` gibi bir ek parametre ile tekrar deneyin (sayfa bilinmeyen parametreleri yok sayar;
parametresiz kabul edilir). Sonra gerçek telefonda: yeni bir çember daveti ve bir "Arkadaşını davet et" linki açın,
iPhone + Android, uygulama yüklü ve yüklü değilken.

## Geri alma

Zorla itme yok; geri alma her zaman yeni bir commit'tir.

Yalnız bu değişikliği geri almak (ileri sarma ile geldiyse `main` üzerinde bu dalın commit'i durur):

```bash
git fetch origin main && git checkout main && git merge --ff-only origin/main
git log --oneline -5                      # bu dalın commit'ini bulun: "get: davet sayfasi A1-A3 ..."
git revert --no-edit <commit>
git push origin main
```

`main`'i içerik olarak 5c6cd52'ye döndürmek (araya başka commit'ler girdiyse hepsini birlikte geri alır), yine geçmişi
yeniden yazmadan:

```bash
git fetch origin main && git checkout main && git merge --ff-only origin/main
git revert --no-edit 5c6cd52..HEAD
git push origin main
```

Pages 1-3 dakika içinde eski sayfayı yayınlar; yukarıdaki `curl` komutlarıyla `friends/hub?ref=` metninin kaybolduğunu
kontrol edin.
