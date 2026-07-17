# Discover Antalya — Baia Salima Kemer Hotel

Baia Salima Kemer Hotel misafirleri için hazırlanan çok dilli (TR/EN/DE/RU) sürdürülebilir
turizm bilgilendirme sitesi. GSTC (Küresel Sürdürülebilir Turizm Konseyi) kriterleri
doğrultusunda misafirleri gezi rehberi, doğa/yaban hayatı, tarihi alan kuralları,
plaj kuralları, yöresel mutfak ve kurumsal politikalar konusunda bilgilendirir.

## Yapı

- `index.html` — ana site (bağımsız, çerçeve gerektirmez)
- `content.js` — dört dildeki tüm metin içeriği
- `policies-{tr,en,de,ru}.js` — kurumsal politika metinleri
- `admin.html` — fotoğraf ve rapor PDF'lerini yönetim paneli (aşağıya bakın)
- `assets/` — logo, fotoğraflar (`assets/img/`) ve sürdürülebilirlik raporu PDF'i

## Yönetim paneli (`admin.html`)

Yayındaki sitede `/admin.html` adresinden açılır. Fotoğrafları ve rapor PDF'lerini
doğrudan bu depoya commit'ler; GitHub Pages ~1 dakikada yeniden yayınlar.

Kurulum: GitHub → Settings → Developer settings → **Fine-grained tokens** → yalnızca bu
depo, izin **Contents: Read and write**. Token yalnızca tarayıcıda (localStorage) saklanır,
depoya/siteye yazılmaz.

## Fotoğraflar

Gezi kartlarından bazıları Wikimedia Commons fotoğrafı kullanır; `assets/img/<slot-id>.webp`
konumuna kendi fotoğrafınızı koyarsanız (veya panelden yüklerseniz) sizinki öncelik kazanır.
