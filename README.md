# Yapay Zekâ Destekli Dijital Trafik Kazası Tutanak Sistemi — Tıklanabilir Prototip

İstanbul Sabahattin Zaim Üniversitesi · Bilgisayar Mühendisliği · BIM 441 Bitirme Çalışması I (2026–2027 Güz)

**Ekip:** Betül Duymaz, Reyyan Genç, Dila Güneş, Ahmet Yusuf Kum, Ömer Sarıtemur
**Danışman:** Dr. Öğr. Üyesi Ayşenur Topbaş

Bu sayfa, maddi hasarlı trafik kazasında iki sürücünün tutanağı telefondan tamamlamasını gösteren tıklanabilir bir prototiptir:

1. Poliçe yükleme ve yapay zekâ ile alan çıkarımı
2. QR kod ile karşı sürücüyle eşleşme
3. Sesli beyan → yapılandırılmış beyan → kural motoruyla çelişki ve ihlal önerisi
4. Kaza tipine göre kroki şablonu
5. 12 maddelik standart tutanak ve iki taraf onayı
6. Yol yardım (tek buton)

**Gerçek / simülasyon:** Poliçe alanları, Python hattımızın iki gerçek poliçeden ürettiği çıktıdır; bu web sürümünde tüm kişisel veriler (TCKN, plaka, şasi no, poliçe no, ad) tamamen maskelenmiştir. Çelişki ve ihlal önerisi, Python kural motorundaki kurallarla aynı mantıkla hesaplanır. QR eşleşme, ses kaydı, onay ve yol yardım adımları örnek verilerle simüle edilmiştir.

Tek dosyalık statik bir sayfadır (`index.html`); GitHub Pages ile yayınlanır.
