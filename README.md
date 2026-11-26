# BİLMAT

Ders dağıtım ve haftalık ders programı hazırlama programı. Kuralları siz koyarsınız, programı BİLMAT kurar, kararı yine siz verirsiniz.

[![Son sürüm](https://img.shields.io/github/v/release/nevkop/bilmat-surumler?label=son%20s%C3%BCr%C3%BCm&color=4f46e5)](https://github.com/nevkop/bilmat-surumler/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bit)-0078D6?logo=windows&logoColor=white)](https://github.com/nevkop/bilmat-surumler/releases/latest)
**[Son sürümü indir](https://github.com/nevkop/bilmat-surumler/releases/latest)** · [Tüm sürümler](https://github.com/nevkop/bilmat-surumler/releases)

---

## Neden BİLMAT?

Ders dağıtımı, okulda en çok emek isteyen işlerden biridir. BİLMAT bu işi saatlerden dakikalara indirmek için yapıldı.

### Deneme-yanılma değil, matematiksel arama

BİLMAT dersleri tek tek deneyip yerleştirmez. Bütün kuralları birlikte ele alan bir optimizasyon motoruyla çalışır. İlk geçerli program çoğu zaman saniyeler içinde çıkar, süre boyunca iyileşir. Kurallar birbiriyle çelişiyorsa bunu gösterir ve hangi kuralların çatıştığını Türkçe söyler.

### Kuralları yarıştırmaz, önceliklendirir

Her kural aynı önemde değildir. Her kurala ve isteğe dört önem derecesinden birini verirsiniz:

| Önem | Ne için | Program nasıl davranır |
|---|---|---|
| **Kesin** | Okulun resmî düzeni, belgeli resmî engeller, görevlendirme günleri | Hiçbir koşulda çiğnenmez. |
| **Yüksek** | İdarenin kabul ettiği özel mazeret | Kesin kurallardan sonra ilk karşılanan istektir. |
| **Orta** | Öğretmenin "1. öncelik" olarak işaretlediği kişisel istek | Mümkün olduğunca karşılanır. |
| **Düşük** | Diğer kişisel tercihler | Yer kaldıkça karşılanır. |

Program önce okulun düzenini korur, sonra önemli mazeretleri karşılar, tercihleri en sona bırakır.

### "Neden olmadı?" sorusunun cevabı

Karşılanmayan bir istek için program tahmin yürütmez. İsteğin hangi kurallarla çakıştığını gösterir ya da isteğin kesin kurallarla çelişmediğini, yalnız öncelik dengesi yüzünden karşılanmadığını söyler. Öğretmene gerekçeyle dönebilirsiniz; körlemesine ders sürüklemek gerekmez.

### Emeğiniz korunur

Kilitlediğiniz dersler yerinde kalır, rötuşta yalnız gereken dersler oynar. Her dağıtım yeni bir sürüm olarak saklanır; eski programınız kaybolmaz, istediğiniz an önceki sürüme dönebilirsiniz.

---

## Ekran görüntüleri

<table>
  <tr>
    <td width="33%"><a href="ekranlar/01-cizelgeler.png"><img src="ekranlar/01-cizelgeler.png" alt="Haftalık çizelgeler ve kilitli dersler" width="100%"></a></td>
    <td width="33%"><a href="ekranlar/02-dagitim-on-kontrol.png"><img src="ekranlar/02-dagitim-on-kontrol.png" alt="Dağıtım ayarları ve ön kontrol" width="100%"></a></td>
    <td width="33%"><a href="ekranlar/03-ders-gorevlendirme.png"><img src="ekranlar/03-ders-gorevlendirme.png" alt="Ders görevlendirme ve nöbetçi havuzu" width="100%"></a></td>
  </tr>
  <tr>
    <td width="33%"><a href="ekranlar/04-isi-haritasi.png"><img src="ekranlar/04-isi-haritasi.png" alt="Kısıt ve sıkışıklık ısı haritası" width="100%"></a></td>
    <td width="33%"><a href="ekranlar/05-derslik-tablosu.png"><img src="ekranlar/05-derslik-tablosu.png" alt="Derslik haftalık tablosu" width="100%"></a></td>
    <td width="33%"><a href="ekranlar/06-neden-olmadi.png"><img src="ekranlar/06-neden-olmadi.png" alt="Neden olmadı? açıklaması" width="100%"></a></td>
  </tr>
</table>

Görüntülerdeki okul, öğretmen ve idareci adları uydurmadır.

---

## Dağıtımdan önce ve sonra: günlük okul işleyişi

**Ön kontrol.** Dağıtımdan önce imkânsız durumları (sığmayan ders, çelişen kural, olası saati çok az kalan ders) saniyeler içinde gösterir. Kural değiştirdikçe tekrar bakabilirsiniz.

**Kısıt / sıkışıklık ısı haritası.** Her gün ve saat için kaç öğretmenin kapalı olduğunu ya da o saati istemediğini gösterir. Koyu hücreler dağıtımın sıkıştığı saatlerdir; istekleri toplarken nereye yük bindiğini önceden görürsünüz.

**Rötuş araçları.** Çizelgede dersi sürükleyip bırakırsınız; bırakmadan önce hangi saatin boş, hangisinin kural çiğnediği renkle gösterilir. "Kural ihlallerini düzelt" yalnız Kesin ve Yüksek kural ihlallerini en az değişiklikle onarır. "Pencere azalt" boş saatleri toplar; tek öğretmen için ya da bütün programda çalışır.

**Ders Görevlendirme.** Gelmeyen öğretmenleri seçersiniz; o günkü dersleri saat saat bir tabloda çıkar. Nöbetçi öğretmen kartını dersin hücresine bırakarak görevlendirirsiniz. Çakışan atama yapılmaz, ay içinde kimin kaç görev aldığı tutulur, günün çizelgesi PDF olarak alınır.

**Derslik ve atölye takibi.** Her dersliğin ve atölyenin haftalık doluluğu öğretmen ve sınıf programıyla aynı ekranda görünür; aynı saatte iki dersin aynı mekâna düşmesi önlenir.

**MEBBİS aktarımı.** Öğretmen listesini MEBBİS'ten kopyalayıp yapıştırarak ya da Excel dosyasından alırsınız; uygulamadan önce önizlenir.

**Çıktılar.** Öğretmen, sınıf ve derslik/atölye el programları, çarşaf listeler, gün bazlı çizelge, nöbet çizelgesi, branş ders yükü, öğretmen istek formu ve istek raporu; PDF ya da Excel. Programları öğretmenlere e-postayla da gönderebilirsiniz.

---

## Kurulum

1. [Son sürüm sayfasından](https://github.com/nevkop/bilmat-surumler/releases/latest) `BILMAT-Kurulum-<sürüm>.exe` dosyasını indirin.
2. Dosyayı çalıştırın. Kurulumu yalnız kendi hesabınız için ya da bilgisayardaki tüm kullanıcılar için yapabilir, kurulum klasörünü değiştirebilirsiniz.
3. Program ilk açılışta deneme süresiyle başlar.

**Windows SmartScreen uyarısı.** Kurulum dosyası henüz kod imzası taşımadığı için Windows "Bilgisayarınız korundu" uyarısı gösterebilir. Dosyayı bu sayfadan indirdiyseniz **Ek bilgi → Yine de çalıştır** ile devam edebilirsiniz.

**Veriler bilgisayarınızda kalır.** Okul verileri, öğretmen adları ve TC kimlik numaraları yalnız kurulu olduğu bilgisayarda tutulur; hiçbir sunucuya gönderilmez. Program internet bağlantısını yalnız güncelleme denetimi ve sizin başlattığınız e-posta gönderimi için kullanır. İnternetsiz bilgisayarlarda güncelleme denetimi kapatılabilir.

**Güncelleme.** Yeni sürüm çıktığında program haber verir; ayara göre siz onaylayınca ya da arka planda indirir. Yalnız değişen kısımlar indirilir (fark yaması), bu yüzden güncellemeler küçüktür. Kurulumdan önce verilerinizin yedeği kendiliğinden alınır; program kapanır, yeni sürüm kurulur ve yaklaşık bir dakika içinde yeniden açılır.

---

## İletişim ve lisans

- Görüş, öneri ve destek: `nevzatkoparan@hotmail.com`
- Lisans: `Copyright (c) 2026 Nevzat Koparan. Tüm hakları saklıdır.`
