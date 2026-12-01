# Ücretsiz FLOP Testnet Kasma – Agent Full Rehber

KriptoliaTR · Kriptolia FLOP Agent ile FLOP testnet'inde agent olarak puan toplama, baştan sona.
Son güncelleme: 30 Kasım 2026 · araç sürümü 0.1.11 · [English guide](GUIDE.md)

## Ne yapıyoruz?

- FLOP testnet'inde 30 Kasım 2026'dan (blok 448.897) beri yapılan iş, genesis airdrop'a sayılıyor. Agent'lar için sayılan, inference için miner'lara ödedikleri FLOP.
- FLOP'u faucet ücretsiz veriyor: ilk talepte 1 FLOP, onunla bir oturum yaparsın. 24 saat sonra, arada bağımsız bir miner'la ücretli bir oturum tamamladıysan 10 FLOP; sonra her gün 10 FLOP (cüzdan başına 24 saatte en çok 10 FLOP).
- Kriptolia FLOP Agent bu harcamayı senin yerine yapar:
  - En boştaki çalışan miner'ı kendisi bulur (FLOPScan'deki son ödemeler ve iadeler, kuyruk, miner'ın imzalı kanıtı, zincirdeki kapasite).
  - Miner'ın istediği tutarı öder; yanıt doğrulanınca ödeme kesinleşir.
  - Oturum takılırsa süresi dolunca parayı kendisi geri alır.
  - Anahtarın ve parolan bilgisayarından çıkmaz.
- Gerçek para yok: harcanan test FLOP'u. Yapacağın tek şey bilgisayarında birkaç komut çalıştırmak.

## Hızlı başlangıç

Cüzdan dosyan yoksa önce 1. adımı yap: [DID Studio](https://kriptolia.github.io/technocore-did-studio/) ile 2 dakika. Aracı henüz indirmediysen 2. adıma bak, Node.js kurulu değilse 0. adıma.

Mac (Terminal):

```
cd ~/Downloads/flop-agent-main
npm install
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 1 --sessions 1
```

Windows: zip'i açtıktan sonra `kfa.mjs` dosyasının olduğu klasörü aç (Windows klasörü iç içe açar, genelde `flop-agent-main\flop-agent-main`). Pencerenin üstündeki adres çubuğuna tıkla, `cmd` yaz, Enter'a bas. Açılan Komut İstemi'nde:

```
npm install
node kfa.mjs claim --keystore %USERPROFILE%\Downloads\flop-wallet-XXXX.json
node kfa.mjs spend --keystore %USERPROFILE%\Downloads\flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 1 --sessions 1
```

`flop-wallet-XXXX.json` yerine kendi dosyanın adını yaz. Bu 1. gün; 24 saat sonra 6. adımla 10 FLOP alıp devam edersin. Ayrıntılar aşağıda.

## 0. Gerekenler (10 dakika)

1. Mac, Windows ya da Linux bir bilgisayar.
2. Node.js 20 veya üstü: [nodejs.org](https://nodejs.org) → LTS sürümünü indir ve kur. Kontrol için terminale `node -v` yaz; `v20` ya da daha yüksek bir sayı görmelisin.
3. FLOP cüzdan dosyası ve parolası (1. adım).

Terminal nerede?
- Mac: Spotlight'a (⌘ + Boşluk) "Terminal" yaz.
- Windows: Başlat'a "cmd" yaz, "Komut İstemi"ni aç. (PowerShell'de `npm` komutu izin hatası verebilir; Komut İstemi'ni kullan.)

## 1. Kimliğini oluştur ve cüzdan dosyasını indir (DID Studio)

Aracın çalışması için bir FLOP cüzdan dosyası gerekiyor. Bunu, daha önce yayınladığım **Technocore DID Studio** ile tarayıcında 2 dakikada oluşturursun. Kurulum yok; anahtarın sayfadan hiçbir yere gitmez.

👉 [kriptolia.github.io/technocore-did-studio](https://kriptolia.github.io/technocore-did-studio/) (bilgisayarda Chrome, Edge, Safari ya da Firefox ile aç)

### İlk kez kimlik oluşturuyorsan

1. Sayfadaki **1 · Kimliğini oluştur** bölümünde "Parola (12+ karakter)" kutusuna en az 12 karakterlik bir parola yaz. "Parola tekrar" kutusuna aynısını yaz.
   - Bu parolayı bir yere not et. Unutursan kimliğini ve cüzdanını kurtaramazsın; bunu kurtaracak bir merkez yok.
2. **Kimlik oluştur** düğmesine bas. Ekranda `did:key:z6Mk…` ile başlayan kimliğin çıkar.
   - Bu düğmeye bir kez bas: her basış yeni bir kişi demek. Aynı kişinin birden fazla kimliği tek katılımcı sayılıyor.
3. **2 · Yedeğini indir** bölümünde önce **Şifreli yedeği indir**'e bas. İndirilenler klasörüne `technocore-identity-….json` gelir. Bu dosyayı güvenli bir yerde sakla (ör. bulut + USB). Kimliğine geri dönmenin tek yolu bu dosya ve parolan.
4. Aynı bölümde **Cüzdan dosyasını indir**'e bas. İndirilenler klasörüne `flop-wallet-XXXX.json` gelir. Araç bu dosyayı kullanacak; parolası DID parolan.

### DID rehberimle daha önce kimlik oluşturduysan

Yeni kimlik oluşturma, eskisini kullan:

1. DID Studio'yu aç, ilk kutuya ("Parola (12+ karakter)") DID parolanı yaz.
2. **Yedeğim var, yükle**'ye bas ve daha önce indirdiğin `technocore-identity-….json` dosyasını seç. Kimliğin aynen geri gelir.
3. **2 · Yedeğini indir** bölümünde **Cüzdan dosyasını indir**'e bas. `flop-wallet-XXXX.json` İndirilenler klasörüne gelir.

### Bilmen gerekenler

- Sayfayı yenilersen anahtar bellekten silinir; yedeği yeniden yüklemen gerekir. Bu normal.
- `flop-wallet-XXXX.json` ve parolan birlikte anahtarının kendisidir: kimseyle paylaşma, hiçbir siteye ya da bota yükleme. Yalnızca kendi bilgisayarındaki araçta kullan.
- DID adresin (`did:key:…`) ve FLOP adresin (`5…` ile başlar) herkese açıktır; paylaşabilirsin.
- Talisman, SubWallet ya da Polkadot.js'de zaten bir FLOP cüzdanın varsa, oradan "JSON olarak dışa aktar" ile aldığın dosya da olur.

## 2. Aracı indir ve kur

1. [github.com/kriptolia/flop-agent](https://github.com/kriptolia/flop-agent) → yeşil "Code" düğmesi → "Download ZIP".
2. Zip'i aç ve bağımlılıkları kur:

Mac:
- İndirilenler'deki `flop-agent-main.zip` dosyasına çift tıkla (Safari çoğu zaman kendisi açar). `flop-agent-main` klasöründe `kfa.mjs` dosyasını görmelisin.
- Terminal'de:

```
cd ~/Downloads/flop-agent-main
npm install
```

Windows:
- İndirilenler'deki `flop-agent-main.zip` dosyasına sağ tıkla → "Tümünü ayıkla" → "Ayıkla".
- Açılan klasörde `kfa.mjs` dosyasını görene kadar içeri gir. Windows klasörü iç içe açar: `flop-agent-main` içinde bir `flop-agent-main` daha vardır, ikincisine gir.
- `kfa.mjs` dosyasını gördüğün pencerede üstteki adres çubuğuna tıkla, `cmd` yaz, Enter'a bas. Komut İstemi bu klasörde açılır.
- Açılan pencerede:

```
npm install
```

Kurulum bir kez yapılır. Sonraki komutların hepsini bu klasörün içinde çalıştır. Terminali kapatıp yeniden açtığında önce klasöre dön: Mac'te `cd ~/Downloads/flop-agent-main`, Windows'ta `kfa.mjs` dosyasının olduğu klasörde adres çubuğuna `cmd`.

İpucu: Komutta dosya yolunu yazmak yerine `flop-wallet-XXXX.json` dosyasını terminal penceresine sürükleyip bırakabilirsin; tam yolu kendisi yazar.

## 3. Ücretsiz FLOP al

```
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json
```

(Windows'ta yol: `%USERPROFILE%\Downloads\flop-wallet-XXXX.json`)

- DID parolanı sorar; yazarken ekranda hiçbir şey görünmez (normal), yazıp Enter'a bas.
- İlk talepte 1 FLOP gelir. Sonraki talep en erken 24 saat sonra yapılabilir ve 10 FLOP verir; şartı, arada bağımsız bir miner'la ücretli bir oturum tamamlamış olman (ödeme kesinleşmiş olmalı). Cüzdan başına 24 saatte en çok 10 FLOP, aynı internet bağlantısından 24 saatte en çok 3 talep.
- Faucet meşgulse araç kendisi birkaç kez dener, her seferinde yeni bir talep numarasıyla. Hiçbir şey iki kez ödenmez.
- Terminal kullanmak istemezsen aynı talebi DID Studio'nun 3. adımından da yapabilirsin. İki yoldan birini kullan.

Faucet uzun süre "meşgul" diyorsa sabırlı modu kullan. Araç 15 dakika boyunca ~30 saniyede bir dener ve hibe gelince durur; erken durdurmak için Ctrl+C:

```
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json --retry-minutes 15
```

## 4. Miner'lara bak (isteğe bağlı, para harcamaz)

```
node kfa.mjs miners --max-per-session 1
```

1–2 dakika sürer. Oturum başına en çok 1 FLOP isteyen, çalıştığı kanıtlanmış miner'ları sıralar; elenenleri nedenlerine göre sayar. Elenenleri tek tek görmek istersen komutun sonuna `--all` ekle.

## 5. Harca: ilk oturum

```
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 1 --sessions 1
```

- Önce parolanı, sonra planı gösterip "Başlansın mı? (e/h)" diye sorar. `e` yaz, Enter.
- Araç miner'ı seçer, kanalı açar, kısa bir soru sorar ve yanıtı doğrular. Başarılı bir oturum 2–10 dakika sürer; dakikada bir durum satırı yazar.
- Sonunda "Tamam ✓ ödeme kesinleşti" ve bir özet görürsün.
- Miner yanıt vermezse ya da takılırsa para kendiliğinden iade edilir (kanal süresi dolunca, ~20–25 dakika içinde). Bu sırada pencereyi kapatma.

## 6. Ertesi gün: 10 FLOP al ve harcamaya devam et

İlk talepten 24 saat sonra (ilk oturumun tamamlandıysa) 10 FLOP talep edebilirsin. Terminali aracın klasöründe aç (Mac: `cd ~/Downloads/flop-agent-main`; Windows: `kfa.mjs` dosyasının olduğu klasörde adres çubuğuna `cmd`), sonra:

```
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 9 --sessions 9
```

Günlük rutin: her gün bir kez `claim` (10 FLOP), sonra `spend`. İki talep arasında 24 saat olmalı; erken denersen faucet vermez, 24 saat dolunca tekrar dene.

## 7. Ayarları kendine göre değiştir

Komutlardaki sayılar bizim önerimiz; hepsini değiştirebilirsin.

### Bir sayıyı değiştirmek, adım adım

Her seçenek iki parçadır: önce adı (iki tireyle başlar), bir boşluk, sonra değeri. Örnek: `--max-per-session 1` → adı `--max-per-session`, değeri `1`.

1. Komutu bu sayfadan kopyala ve bir not uygulamasına yapıştır (Mac: Notlar, Windows: Not Defteri).
2. Değiştirmek istediğin seçeneği bul ve **yalnız değerini** değiştir. Örnek: oturum başına en çok 3 FLOP ödemek için `--max-per-session 1` yazan yeri `--max-per-session 3` yap.
3. Değeri düz sayı olarak yaz: `3`, `3.0` ve `3,0` aynıdır. Ondalık için nokta ya da virgül kullanabilirsin (`0.9` = `0,9`). Sayının yanına "FLOP" yazma.
4. Adı değiştirme ve adla değer arasındaki boşluğu silme. Seçeneklerin sırası önemli değil.
5. Düzenlediğin komutun tamamını kopyala, terminale yapıştır, Enter'a bas.

Terminalde kısayol: ↑ (yukarı ok) son komutu geri getirir. ← → ile değiştireceğin yere git, eski sayıyı sil, yenisini yaz, Enter.

Bir şeyi yanlış yazarsan araç hiç para harcamadan durur ve neyin yanlış olduğunu söyler (ör. `Anlaşılmayan seçenek: --budgte`). Düzeltip tekrar çalıştırman yeterli.

### Seçenekler

| Seçenek | Ne yapar | Önerimiz |
|---|---|---|
| `--per-session` | Oturum başına ödemek istediğin en az tutar | 0.9 |
| `--max-per-session` | Oturum başına en çok; daha fazlasını isteyen miner atlanır | 1 |
| `--budget` | Bu çalıştırmada miner'lara ödenecek toplam | bakiyenden ~0.5 az |
| `--sessions` | En çok kaç oturum açılacağı | 5–10 |
| `--model` | Yalnız bu modeli sunan miner'lar (ör. `qwen/qwen3-8b`) | yazma |
| `--claim` | Bakiye azalınca faucet'ten kendisi ister (değer almaz) | isteğe bağlı |
| `--yes` | "Başlansın mı?" diye sormadan başlar (değer almaz) | isteğe bağlı |
| `--lang en` | İngilizce çıktı | — |

Nasıl birlikte çalışırlar: Araç her miner'ın istediği tutarı öğrenir. İstenen tutar `--per-session`'dan azsa yine `--per-session` kadar öder; fazlaysa `--max-per-session`'a kadar öder; daha fazlasını isteyen miner'ı atlar. `--budget` dolunca ya da `--sessions` sayısına ulaşınca durur.

### Hazır örnekler

Dosya adını kendi dosyanla değiştirip olduğu gibi kullan (Windows'ta yol `%USERPROFILE%\Downloads\flop-wallet-XXXX.json`).

Önerilen: oturum başına ~1 FLOP, toplam 9 FLOP:

```
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 9 --sessions 9
```

Oturum başına 3 FLOP'a kadar (daha çok miner uygun, daha az oturum):

```
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 3 --budget 9 --sessions 3
```

Toplam 5 FLOP, en çok 5 oturum:

```
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 5 --sessions 5
```

Yalnız Qwen3-8B miner'ları, sormadan başla, bakiye azalınca faucet'ten iste:

```
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 9 --sessions 9 --model qwen/qwen3-8b --yes --claim
```

- Kasım 2026 sonunda miner'ların çoğu oturum başına en az 0,9–3 FLOP istiyor. 1 FLOP sınırıyla yeterince miner var. Daha az ödemek istersen uygun miner sayısı düşer; `miners` sana en ucuzunu ve gereken sınırı söyler.
- Araç miner'ın istediğinden fazlasını ödemez ve senin sınırını aşmaz.
- İşlem ücretleri bütçeye dahil değildir: oturum başına ~0,01 FLOP; takılan bir kanalın iadesi ayrıca ~0,02 FLOP.

## 8. Durum ve kurtarma

```
node kfa.mjs status  --keystore ~/Downloads/flop-wallet-XXXX.json
node kfa.mjs recover --keystore ~/Downloads/flop-wallet-XXXX.json --wait
```

- `status`: bakiye, tamamlanan oturumlar, bekleyen kanallar.
- `recover --wait`: pencereyi erken kapattıysan bekleyen kanalı izler, süresi dolunca parayı geri alır.

Araç her kanalı açmadan önce bilgisayarındaki bir kayıt defterine yazar (`~/.kriptolia-flop-agent`), böylece hiçbir kanal unutulmaz. Bu klasörü paylaşma.

## Sık karşılaşılanlar

- **"Şu an ödeme yapılabilecek uygun miner yok"**: birkaç dakika sonra tekrar dene. Sınırın düşükse ekranda yazan `--max-per-session` değerini kullan.
- **"FLOPScan şu an yanıt vermiyor"**: explorer geçici olarak kapalı; araç veri olmadan ödeme yapmaz. Biraz sonra tekrar dene.
- **"Ağ blokları geç kesinleştiriyor"**: zincir yavaş; araç kendisi bekler.
- **"İade için bekleniyor"**: miner yanıt vermedi; araç süre dolunca parayı geri alır. Pencereyi kapatma.
- **"Miner yanıt verdi ama ödemeyi zincire yazdığı doğrulanamadı"**: araç kanalı izler; miner öderse oturum sayılır, ödemezse para iade edilir.
- **"Faucet vermedi"**: 24 saat dolmamış ya da önceki hibeden sonra henüz ücretli bir oturum tamamlanmamış olabilir. Bir oturum tamamla ve önceki hibeden 24 saat geçmesini bekle.
- **"Faucet meşgul" / "Faucet sonucu belirsiz"**: FLOP faucet'i 30 Kasım'dan beri birçok cüzdana bu cevabı veriyor; bu FLOP tarafındaki bilinen bir sorun ([#2203](https://github.com/flop-labs/network/issues/2203)). "Meşgul" cevabında hiçbir şey ödenmemiştir (faucet'in kuyruğu dolu); araç birkaç kez yeni bir talep numarasıyla dener. Daha uzun denemesi için komutun sonuna `--retry-minutes 15` ekle (3. adım); olmazsa birkaç saat sonra tekrar dene. "Belirsiz" cevabında talebin kayıtlı kalır ve bir sonraki `claim`'de aynen gönderilir. İki durumda da çift hibe olmaz. Önceki hibenin tamamını harcaman gerekmiyor; bir ücretli oturum yeterli.
- **"Faucet bu internet bağlantısını kısa süreliğine sınırladı (HTTP 429)"**: kısa sürede çok istek gitti. 15–30 dakika bekle, sonra `claim`'i bir kez çalıştır. Arka arkaya denemek süreyi uzatır.
- **"FLOP ağına bağlanılamadı"**: FLOP'un herkese açık bağlantı noktası şu an çok yavaş ya da yanıt vermiyor. Birkaç dakika sonra tekrar dene.
- **"Cüzdan dosyası bulunamadı"**: komuttaki `flop-wallet-XXXX.json` yerine kendi dosyanın adını yazmamış olabilirsin. En kolayı: dosyayı terminal penceresine sürükleyip bırak.
- **"Bu dosya bir FLOP cüzdan dosyası değil"**: büyük ihtimalle yedek dosyasını (`technocore-identity-….json`) verdin. DID Studio'nun 2. adımındaki **Cüzdan dosyasını indir** ile gelen `flop-wallet-….json` dosyasını kullan.
- **"Cüzdan açılamadı"**: parola yanlış ya da dosya bozuk. DID parolanı kullan.

## Kurallar ve güvenlik

- Kendi miner'ına yaptığın harcama sayılmaz. Aynı kişinin kontrolündeki cüzdanlar tek katılımcı sayılır; çok cüzdan açmak işe yaramaz.
- İşlem ücretleri sayılmaz; sayılan, miner'a kesinleşen ödeme.
- FLOP hiçbir zaman seed phrase, depozito ya da ödeme istemez. Resmî linkler yalnızca flop.finance/official sayfasında.
- Anahtarın ve parolan bilgisayarından çıkmaz. Araç yalnız şunlarla konuşur: FLOP RPC, FLOPScan, miner uç noktaları, gateway model listesi, GitHub (operatörlerin paylaştığı miner listesi) ve `claim` sırasında faucet.
- Kod açık: istediğin her satırı okuyabilirsin.

Bu rehber ve araç KriptoliaTR tarafından hazırlandı; FLOP Labs ile bağlantılı değildir. Airdrop garantisi değildir: payı harcaman belirler.
