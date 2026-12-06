<p align="center"><img src="docs/logo.svg" width="160" alt="ThePanzer logo"></p>

<h1 align="center">Panzer Agent</h1>

<p align="center"><b>Kick sadakat ödülleriyle, davetli arkadaşların PC'sinde canlı CS2 efektleri.</b></p>

> **Kaynak kod private'tır.** Bu repo yalnızca bir vitrindir: kod, exe veya medya içermez. Tüm hakları saklıdır (bkz. [LICENSE](LICENSE)).

## Ne yapıyor?

ThePanzer'ın Kick yayınında izleyiciler kanal puanıyla ödül alır. Panzer Agent, bu ödülleri yayına **davet edilmiş** arkadaşların kendi bilgisayarında CS2 içi efektlere çevirir. İzleyici ödülü alır, birkaç saniye içinde arkadaşın oyununda etkisi görülür.

Örnek efektler:

| Efekt | Ne olur? |
|-------|----------|
| WASD engelle | Kısa süre hareket tuşları çalışmaz |
| Ateş edemez (noshoot) | Birkaç saniye silah ateşlenmez |
| Jumpscare | Ekranda ani korku görseli ve ses |
| Flashbang | Ekran beyaza boğulur |
| Periskop | Görüş dar bir dürbüne iner |
| Crosshair / hassasiyet | Nişangah kaybolur, fare hassasiyeti bozulur |
| Bıçak çek / silahı at / reload | Tek seferlik oyun içi komut |
| Zıpla, zıplama spam, ateş spam, helikopter | Kısa süreli kontrol karmaşası |
| Oyundan çık | Oyuncu oyundan atılır (en pahalı ödül) |

## Akış

```mermaid
flowchart LR
    A[Kick izleyicisi<br/>sadakat ödülü alır] --> B[ThePanzer Bot]
    B --> C[ThePanzer Site API]
    C --> D[Gerçek zamanlı<br/>yayın kanalı]
    D --> E[Panzer Agent<br/>arkadaşın PC'si]
    E --> F[CS2<br/>efekt oynar]
    G[Admin paneli<br/>onay ve Kes] -.-> C
```

## Güvenlik ve onay modeli

Agent başkasının bilgisayarında çalıştığı için güvenlik ilk tasarım kararıdır:

- **Sadece davetliler.** Agent herkese açık dağıtılmaz. Katılım sayfası yalnızca davet edilmiş hesaplara görünür.
- **Admin onayı.** Her katılım isteğini yayıncı onaylar ve süreyi seçer: **1 saat**, **3 saat** veya **yayın boyunca**. Süre bitince oturum kendiliğinden kapanır.
- **Tek kullanımlık kod.** Arkadaş agent'a sadece kendisine verilen, bir kez geçerli kodu girer. Agent içinde gizli anahtar yoktur.
- **Kes butonu.** Hem yayıncı panelinde hem agent penceresinde. Tıklandığı an bağlantı kopar ve tüm efektler durur.
- **Varsayılan olarak kapalı (disarmed).** Oyun ayarları agent bağlı değilken etkisizdir. Agent kapanırken ve açılırken her şeyi güvenli duruma geri alır.
- **Sadece maç içinde.** Efektler yalnızca oyuncu maçtayken ve hayattayken çalışır; tuş efektleri sadece CS2 öndeyken.
- **Anti-cheat kontrolü.** FACEIT veya ESEA anti-cheat servisi çalışıyorsa agent hiçbir şey yapmaz. Bellek okuma, enjeksiyon veya oyun dosyası değiştirme yoktur.
- **Medya diske yazılmaz.** Ses ve görseller oturum başında belleğe indirilir.

## Teknoloji

- **Panzer Agent:** C#, .NET Framework 4.8, WinForms + WPF overlay (tek, küçük exe)
- **CS2 entegrasyonu:** Game State Integration ve oyunun kendi config sistemi
- **Site:** Next.js (App Router), TypeScript, PostgreSQL, gerçek zamanlı broadcast
- **Bot:** Node.js + Python, Kick ödül olaylarını dinler

## Durum

Kişisel bir yayın projesidir. Ticari bir ürün değildir, indirme veya kurulum sunulmaz.

---

## English

**Panzer Agent** turns Kick loyalty-point rewards from ThePanzer's stream into live CS2 effects on the PCs of **invited** friends (block WASD, no-shoot, jumpscare, flashbang, quit match and more).

Safety model: invite-only, every session approved by the streamer for 1 h, 3 h or the whole stream, single-use join code, an instant **Kill** button on both sides, disarmed by default, effects only while in a live match, and the agent refuses to run while FACEIT/ESEA anti-cheat is active. No memory reading, injection or game-file patching.

Stack: C# / .NET Framework 4.8 desktop agent, Next.js + PostgreSQL site with realtime broadcast, Node.js/Python bot.

**The source code is private.** This repository is a showcase only. Copyright (c) 2026 ThePanzer. All Rights Reserved.
