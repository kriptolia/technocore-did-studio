# Kriptolia FLOP Agent (kfa)

**📘 Adım adım rehber: [Ücretsiz FLOP Testnet Kasma – Agent Full Rehber](REHBER.md) (Türkçe) · [Free FLOP Testnet Farming – Full Agent Guide](GUIDE.md) (English)**

[Türkçe](#türkçe) · [English](#english)

## Türkçe

FLOP Testnet'te kendi cüzdanınla doğrulanmış inference satın alan küçük bir komut satırı aracı. Agent görevini (miner'lara ödeme yaparak harcama) otomatik ve güvenli yapar:

- **En boştaki çalışan miner'ı kendisi bulur.** FLOPScan'deki son ödemeli ve iadeyle biten oturumlar, kuyruk ve takılı kanallar; miner'ın imzalı `/session/info-proof` yanıtı (doğru ağ, doğru hesap, hazır mı, hangi model) ve zincirdeki kapasite birlikte değerlendirilir. Son 2 saatte iadesi ödemesinden fazla olan miner'a ödeme yapılmaz; FLOPScan verisi olmayan miner'a da (FLOPScan çökerse son 30 dakikanın kaydı kullanılır).
- **Ağ yavaşsa beklemeyi bilir.** Zincir blokları geç kesinleştiriyorsa kanal açmadan önce bekler; 10 dakikada düzelmezse yeni kanal açmadan durur.
- **Resmi `@flop-labs/sdk` ile öder.** Doğrudan kanal (force-open) açılır, yanıt doğrulanınca ödeme kesinleşir.
- **Takılırsa parayı kendisi geri alır.** Her kanal gönderilmeden önce kayıt defterine yazılır. Oturum takılırsa süre dolunca iade gönderilir (`timeout` / `expireForceOpen`); itiraz süresindeki ödeme kesinleştirilir (`finalize`).
- **Sınırlarla çalışır.** Bütçe, oturum başı ödeme ve oturum sayısı sınırı; üst üste 3 hatada durur, hata veren miner'ı aynı çalıştırmada bir daha seçmez.
- **Faucet hibesini ister.** İlk seferde 1 FLOP; sonra 24 saatte bir 10 FLOP (arada ücretli bir oturum gerekir).

### Gerekenler

- Node.js 20 veya üstü
- DID Studio'dan indirilen cüzdan dosyası (`flop-wallet-….json`) ve DID parolası
- Cüzdanda FLOP (yoksa `claim`)

### Kurulum

GitHub'da "Code" → "Download ZIP" ile indir, aç ve `kfa.mjs` dosyasının olduğu klasörde çalıştır (Windows'ta "Tümünü ayıkla" klasörü iç içe açar, `flop-agent-main\flop-agent-main`; o klasörün adres çubuğuna `cmd` yazıp Enter'a basınca Komut İstemi orada açılır):

```
npm install
```

ya da `git clone https://github.com/kriptolia/flop-agent && cd flop-agent && npm install`.

Güncellerken yeni sürümü aynı yere açman yeterli; kayıt defteri `~/.kriptolia-flop-agent` altında durur, silinmez.

### Kullanım

```
node kfa.mjs miners
node kfa.mjs status  --keystore ~/Downloads/flop-wallet-XXXX.json
node kfa.mjs claim   --keystore ~/Downloads/flop-wallet-XXXX.json
node kfa.mjs spend   --keystore ~/Downloads/flop-wallet-XXXX.json --budget 0.2
node kfa.mjs recover --keystore ~/Downloads/flop-wallet-XXXX.json --wait
```

- `miners` para harcamaz ve cüzdan istemez; uygun miner'ları sıralar, elenenleri nedenlerine göre sayar (tek tek görmek için `--all`). 1–2 dakika sürer.
- Parola sorulduğunda yazılır, ekranda görünmez. Cüzdan dosyası yalnız senin bilgisayarında açılır.
- Faucet meşgulse `claim` komutunun sonuna `--retry-minutes 15` ekle: 15 dakika boyunca ~30 sn arayla dener, hibe gelince durur.
- Tüm seçenekler: `node kfa.mjs --help` · İngilizce çıktı: `--lang en`

### Ne kadar harcar?

- `--budget`: bu çalıştırmada miner'lara ödenecek toplam (varsayılan 0.2 FLOP).
- `--per-session`: oturum başına ödeme (varsayılan 0.05). Miner daha fazlasını istiyorsa o kadar ödenir: zincirdeki kanal açma alt sınırı, miner'ın son 2 saatte ödeme aldığı en küçük tutar ya da reddederken söylediği en az tutar (araç bunu 24 saat hatırlar). İstenen tutar `--max-per-session` (varsayılan 0.5) üstündeyse miner atlanır.
- Kasım 2026 sonunda miner'ların çoğu oturum başına en az 0,9–3 FLOP istiyor. Sınırın altında uygun miner yoksa `miners` en uygun miner'ı ve gereken sınırı yazar (ör. `--max-per-session 1`).
- İşlem ücretleri bütçeye dahil değildir: kanal açılışı ~0,008 FLOP; takılan bir kanalın iadesi ayrıca ~0,02 FLOP.

### Kayıt defteri

`~/.kriptolia-flop-agent/journal-<adres>.json` (yalnız senin okuyabileceğin izinle). Açık kanalların kurtarma bilgisi buradadır; kanal kapanınca gizli oturum anahtarı silinir. Bu klasörü paylaşma.

### Testnet kuralları

- Kendi miner'ına yaptığın harcama sayılmaz; aynı kişinin kontrolündeki cüzdanlar tek katılımcı sayılır.
- İşlem ücretleri sayılmaz; miner'a kesinleşen ödeme sayılır ve faucet'in bir sonraki hibesini açar.

### Sorun giderme

- **"Şu an ödeme yapılabilecek uygun miner yok"**: birkaç dakika sonra tekrar dene; nedenleri `node kfa.mjs miners --all` gösterir. FLOPScan verisi olmayan ya da son 2 saatte ödeme almamış miner'ları da denemek için `--allow-unproven` (önerilmez).
- **"FLOPScan şu an yanıt vermiyor"**: explorer geçici olarak çökmüş; araç veri olmadan ödeme yapmaz. Birkaç dakika sonra tekrar dene.
- **"Ağ blokları geç kesinleştiriyor"**: zincir yavaş; araç kendisi bekler.
- **"Miner yanıt verdi ama ödemeyi zincire yazdığı doğrulanamadı"**: ödemeyi zincire miner gönderir; araç kanalı izler. Miner süre dolmadan öderse oturum tamam sayılır, ödemezse para süre sonunda iade edilir.
- **Oturum takıldı**: araç iadeyi kendisi bekler (~20–25 dk) ve gönderir. Pencereyi kapattıysan sonra `recover --wait` çalıştır.
- **"FLOP ağına bağlanılamadı"**: herkese açık RPC çok yavaş ya da yanıt vermiyor; birkaç dakika sonra tekrar dene. Araç bağlanmak için 60 sn bekler (daha uzun: `FLOP_RPC_TIMEOUT_MS=120000`).
- **Ağ koptu**: kayıt defteri her şeyi tutar; `status` bekleyen kanalları, `recover` yapılacak işlemi gösterir.

### Güvenlik ve şeffaflık

- Anahtar ve parola hiçbir sunucuya gönderilmez. Araç yalnız şunlarla konuşur: FLOP RPC (`wss://testnet.flop.network`), FLOPScan, miner uç noktaları, gateway model listesi, GitHub (operatörlerin paylaştığı miner listesi) ve `claim` sırasında faucet.
- Kod açık: `kfa.mjs` (komutlar ve ağ), `lib.mjs` (saf mantık), `test/` (simüle edilmiş uçtan uca testler: `npm test`).

## English

**Step-by-step guide: [GUIDE.md](GUIDE.md)** (wallet file, install, first claim, first session, daily routine).

A small command-line tool that buys verified inference on FLOP Testnet from your own wallet. It does the agent job (spending by paying miners) automatically and safely:

- **Finds the least busy working miner by itself.** It weighs recent paid and refunded sessions, queue and stuck channels on FLOPScan, the miner's signed `/session/info-proof` answer (right network, right account, ready, which model) and its capacity on chain. A miner whose refunds match or beat its payments in the last 2 hours is not paid, and neither is one without FLOPScan data (when FLOPScan is down, records from the last 30 minutes are used).
- **Waits out a slow network.** When the chain finalizes blocks late it waits before opening a channel; if that does not recover within 10 minutes it stops without opening one.
- **Pays with the official `@flop-labs/sdk`.** A direct channel (force-open) is opened and the payment settles once the reply is verified.
- **Gets your money back when a session gets stuck.** Every channel is journaled before it is submitted. A stuck channel is refunded as soon as the chain allows it (`timeout` / `expireForceOpen`); a payment in its challenge window is finalized (`finalize`).
- **Works within limits.** Budget, payment per session and session count; it stops after 3 failures in a row and does not pick a failed miner again in the same run.
- **Asks the faucet for the agent grant.** 1 FLOP on the first claim; then 10 FLOP every 24 hours (with a paid session in between).

### Requirements

- Node.js 20 or later
- The wallet file from DID Studio (`flop-wallet-….json`) and your DID password
- FLOP in the wallet (otherwise `claim`)

### Install

On GitHub use "Code" → "Download ZIP", unzip it and run this in the folder that holds `kfa.mjs` (on Windows, "Extract All" nests it: `flop-agent-main\flop-agent-main`; type `cmd` in that folder's address bar and press Enter to open Command Prompt there):

```
npm install
```

or `git clone https://github.com/kriptolia/flop-agent && cd flop-agent && npm install`.

To update, unpack the new version in the same place; the journal lives in `~/.kriptolia-flop-agent` and stays.

### Use

```
node kfa.mjs miners --lang en
node kfa.mjs status  --keystore ~/Downloads/flop-wallet-XXXX.json --lang en
node kfa.mjs claim   --keystore ~/Downloads/flop-wallet-XXXX.json --lang en
node kfa.mjs spend   --keystore ~/Downloads/flop-wallet-XXXX.json --budget 0.2 --lang en
node kfa.mjs recover --keystore ~/Downloads/flop-wallet-XXXX.json --wait --lang en
```

- `miners` spends nothing and needs no wallet; it ranks the usable miners and counts the skipped ones by reason (`--all` lists each one). It takes 1–2 minutes.
- The password prompt hides what you type. The wallet file is opened only on your computer.
- If the faucet is busy, add `--retry-minutes 15` to `claim`: it keeps trying every ~30 s for 15 minutes and stops once the grant arrives.
- All options: `node kfa.mjs --help --lang en`

### How much does it spend?

- `--budget`: the most paid to miners in this run (default 0.2 FLOP).
- `--per-session`: payment per session (default 0.05). When a miner asks more, that much is paid: the on-chain force-open floor, the smallest escrow it was paid for in the last 2 hours, or the minimum it named when it refused a session (remembered for 24 hours). A miner asking more than `--max-per-session` (default 0.5) is skipped.
- At the end of November 2026 most miners ask at least 0.9–3 FLOP per session. When none fits under the cap, `miners` names the cheapest miner and the cap it needs (e.g. `--max-per-session 1`).
- Fees are not part of the budget: about 0.008 FLOP to open a channel, plus about 0.02 FLOP to refund a stuck one.

### Journal

`~/.kriptolia-flop-agent/journal-<address>.json` (readable only by you). It holds the recovery data of open channels; the secret session key is deleted once a channel closes. Do not share this folder.

### Testnet rules

- Spending on your own miner does not count; wallets under one person's control count as one participant.
- Fees do not count; a settled payment to a miner counts and unlocks the faucet's next grant.

### Troubleshooting

- **"No suitable miner to pay right now"**: try again in a few minutes; `node kfa.mjs miners --all` shows the reasons. `--allow-unproven` also tries miners with no FLOPScan data or no paid session in the last 2 hours (not recommended).
- **"FLOPScan is not answering"**: the explorer is briefly down; the tool does not pay without data. Try again in a few minutes.
- **"The network is finalizing blocks late"**: the chain is slow; the tool waits by itself.
- **"The miner replied, but its payment on chain could not be confirmed"**: the miner submits the payment; the tool watches the channel. If the miner settles before the deadline the session counts, otherwise the money is refunded at the deadline.
- **A session got stuck**: the tool waits (~20–25 min) and submits the refund itself. If you closed the window, run `recover --wait` later.
- **The network dropped**: the journal keeps everything; `status` lists pending channels, `recover` shows what can be done.

### Security and transparency

- Keys and passwords are never sent to any server. The tool talks only to the FLOP RPC (`wss://testnet.flop.network`), FLOPScan, miner endpoints, the gateway model list, GitHub (the miner list operators shared) and, for `claim`, the faucet.
- Open code: `kfa.mjs` (commands and network), `lib.mjs` (pure logic), `test/` (simulated end-to-end tests: `npm test`).

## Sürüm notları / Release notes

- **0.1.11** — Sabırlı modda denemeler arası 30 sn (15 sn'de faucet 429 veriyordu); 429'da faucet bekleme süresi bildirirse o yazılır. / The patient mode waits 30 s between tries (15 s drew a 429); on a 429 the faucet's own wait time is shown when it sends one.
- **0.1.10** — `claim --retry-minutes 15`: faucet meşgulse (kuyruk dolu) 15 dakika boyunca ~15 sn arayla, her seferinde yeni numarayla dener; hibe gelince ya da 429'da durur. Faucet'in meşgul açıklaması (ör. "kuyruk dolu") ekrana yazılır. / `claim --retry-minutes 15`: while the faucet is busy (queue full), keep trying every ~15 s for 15 minutes with a new nonce each time; it stops on a grant or a 429. The faucet's busy reason (e.g. "queue full") is shown.
- **0.1.9** — Faucet talep numarası (nonce) artık nanosaniye cinsinden (DID Studio gibi); 409 "Nonce already used" gelirse faucet'in istediği sınırın üstünde bir kez daha dener. "Meşgul" (faucet_busy) cevabında hiçbir şey ödenmemiştir; araç her denemede yeni bir numara kullanır (FLOP CLI 0.10.5 gibi). Ağa bağlanırken 60 sn bekler; bağlanamazsa anlaşılır bir mesaj verir. / The faucet claim nonce is now in nanoseconds (as DID Studio signs it); on 409 "Nonce already used" it tries once more above the faucet's floor. A busy answer (faucet_busy) pays nothing, and each try signs a new nonce (as FLOP CLI 0.10.5 does). It waits 60 s to connect to the network and says so plainly when it cannot.
- **0.1.8** — `miners` artık kısa: uygun miner'lar ve elenenlerin nedene göre sayısı (tek tek liste `--all` ile); kontrolün 1–2 dakika sürdüğü yazılıyor. Rehber: 10 FLOP'luk talep ilk hibeden 24 saat sonra (1. gün 1 FLOP ile bir oturum); iade ~20–25 dakika; Windows'ta iç içe açılan klasör ve adres çubuğundan Komut İstemi. / `miners` is short now: the usable miners and the skipped ones counted by reason (each one with `--all`); it says the check takes 1–2 minutes. Guide: the 10 FLOP claim comes 24 hours after the first grant (day 1: 1 FLOP, one session); refunds take ~20–25 minutes; the nested folder on Windows and Command Prompt from the address bar.
- **0.1.7** — Ondalıkta virgül de olur (`0,9`); tek tire ya da metin düzenleyicinin çevirdiği uzun tire (—) iki tire sayılır; yanlış yazılmış seçenek ya da fazladan kelime varsa araç para harcamadan durup nedenini söyler; tutar hataları Türkçe; tam sayılarda `3.0` da olur; yanlış cüzdan yolu ya da kimlik yedeği verilirse ne yapılacağı yazılır. MIT lisans dosyası. / A decimal comma works too (`0,9`); a single hyphen or an editor's long dash (—) counts as two dashes; a mistyped option or a stray word stops the tool before it spends anything, with the reason; amount errors in the chosen language; whole numbers accept `3.0` too; a wrong wallet path or the identity backup file gets a plain explanation. MIT license file.
- **0.1.6** — Faucet tekrarları yavaşladı (20 sn arayla en çok 4 deneme); 429 (çok sık istek) gelince durur, talebi saklar ve 15–30 dakika beklemeyi söyler; HTML hata sayfası yazdırılmaz. / Faucet repeats are slower (20 s apart, at most 4); on 429 (too many requests) it stops, keeps the request and asks to wait 15–30 minutes; HTML error pages are not printed.
- **0.1.5** — Faucet "meşgul" (503) dediğinde aynı isteği kendisi tekrar gönderir. / When the faucet answers busy (503) it sends the same request again.
- **0.1.4** — Faucet yanıtı belirsiz ya da ret olduğunda nedeni, HTTP durumunu ve ne zaman tekrar denenebileceğini yazar; faucet'e yanıt için 90 sn tanır. / On an unknown or refused faucet answer it prints the reason, HTTP status and when to retry; it gives the faucet 90 s to answer.
- **0.1.3** — Ödemesi doğrulanamayan oturum izlenir; miner süre dolmadan öderse (FLOPScan'den kontrol) tamam sayılır, ödemezse iade edilir; plan satırı oturum başı gerçek aralığı gösterir; yanıtın başındaki "/yes" gibi kalıntılar silinir. / A session whose payment could not be confirmed is watched; if the miner settles before the deadline (checked on FLOPScan) it counts, otherwise it is refunded; the plan line shows the real per-session range; leftovers such as "/yes" are removed from replies.
- **0.1.2** — Tutar miner'ın istediğine göre: zincir alt sınırı, son 2 saatte ödendiği en küçük tutar, reddederken söylediği en az tutar (24 saat hatırlanır); sınırın altında miner yoksa en ucuzu ve gereken sınır yazılır; iade sayımı yalnız ödeme alan tutarlarda; FLOPScan'e daha az ve daha yavaş istek (önce miner'ın kanıtı ve kapasitesi, sonra 3 paralel, gerekirse ikinci tur); ilerleme satırı 5 dakikadan sonra 3 dakikada bir. / The amount follows what the miner asks: the chain floor, the smallest escrow it was paid for in 2 hours, the minimum it named when refusing (remembered 24 hours); when none fits, the cheapest miner and the cap it needs are shown; refunds count only at paying escrows; fewer, slower FLOPScan requests (miner proof and capacity first, then 3 in parallel, a second pass if needed); progress lines every 3 minutes after the first 5.
- **0.1.1** — FLOPScan verisi yoksa ödeme yok (yeniden deneme, 30 dk önbellek); son 2 saatte iadesi ödemesine eşit ya da fazla olan miner elenir, iade oranı puandan düşer; kanal açmadan önce finality kontrolü; açılışı zamanında kesinleşmeyen kanal için açıklama; ilerleme satırında kanal durumu "açık". / No payment without FLOPScan data (retries, 30-minute cache); miners whose refunds match or beat their payments in 2 hours are skipped and refunds lower the score; finality check before opening; a note when an open is not finalized in time; the progress line says "open".
- **0.1.0** — İlk sürüm. / First release.
