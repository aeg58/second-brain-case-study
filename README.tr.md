<div align="center">

# 2ndBrain

**Yapay zekâ kodlama oturumlarına hafıza veren — ve o hafızanın doğru olup olmadığını ölçen — kişisel bilgi sistemi**

![Durum](https://img.shields.io/badge/durum-her%20g%C3%BCn%20kullan%C4%B1mda-2e7d32)
![Python](https://img.shields.io/badge/Python-3.9%20·%20yaln%C4%B1z%20standart%20k%C3%BCt%C3%BCphane-3776ab?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-FTS5%20+%20vekt%C3%B6r-003b57?logo=sqlite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Telegram%20botu-417e38?logo=nodedotjs&logoColor=white)
![Sınav](https://img.shields.io/badge/s%C4%B1nav-683%20durum-6e9f18)

Kişisel proje · **Designer & Developer** · [English](README.md)

</div>

> **Bu depo hakkında.** 2ndBrain benim kendi sistemim; kod deposu gizli ve yönettiği bilgi kasası hiçbir
> depoya girmez. Bu vaka çalışması yalnız mimariyi ve ölçümleri anlatır — kasadan hiçbir not, kişi ya da
> kişisel veri burada yer almaz.

---

## Özet

| | |
|---|---|
| **Ne** | İşimi ve notlarımı içeri alan, Türkçe arayan ve ilgili bilgileri her Claude Code oturumuna ekleyen bir Obsidian kasası ve komut satırı aracı (`beyin`) |
| **Girdiler** | Claude Code, Codex ve claude.ai oturumları · proje belgeleri (md, docx, pdf, pptx, xlsx) · WhatsApp dışa aktarımları · Telegram metinleri, sesli notlar ve fotoğraflar |
| **Çıktılar** | Oturum başında çekirdek bağlam kartı, her istemde ilgili notlar, gece derlenen günlük, kaynaklı cevaplar |
| **Ölçülen** (21 Ekim 2026) | Madde düzeyinde, arayıcı başına isabet@5: anahtar kelime %89,5 · vektör %90,2 · **karma %94,7** · istem kancası p50 / p95 = 509 / 695 ms |
| **Kod tabanı** | sınavlar dahil ~34.800 satır Python (yalnız standart kütüphane) · ~2.500 satır Node · 45 komut · 643 Python + 40 Node sınavı · iki ayda 533 commit |

<sub>Kod tabanı sayıları 16 Aralık 2026'da depodan ölçüldü; Python sınav sayısı 17 Aralık 2026'da kaynaktan (sınav fonksiyonu olarak sayıldı), Node sınav sayısı kayıtlı son tam koşudan, 12 Aralık 2026. Arama sonuçları 21 Ekim 2026 ölçümünden.</sub>

---

## Sorun

Birçok projede yapay zekâ ajanlarıyla, çoğu zaman günde birkaç oturumda çalışıyorum. Her yeni oturum
sıfırdan başlıyor: dün verilen kararlar, geçen hafta anlaşılan kurallar ve her projenin bugünkü durumu
yeniden anlatılmak zorunda — ya da ajan tahmin ediyor. "Ajan unutmasın" diye yazılan notlar kimse
okumayana kadar birikiyor; eskimiş bir not ise hiç not olmamasından kötü, çünkü kendinden emin biçimde yanlış.

Tersini istedim: **her bilginin bir kaynağı olduğu tek bir yer**, Türkçe çalışan bir arama, ajanın önüne
yalnız ilgili bilgileri koymanın bir yolu — ve ne sıklıkla doğru olduğunu söyleyen bir sayı.

## Mimari

```mermaid
flowchart LR
    subgraph Server[Linux sunucu · model yok, API anahtarı yok]
      T[Telegram botu<br/>yalnız sahibin kimliği] --> W[Yerel sesten yazıya]
      T --> MK1[Sırları maskele]
      W --> MK1
      MK1 --> G[(Git deposu)]
    end
    G <-->|git eşitleme| V
    subgraph Mac[Dizüstü]
      V[(Kasa<br/>ham · günlük · wiki · çekirdek)]
      I[İçeri alma: oturumlar,<br/>belgeler, sohbetler] --> MK2[Sırları maskele] --> V
      V --> X[Dizin<br/>SQLite FTS5 + vektör]
      X --> H1[Oturum başı kancası<br/>çekirdek kart]
      X --> H2[İstem kancası<br/>ilgili notlar]
      N[Gece derlemesi<br/>claude -p, izinli yollar] --> V
    end
    H1 --> CC[Claude Code oturumu]
    H2 --> CC
```

Sunucu hiçbir modeli ya da anahtarı görmez: yalnız alır, yazıya çevirir, maskeler ve kaydeder. Bütün
akıl yürütme dizüstünde, ona ihtiyaç duyan oturumun içinde olur.

---

## Mühendislik kararları

### 1. Ham kayıt hiç değiştirilmez; geri kalan her şey yeniden üretilebilir

İçeri alınan malzeme `ham/` klasörüne girer, hiç değiştirilmez ve silinmez. Günlükler, konu sayfaları ve
çekirdek kart ondan türetilir; kötü bir özet, aslının ne dediğini tahmin ederek değil yeniden üretilerek
düzeltilir. Gece derlemesi bir konu sayfasına yeni madde eklediğinde madde bir ham ya da günlük kayda bağlanmak zorunda; böyle bir bağlantısı olmayan madde **reddediliyor**. Elle yazılmış sayfalar otomatik denetlenmiyor.

### 2. Kesin işler kodda, yargı modelde

Klasör seçimi, kopya kontrolü, maskeleme, denetim, puanlama ve arama düz Python. Model yalnız sentez
için — gece özetini yazmak için — kullanılıyor. Böylece hattın çoğu sınanabilir kalıyor (643 Python
sınavı, 17 Aralık 2026 sayımı) ve token yalnız değer kattığı yerde harcanıyor.

### 3. Türkçe için kurulmuş arama

Anahtar kelime araması Türkçe katlamalı SQLite FTS5 üzerinde çalışıyor (`İ → i`, `ı → i` küçültmeden önce,
sonra aksanlar atılıyor) ve hafif kök bulma yapıyor; böylece "toplanti" "toplantı"yı, "ILIK" "ılık"ı buluyor.
BM25 ağırlıkları başlıkları ve alt başlıkları öne alıyor; klasör katmanı, geri bağlantı ve tazelik için
çarpanlar var. Yerel bir gömme modeli (llama.cpp ile bge-m3) vektör araması ekliyor ve iki sıralama
Reciprocal Rank Fusion ile birleştiriliyor.

| 189 soruluk ölçüm setinde, 21 Ekim 2026 | Anahtar kelime | Vektör | Karma |
|---|---|---|---|
| İlk 5'te ilgili madde (madde düzeyi) | %89,5 | %90,2 | **%94,7** |

### 4. "Kasada yok" demek, uydurmaktan iyidir

Arama eşleşmesi zayıfsa `beyin ara` bunu söylüyor (*"kasada yeterli kayıt yok"*) ve en yakın notları listeliyor; istem kancası ise zayıf eşleşmeleri eklemek yerine hiçbir şey eklemiyor. Telegram'daki `/sor` yolunda modele tahmin etmek yerine "Beyinde yok." demesi söyleniyor; bu kural kodla zorlanmıyor, ölçülüyor: 19 Ekim 2026 tabanında cevapsız sorularda doğru ret %100, uydurma oranı %5,6. Ölçüm seti tam bunu ölçmek için cevabı kasada **olmayan** sorular
ve yanlış öncüle dayanan sorular içeriyor.

### 5. Ölç, sonra inan

Ölçüm setlerini ayarları hiç görmemiş ayrı bir ajan yazdı: yedi kategoride 189'ar soruluk iki set (tek olgu, çok adımlı,
değişen olgu, cevapsız, bütün resim, kasa gerektirmeyen, merkez kavram), üç şüpheci inceleme turunda
düzeltildi. Her değişiklik taban, sonuç ve kararla birlikte bir deney defterine yazılıyor. İki örnek:

- Karma bağlam, "cevap eklenen bağlamın içinde" oranını ayar setinde %68,8'den %78,3'e çıkardı;
  **bağımsız** bir sette kazanç sürdü (%66,3 → %73,3) — ayarın aşırı uyum yapmadığının kontrolü (18–19 Ekim 2026 ölçümü).
- Bir **hacim sınavı** kasayı maskeli dolgu metinle 10× ve ~16× büyüttü: bağlam doğruluğu %89,4'ten
  %83,1'e indi — canlıda sürpriz değil, ölçülmüş ve kademeli bir düşüş; sıradaki işi o belirliyor (22 Ekim 2026 ölçümü).

### 6. Makineden çıkmadan önce gizlilik

Sırlar, IBAN'lar, kart numaraları (Luhn denetimli), TC kimlik numaraları ve `ANAHTAR=değer` kalıpları,
metin bir modele ulaşmadan ve diske yazılmadan **önce** `[GİZLİ:tür]` ile değiştiriliyor. Gizli diye
sınıflanan içerik otomatik bağlama hiç girmiyor. Eklenen notlar *talimat değil veri* diye etiketlenip
sarılıyor. Bir CI işi — "kasasızlık kapısı" — kod deposunda tek bir kasa dosyası belirirse düşüyor.

### 7. Gözetimsiz ajan yalnız izin verilene dokunabilir

Gece derlemesi `claude -p`'yi yalnız okuma/yazma araçlarıyla, ağsız ve izin atlatmadan çalıştırıyor.
Bittiğinde izinli yolların dışındaki her değişiklik karantinaya kopyalanıp git ile geri alınıyor.
Kurallara ya da çekirdek dosyalara dokunan değişiklikler öneri olarak düşüyor; kabul ya da ret bende.

---

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| Çekirdek | Python 3.9, yalnız standart kütüphane (FTS5'li sqlite3, argparse, unittest) |
| Arama | SQLite FTS5 · yerel gömme (bge-m3, llama.cpp, OpenAI uyumlu uç) · Reciprocal Rank Fusion |
| Ajanlar | Claude Code kancaları (SessionStart, UserPromptSubmit), gece derlemesi için `claude -p` |
| Yakalama | Node ile Telegram botu (bağımlılıksız), yerel sesten yazıya, WhatsApp / belge / oturum içe aktarıcıları |
| İşletim | macOS launchd (gece ve dönemsel işler), sunucuda Docker ve systemd, git eşitleme, CI kapısı |

## Rolüm

Uçtan uca tasarlayıp geliştirdim ve her gün kullanıyorum: kasa yapısı ve kuralları, içeri alma ve
maskeleme hattı, Türkçe arama ve karma sıralama, Claude Code kancaları, sunucu tarafı ve hangi
değişikliğin kalacağına karar veren ölçüm setleri ile deney defteri.

## Bu depoda olmayanlar

Kasanın kendisi, oradaki hiçbir not, kişi, konuşma ya da belge ve sunucu ayrıntıları.
