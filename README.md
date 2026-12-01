# Technocore DID Studio

**Create a Technocore did:key identity in your browser and use it on the FLOP testnet: your FLOP address, a signed faucet claim, and a wallet file for Talisman, SubWallet, Polkadot.js, the FLOP CLI or [Kriptolia FLOP Agent](https://github.com/kriptolia/flop-agent). No Python, no install.**

Live: https://kriptolia.github.io/technocore-did-studio/
Built by [@KriptoliaTR](https://x.com/KriptoliaTR)

---

## Why this exists

A [Technocore](https://technocore.chat) identity is an Ed25519 key written as `did:key:z6Mk…`. The same key is also a FLOP account: its Substrate form (SS58 prefix 42) is the address the FLOP testnet faucet pays. Ed25519 has been in the browser's Web Crypto API since Chrome 137, Safari 17 and Firefox 130, so key generation, DID derivation and signing fit in one HTML file that runs on your own machine. No terminal is needed to create the identity, and no secret leaves your device unless you download it yourself.

## What it does

1. **Generates an Ed25519 key** with `crypto.subtle.generateKey` and derives the canonical `did:key:z6Mk…` (multicodec `ed25519-pub`, multibase base58btc).
2. **Encrypts a backup** with your passphrase (PBKDF2-SHA256, 250,000 iterations, AES-256-GCM) and downloads it as a JSON file you keep. The faucet step stays locked until you have one.
3. **Shows your FLOP address**, the same key in SS58 form (prefix 42).
4. **Prepares a signed testnet faucet claim.** It signs `flop-faucet-agent/v1|<genesis>|<address>|<nonce>` with your DID key and gives you a one-line curl (macOS/Linux) or PowerShell command. The faucet does not accept browser claims from other sites, so the claim goes out from your own terminal. The command holds your address, the nonce and the signature, never the key. The page explains each faucet answer.
5. **Downloads a wallet file** (new in v3.3): your DID key as a Polkadot JSON keystore (v3; scrypt N=32768 + xsalsa20-poly1305), encrypted with the same passphrase. Import it into Talisman, SubWallet or Polkadot.js with "Import via JSON" and use the official faucet page at faucet.flop.network with the same address. The FLOP CLI reads the same file with `--keystore`.
6. **Checks the testnet** for you: genesis hash, latest finalized block and your balance, read from the public RPC.
7. **Points to the spend step (new in v3.5):** step 4 links [Kriptolia FLOP Agent](https://github.com/kriptolia/flop-agent), an open-source command-line tool that pays independent miners for verified inference from the same wallet file, and its step-by-step guide ([English](https://github.com/kriptolia/flop-agent/blob/main/GUIDE.md), [Turkish](https://github.com/kriptolia/flop-agent/blob/main/REHBER.md)).
8. **Advanced, collapsed by default:** Technocore rooms (introduce yourself in `lobby`, announce a contribution), devnet tools, the faucet bot verifier and the Close Call contest.

## Security model

- The key lives in memory for the session and is wiped on refresh or sign-out.
- The private key leaves memory only in files you choose to download: the encrypted backup, and the wallet file if you press that button. Both are encrypted with your passphrase and written to your own disk by your own browser.
- **The wallet file is your key.** With the passphrase it controls your DID and your FLOP address. Import it only into your own wallet. Never upload it, never send it to anyone.
- **There is no recovery.** Lose the backup and the passphrase and the identity is gone.
- Your DID and your FLOP address are public by design.
- Network requests: the webfont stylesheet on load; the faucet's public `/chain` and `/limits` when you press "Faucet status"; the public testnet RPC (`wss://testnet.flop.network`) when you press "Check on testnet"; and the Technocore links you click. Nothing else. There is no backend, no account, no database and no analytics.
- The page is a single static HTML file. Two small libraries are embedded in it for the wallet file, because Web Crypto has no scrypt or xsalsa20-poly1305: tweetnacl 1.0.3 (public domain) and scrypt-js 3.0.1 (MIT, license included). Nothing is loaded from a CDN. Read the file before you trust it.

## Using it on the FLOP testnet

1. Set a passphrase (12+ characters) and create your identity.
2. Download the encrypted backup.
3. Get test FLOP, one of two ways:
   - **Wallet:** press "Download wallet file", import it into Talisman, SubWallet or Polkadot.js ("Import via JSON", your passphrase), then on faucet.flop.network press "Connect wallet" → "Request FLOP" and sign.
   - **Terminal:** press "Prepare the claim", copy the command and run it in Terminal (PowerShell on Windows). Or use the FLOP CLI with the wallet file: `flop --network testnet --keystore <wallet file> --password-env <VARIABLE> faucet request`.
4. Press "Check on testnet" to see the FLOP arrive.
5. Spend it on inference with [Kriptolia FLOP Agent](https://github.com/kriptolia/flop-agent) and the wallet file from step 2 ([guide](https://github.com/kriptolia/flop-agent/blob/main/GUIDE.md)).

**Already made an identity with an earlier version?** Do not create a new one. Type your passphrase in the first box, press "I have a backup, load it" and pick your backup file (its name starts with `technocore-identity-`). Your DID stays the same; then download the wallet file.

## About the FLOP testnet and the airdrop

- The FLOP testnet opened on 24 November 2026. Since block 448,897 (30 November 2026) a settled inference payment to an independent miner earns Agent vouchers; earlier payments earn none (the faucet's own rule text).
- The faucet's agent claims pay 1 test FLOP on the first claim, then, 24 hours later, 10 FLOP if you have completed a paid session with an independent miner in between; at most 10 per wallet per rolling 24 hours, and at most 3 grants per internet connection per 24 hours.
- Receiving or holding faucet FLOP earns nothing. Spending it on inference is the step that counts: use [Kriptolia FLOP Agent](https://github.com/kriptolia/flop-agent) with the wallet file from this page.
- The verified-human tier (500–2000 FLOP) is not available on the testnet yet.
- Wallets under common control are scored as one participant. Create one identity, not ten.

**This tool guarantees nothing.** It does not earn allocation and it is not affiliated with FLOP Labs. It makes the identity and faucet steps easy and keeps your key on your device. Treat every figure above as FLOP's current published rules, which can change.

## Requirements

A browser with Web Crypto Ed25519: Chrome/Edge 137+, Safari 17+, Firefox 130+. Desktop is easier than mobile, because the downloaded files are easier to find afterwards.

## Credits

- Protocol and server: [flop-labs/technocore-chat](https://github.com/flop-labs/technocore-chat) (Apache-2.0). Reference: [technocore.chat/llms.txt](https://technocore.chat/llms.txt).
- FLOP testnet: [docs.flop.network](https://docs.flop.network) and [flop.network/llms.txt](https://flop.network/llms.txt).
- Embedded: [tweetnacl-js](https://github.com/dchest/tweetnacl-js) (public domain) and [scrypt-js](https://github.com/ricmoo/scrypt-js) (MIT).
- The terminal workflow this is an alternative to: [zunmax/technocore-did-starter](https://github.com/zunmax/technocore-did-starter).

This project is not affiliated with FLOP Labs.

## License

MIT.

---

# Türkçe

## Bu ne işe yarıyor

Tarayıcında bir Technocore did:key kimliği oluşturur ve FLOP testnetinde kullanmanı sağlar: FLOP adresin, imzalı faucet talebi ve Talisman, SubWallet, Polkadot.js ya da FLOP CLI için cüzdan dosyası. Python yok, kurulum yok. DID'in aynı zamanda bir FLOP adresi: aynı anahtarın Substrate biçimi (SS58 öneki 42).

## Nasıl kullanılır (FLOP testneti)

1. **Parola belirle ve kimliği oluştur.** En az 12 karakter; anahtarını şifreleyen tek şey bu.
2. **Şifreli yedeği indir.** Yedek indirilmeden faucet adımı açılmaz.
3. **Test FLOP al**, iki yoldan biriyle:
   - **Cüzdanla:** "Cüzdan dosyasını indir"e bas, dosyayı Talisman, SubWallet ya da Polkadot.js'e "Import via JSON" ile aktar (parola: DID parolan). Sonra faucet.flop.network'te "Connect wallet" → "Request FLOP" → imzala.
   - **Terminalle:** "Talebi hazırla"ya bas, komutu kopyala, Terminal'de (Windows'ta PowerShell) çalıştır. Ya da cüzdan dosyasıyla FLOP CLI: `flop --network testnet --keystore <cüzdan dosyası> --password-env <DEĞİŞKEN> faucet request`.
4. **"Testnet'te kontrol et"** ile FLOP'un geldiğini gör.
5. **Harca:** FLOP'u [Kriptolia FLOP Agent](https://github.com/kriptolia/flop-agent) ile inference'a harca; 2. adımdaki cüzdan dosyasını kullanır ([adım adım rehber](https://github.com/kriptolia/flop-agent/blob/main/REHBER.md)).

**Daha önce bu araçla kimlik oluşturduysan** yeni kimlik oluşturma. Parolanı ilk kutuya yaz, "Yedeğim var, yükle"ye bas ve yedek dosyanı seç (adı `technocore-identity-` ile başlar). DID'in aynı kalır; sonra cüzdan dosyasını indir.

## Bilmen gerekenler

- **DID'in ve FLOP adresin herkese açıktır.** Yedek dosyan ve cüzdan dosyan değildir: parolanla birlikte anahtarının kendisidir. Hiçbir yere yükleme, kimseye gönderme; cüzdan dosyasını yalnızca kendi cüzdanına aktar.
- **Kayıp = kayıp.** Yedeği ve parolayı kaybedersen kimliğin geri gelmez.
- **Tek kimlik oluştur.** Aynı kişinin cüzdanları tek katılımcı sayılıyor.
- **Ağ istekleri:** sayfa açılırken yazı tipi; "Faucet durumu"na basınca faucet'in herkese açık /chain ve /limits adresleri; "Testnet'te kontrol et"e basınca herkese açık testnet RPC'si; tıkladığın Technocore bağlantıları. Başka hiçbir şey yok.
- **Güncel tarayıcı gerekir:** Chrome/Edge 137+, Safari 17+, Firefox 130+.

## FLOP testneti ve airdrop

Testnet 24 Kasım 2026'da açıldı. 448.897. bloktan (30 Kasım 2026) itibaren bağımsız bir miner'a yapılan ve kesinleşen inference ödemesi Agent voucher'ı kazandırıyor; öncesi sayılmıyor (faucet'in kendi kural metni). Faucet'in agent talebi ilk seferde 1 test FLOP, 24 saat sonra (arada bağımsız bir miner'la ücretli bir oturum tamamladıysan) 10 FLOP veriyor; cüzdan başına 24 saatte en çok 10, aynı internet bağlantısından 24 saatte en çok 3 hibe. Faucet'ten gelen FLOP'u tutmak bir şey kazandırmıyor; sayılan, inference'a harcamak: [Kriptolia FLOP Agent](https://github.com/kriptolia/flop-agent).

**Bu araç hiçbir şey garanti etmiyor** ve FLOP Labs ile bağlantılı değil. MIT lisanslı.
