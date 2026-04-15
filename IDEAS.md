# 🚀 Bank 20 Ide — iExec Vibe Coding Challenge

> **Hackathon:** [iExec Vibe Coding Challenge](https://dorahacks.io/hackathon/vibe-coding-iexec/detail)
> **Track tunggal:** Confidential DeFi & RWA
> **Prize pool:** $1,500 (dibayar RLC) — 1st $750 · 2nd $500 · 3rd $250
> **Deadline:** 2 Mei 2026 · **Ekosistem:** Arbitrum + iExec
> **Partners:** ChainGPT (AI) · TUM Blockchain (Community)

Dokumen ini adalah **bank ide** untuk hackers yang mau ikut iExec Vibe Coding Challenge. Setiap ide disengaja **seed** — silakan fork, merge, atau pivot. Satu hal yang tidak boleh dinego: semua ide wajib jalan di atas **Nox Protocol + Confidential Tokens (ERC-7984)** dan deploy di **Arbitrum / Arbitrum Sepolia**.

---

## 📑 Daftar Isi

- [Quick Brief Hackathon](#-quick-brief-hackathon)
- [6 Disqualifier yang Wajib Dihindari](#-6-disqualifier-yang-wajib-dihindari)
- [20 Ide dalam 5 Kategori](#-20-ide-dalam-5-kategori)
  - [A. RWA & Tokenization](#-kategori-a--rwa--tokenization-narasi-institutional)
  - [B. Confidential DeFi Primitives](#-kategori-b--confidential-defi-primitives-core-track)
  - [C. Compliance & Institutional Rails](#-kategori-c--compliance--institutional-rails)
  - [D. Consumer Confidential Apps](#-kategori-d--consumer-confidential-apps-demo-friendly)
  - [E. AI × Confidential Hybrid](#-kategori-e--ai--confidential-hybrid-pakai-chaingpt-credit)
- [Format Mini Ideathon](#-format-mini-ideathon-90-menit)
- [Aturan Main Ideathon](#-aturan-main-ideathon)
- [Resource Pack](#-resource-pack)

---

## 🧭 Quick Brief Hackathon

| Aspek | Detail |
|---|---|
| **Apa yang dibangun** | dApp confidential DeFi/RWA pakai Nox Protocol + Confidential Tokens |
| **Stack wajib** | Nox (confidential SC layer) + Confidential Token (ERC-20 wrapper dengan hidden balance) |
| **Deploy di** | Arbitrum mainnet atau Arbitrum Sepolia (wajib) |
| **Tim max** | 5 orang |
| **Pre-req daftar** | Selesaikan [Hello World journey](https://docs.iex.ec/nox-protocol/getting-started/hello-world), wallet diverifikasi panitia |
| **Bonus hidden** | Winner dApp dihost gratis 1 tahun oleh iExec |
| **Partner AI** | ChainGPT — free API credits, kontak `@vladnazarxyz` di Telegram |

### Workshop Wajib Dihadiri (minimal 1 orang per tim)

| Tanggal (GMT+2) | Topik |
|---|---|
| **17 Apr 17:00** | Workshop #2 — Hello World with Nox (host Martin Leclercq) |
| **23 Apr 17:00** | Workshop #3 — Confidential Primitives |
| **24 Apr 17:00** | **Office Hours** — Q&A langsung dengan tim iExec (insider signal!) |
| **30 Apr 17:00** | Workshop #4 — Build & Showcase |

---

## 🚨 6 Disqualifier yang Wajib Dihindari

Panitia eksplisit kasih filter pass/fail sebelum nilai kreativitas. **Kalau salah satu bolong, proyek otomatis gugur.**

- [ ] **End-to-end tanpa mock data** ⭐⭐⭐ — pakai dummy/fake data = langsung DQ
- [ ] **Deploy di Arbitrum / Arbitrum Sepolia** ⭐⭐ — chain lain = DQ
- [ ] **File `feedback.md` di root repo** ⭐⭐ — berisi feedback soal iExec tools
- [ ] **Demo video max 4 menit** ⭐⭐ — detik ke-241 = dipotong
- [ ] **Implementasi ERC-3643/7540/7984 FULL spec** — partial = invalid
- [ ] **Tag `@iEx_ec` + `@Chain_GPT`** di post X — lupa = submission tidak tercatat

> 📌 **Intinya:** Sebelum mikir inovasi, pastikan 6 hal di atas beres. Itu bukan nilai tambah — itu tiket masuk.

---

## 💡 20 Ide dalam 5 Kategori

**Legend:**
- 🟢 Easy (1 dev, 1 weekend) · 🟡 Medium (2-3 dev) · 🔴 Hard (full tim 4-5)
- 🏆 = estimasi peluang podium (1-3 medali) berdasarkan fit ke kriteria juri

---

## 🏦 Kategori A — RWA & Tokenization (narasi "Institutional")

### 1. Shadow T-Bills Desk 🟡 🏆🏆🏆

- **Hidden:** Siapa institusi alokasi berapa, ukuran posisi yield-bearing bonds
- **Use case:** Treasury corporate tokenisasi T-Bills tapi nggak mau kompetitor tahu sizing-nya
- **Tech:** ERC-3643 (compliance identity) + ERC-7984 (confidential balance) + ERC-7540 (async vault settlement)
- **Improve angle:** Integrasi compliance oracle (sanction list) atau maturity laddering otomatis

### 2. Dark Equities (cAAPL/cTSLA) 🟢 🏆🏆

- **Hidden:** Holder list + transaksi equity mirror tokens
- **Use case:** Stealth investor (family office, whale) yang nggak mau posisinya tracked oleh front-runner
- **Tech:** ERC-3643 + ERC-7984 wrapper di atas synthetic/Pyth price feed
- **Improve angle:** Dividend distribution yang private, atau short-interest hiding

### 3. Confidential Carbon Desk 🟡 🏆🏆

- **Hidden:** Retirement amount per entity (anti-greenwashing dengan verifiable total)
- **Use case:** Korporasi beli carbon credit tanpa expose strategi ESG internal, tapi regulator bisa audit aggregate
- **Tech:** ERC-7984 + ZK proof "total retired ≥ compliance threshold"
- **Improve angle:** Integrasi dengan real carbon credit standard (Toucan/KlimaDAO) sebagai oracle

### 4. Private Real Estate Fractional 🔴 🏆🏆

- **Hidden:** Ownership split + secondary trades untuk tokenized property
- **Use case:** HNW individual tokenisasi villa/apartment tapi nggak mau pecahan ownership publik
- **Tech:** ERC-3643 (KYC gate) + ERC-7984 + rental-yield distributor
- **Improve angle:** Rental income streaming private, governance voting untuk renovasi

---

## 💎 Kategori B — Confidential DeFi Primitives (core track)

### 5. Stealth Vault (Anti-Copy-Trade) 🟡 🏆🏆🏆

- **Hidden:** Strategy composition, entry/exit points, rebalance triggers
- **Use case:** Alpha-driven vault manager yang sick dengan copy-traders menggerogoti edge-nya
- **Tech:** ERC-7540 (async deposit/withdraw) + ERC-7984 (hidden share balance) + Nox untuk compute strategy privately
- **Improve angle:** Multi-strat vault with hidden allocation %, atau leveraged version

### 6. Dark Pool Swap 🔴 🏆🏆🏆

- **Hidden:** Swap amount + slippage tolerance (anti-MEV sandwich)
- **Use case:** Whale mau swap 500k tanpa mempush harga / di-sandwich searcher
- **Tech:** Nox untuk match order off-chain di TEE + ERC-7984 settle on-chain
- **Improve angle:** Batch auction model, atau cross-pool routing

### 7. Silent Lending 🟡 🏆🏆

- **Hidden:** Health factor, posisi per user, liquidation threshold
- **Use case:** DeFi borrower yang nggak mau posisinya di-monitor untuk squeeze play
- **Tech:** ERC-7984 collateral + confidential debt accounting, liquidation via TEE proof
- **Improve angle:** Cross-collateral dengan multiple confidential assets, fixed-rate variant

### 8. Private Perpetuals 🔴 🏆🏆

- **Hidden:** Leverage + position size (tapi funding rate tetap publik)
- **Use case:** Institutional hedging tanpa expose directional bet
- **Tech:** ERC-7984 margin token + Nox untuk PnL compute + oracle price feed
- **Improve angle:** Confidential funding rate auction, atau options layer

---

## 🏛️ Kategori C — Compliance & Institutional Rails

### 9. KYC-Gated Confidential Stablecoin 🟡 🏆🏆

- **Hidden:** Transfer amount antar wallet KYC'd, holder balance
- **Use case:** B2B settlement rail dimana payer/payee verified tapi amount private (invoice privacy)
- **Tech:** ERC-3643 full spec (on-chain ID registry + compliance modules) + ERC-7984
- **Improve angle:** Cross-border payment dengan auto-FX oracle

### 10. Private Payroll Streaming 🟢 🏆🏆

- **Hidden:** Gaji per karyawan, bonus, vesting schedule
- **Use case:** Crypto startup/DAO yang mau Sablier-style streaming tapi nggak expose gaji karyawan
- **Tech:** ERC-7984 + streaming primitive (per-block release ke hidden balance)
- **Improve angle:** Multi-token salary split, tax-compliant reporting per karyawan

### 11. Confidential LP Fund Admin 🔴 🏆

- **Hidden:** Per-LP position size, capital call amount, distribution waterfall
- **Use case:** Crypto VC fund tokenisasi LP interest tapi LP nggak mau saling tahu commitment size
- **Tech:** ERC-3643 + ERC-7540 vault + confidential accounting per investor
- **Improve angle:** Capital call automation, DPI/TVPI reporting with ZK proofs

### 12. Whistleblower Bounty DAO 🟡 🏆🏆

- **Hidden:** Whistleblower identity + payout amount (tapi legitimacy claim verified)
- **Use case:** SEC-style whistleblower reward tapi on-chain, anti-retaliation
- **Tech:** ERC-7984 payout + Nox untuk verify claim criteria + commit-reveal pattern
- **Improve angle:** Tier sistem berdasarkan severity, DAO governance untuk validasi claim

---

## 🎮 Kategori D — Consumer Confidential Apps (demo-friendly)

### 13. Anonymous Tip Jar 🟢 🏆

- **Hidden:** Tip amount + tipper identity (creator tahu total, bukan per tipper)
- **Use case:** Streamer/writer terima support tanpa tip-shaming atau doxxing donor
- **Tech:** ERC-7984 tipping dengan aggregator view untuk creator
- **Improve angle:** Social feature (tier perks), NFT shoutout untuk top aggregate tippers

### 14. Confidential Donation DAO 🟢 🏆

- **Hidden:** Donor identity + amount per recipient (anti-retaliation untuk causes sensitif)
- **Use case:** Donasi ke aktivis/humanitarian cause di rezim represif tanpa expose donor
- **Tech:** ERC-7984 + multi-sig recipient + ZK proof "total raised = X"
- **Improve angle:** Matching pool (quadratic funding variant), milestone-based release

### 15. Stealth Airdrop Claim 🟢 🏆🏆

- **Hidden:** Eligibility list + claim amount (prevent sybil analysis pre-claim)
- **Use case:** Protocol airdrop tanpa kasih airdrop hunter cetak biru farming strategy
- **Tech:** ERC-7984 + Merkle proof eligibility di TEE
- **Improve angle:** Time-locked reveal, loyalty multiplier based on private activity

### 16. Private Subscription Gate 🟢 🏆

- **Hidden:** Who's subscribed + tier level (anti-cohort-mining)
- **Use case:** Gated Discord/content dimana bahkan creator nggak bisa leak subscriber list
- **Tech:** ERC-7984 membership token + access control oracle
- **Improve angle:** Tier-based content unlock, referral program yang private

---

## 🤖 Kategori E — AI × Confidential Hybrid (pakai ChainGPT credit)

### 17. AI-Curated Stealth Vault 🔴 🏆🏆🏆

- **Hidden:** AI strategy generated per user + execution trail
- **Use case:** ChainGPT generate custom trading strategy, eksekusi di Nox TEE, user cuma liat PnL
- **Tech:** ChainGPT API (strategy gen) + ERC-7540 vault + Nox private execution
- **Improve angle:** Risk profile questionnaire → personalized strategy, social "copy without seeing" mode

### 18. Confidential Smart Contract Auditor Marketplace 🟡 🏆🏆

- **Hidden:** Auditor's methodology + vulnerabilities found (until sold to client)
- **Use case:** Auditor list findings on-chain, buyer paling cepet bayar dengan cTOKEN = dapat akses
- **Tech:** ChainGPT auditor API + ERC-7984 payment + Nox untuk reveal-on-pay
- **Improve angle:** Bug bounty tiering, reputation system for auditor

### 19. Private AI Prediction Market 🟡 🏆🏆

- **Hidden:** Bet size + position side (anti-whale-following)
- **Use case:** Polymarket tapi whale nggak bisa dominan sentiment hanya karena position-nya visible
- **Tech:** ChainGPT untuk resolve ambiguous markets + ERC-7984 stake + commit-reveal
- **Improve angle:** AI oracle untuk auto-resolve, long-tail markets

### 20. AI-Generated Private NFT Launch 🟢 🏆

- **Hidden:** Mint allocation per wallet, rarity distribution pra-reveal
- **Use case:** Artist launch NFT collection di-generate ChainGPT image API, allocation private biar gak snipe-able
- **Tech:** ChainGPT image gen + ERC-7984 minting quota + reveal-after-mint
- **Improve angle:** Dynamic rarity based on private traits, royalty splits yang hidden

---

## 🎯 Format Mini Ideathon (90 Menit)

Rekomendasi flow untuk ~20 orang.

### Fase 1 — Inspire (15 menit)

Fasilitator present bank 20 ide cepat (30 detik per ide, pakai kategori biar nggak overwhelm). Peserta baca dokumen ini sambil listen.

### Fase 2 — Dot Voting (10 menit)

- Setiap orang dapat **3 dot** (sticky note offline, atau 3 vote di Miro/Excalidraw online)
- Vote ide paling menarik — boleh 3 ide beda, boleh 3 dot ke 1 ide kalau strong conviction
- Sorting by votes → dapat top 5-7 ide

### Fase 3 — Lightning Pitch (20 menit)

- 5 orang paling passionate dengan ide top pitch **2 menit**: kenapa ide ini, angle improvement mereka, role apa yang mereka butuhkan
- ⚠️ Yang pitch = **calon tech lead tim**, bukan creator ide aslinya. Ide di atas adalah seed, pitch adalah re-shape

### Fase 4 — Team Formation (20 menit)

- 20 orang pick pitch mana yang mau diikuti → otomatis jadi tim 3-5 orang
- Kalau ide overloaded (8+ orang) atau kosong, fasilitator bantu redistribute based on skill
- Tim yang kebentuk langsung grab Discord/Notion channel

### Fase 5 — 5W1H Commitment (25 menit)

Per tim isi singkat:

- **What** — refined idea
- **Why** — user pain point
- **Who** — target user persona
- **When** — milestone di 17 hari
- **Where** — deploy Arbitrum Sepolia
- **How** — stack + ERC standards

Dokumen kickoff ini share balik ke organizer supaya bisa spot tim yang butuh bantuan ekstra.

---

## 📏 Aturan Main Ideathon

Biar produktif:

1. **Nggak ada ide "salah"** — 20 ide di atas seed, hackers boleh fork/merge/pivot habis-habisan
2. **Cek compliance filter dulu** — ide apapun harus tetep lolos 6 disqualifier di atas
3. **Tim max 5, minimal 1** — solo developer boleh tapi compete head-to-head dengan tim. Warning mereka
4. **Anti-duplication rule** — kalau 2 tim mau ambil ide sama, paksa satu tim pivot ke angle beda. Di hackathon kecil ini **diferensiasi = survival**
5. **"Institutional narrative" bias** — juri iExec suka RWA/compliance story. Ide consumer (kategori D) lebih susah menang kecuali demo-nya jawdropping
6. **Workshop attendance lobbying** — tiap tim wajib ada minimal 1 orang di Workshop #2, #3, dan Office Hours. Kehadiran = insider signal ke juri

---

## 📚 Resource Pack

### Official iExec

- 🏁 [Hackathon page (DoraHacks)](https://dorahacks.io/hackathon/vibe-coding-iexec/detail)
- 💬 [Discord — channel Vibe Coding Challenge](https://discord.gg/RXYHBJceMe)
- 📖 [Docs Nox Protocol](https://docs.iex.ec/nox-protocol/getting-started/welcome)
- 🎓 [Hello World journey (wajib sebelum daftar)](https://docs.iex.ec/nox-protocol/getting-started/hello-world)
- 🪄 [Confidential Smart Contract Wizard](https://cdefi-wizard.iex.ec/)
- 🚰 [Confidential Token Demo + Faucet](https://cdefi.iex.ec/)
- 📦 [iExec Nox NPM packages](https://www.npmjs.com/org/iexec-nox?activeTab=packages)
- 🔗 [Semua resource dev iExec](https://linktr.ee/iexec.tech)

### AI Partner (ChainGPT)

- 🤖 [ChainGPT Dev Docs](https://docs.chaingpt.org/)
- 🖥️ [Web3 AI Hub](https://app.chaingpt.org/)
- 💳 Free credits: DM `@vladnazarxyz` di Telegram

### Submission Checklist

```
REPO GITHUB (public):
□ Source code lengkap & open source
□ README install + usage instructions
□ Deployment & setup docs
□ feedback.md di root (WAJIB!)
□ Contract deployed di Arbitrum Sepolia/mainnet, alamat ada di README

FRONTEND:
□ Functional, bukan wireframe
□ Connect wallet works
□ End-to-end flow bisa dicoba judge tanpa mock data

DEMO VIDEO:
□ Max 4 menit
□ Tunjukkan: problem → solution → live demo → tech (Confidential Token + Nox)
□ Upload di YouTube/Loom (public link)

X POST (ini submission formal):
□ Short description
□ Link demo video
□ Link GitHub
□ Tag @iEx_ec
□ Tag @Chain_GPT
□ Paste URL X post di dorahacks submission form

DORAHACKS FORM:
□ Email + Telegram handle (buat klaim prize)
□ Wallet yang dipakai di Hello World journey
□ URL X post
□ Jawab 3 pertanyaan feedback tooling iExec
```

---

## 🤝 Kontribusi

Ada ide baru, koreksi, atau mau share hasil ideathon? DM organizer atau comment di gist ini.

**Good luck, hackers. Go win some RLC. 🏆**
