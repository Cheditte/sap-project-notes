# SAP proje notları

[English](README.en.md) · [Ali Emre Altuntaş’ın portföyü](https://aliemrealtuntas.com/)

Bu notlarda finans, depo, satın alma ve insan kaynakları ekipleriyle çalışırken SAP’de çözdüğüm sorunları anlatıyorum. Her örnekte kullanıcının yaptığı işe ve benim geliştirdiğim ya da uyarladığım bölüme odaklandım.

## İş birimleriyle geliştirdiğim uygulamalar

| Proje | Kullanıcı ne yapabiliyor? | Benim katkım |
| --- | --- | --- |
| Finans Bilgi Sistemi · SAP FI | Finans ekibi banka hesaplarını, hareketleri ve toplam bakiyeyi tek ekrandan inceliyor. | Hesap ve hareket ekranını geliştirdim. MT940 ekstrelerini okuyup banka hareketlerini FI kayıtlarıyla karşılaştıran mutabakat üzerinde çalıştım. |
| Çevrim içi tahsilatlar · SAP FI | Finans ekibi ödeme sisteminden gelen tahsilatı SAP’deki muhasebe kaydıyla takip ediyor. | Ödeme sistemiyle SAP arasındaki entegrasyonu geliştirip tahsilatların muhasebeleştirilmesini otomatikleştirdim. |
| El terminaliyle adresler arası transfer · SAP WM | Depo çalışanı kaynak ve hedef depo adresini el terminalinde seçerek stok aktarımı yapıyor. | Depodaki bu işlem için el terminaline uygun Fiori/SAPUI5 ekranını geliştirdim. |
| Satın alma onayları · SAP MM | Satın alma talebi ve sipariş, belgenin tabi olduğu kurala göre ilgili onay kademelerinden geçiyor. | Her iki belge türü için onay stratejilerini uyarladım. |
| Kurumiçi Portal · SAP HCM | Çalışanlar izin başvurusu, zimmet teslim ve iadesi ile envanter sorgusuna aynı portaldan erişiyor. | BSP ve Fiori ile bu işlemler için çalışanların kullandığı ekranları geliştirdim. |
| Proje takvimleri · SAP PS ve Microsoft Project Server | Proje ekibi planlama aracındaki takvim bilgilerini SAP’de de kullanabiliyor. | Proje takvimi verilerini iki sistem arasında aktaran ve tutarlılığını kontrol eden entegrasyonu geliştirdim. |

## Entegrasyonlardan örnekler

- **Jira ve Slack.** SAP talebinden Jira’da takip edilebilir bir iş kaydı oluşturdum. Slack onay akışında kullanıcı kart üzerindeki kararıyla SAP’deki talebi sonuçlandırabiliyor. [Jira](https://aliemrealtuntas.com/tr/projeler/jira/) · [Slack](https://aliemrealtuntas.com/tr/projeler/slack/)
- **WhatsApp.** SAP’de hazırlanan bir PDF’yi WhatsApp üzerinden ileten ve alıcının yanıtını SAP’ye geri taşıyan akışı geliştirdim. [WhatsApp örneği](https://aliemrealtuntas.com/tr/projeler/whatsapp/)
- **Microsoft 365.** Microsoft Graph üzerinden SAP’den e-posta gönderme, Teams toplantısı oluşturma ve SharePoint dosyalarına erişme işlemlerini ayrı modüller hâlinde hazırladım. [Microsoft Graph örneği](https://aliemrealtuntas.com/tr/projeler/graph/)
- **Active Directory ve LDAP.** SAP’de açık kalmış kullanıcıları dizinde devre dışı bırakılan hesaplarla karşılaştıran rapor ve şirket hesabıyla portal girişini doğrulayan bir bileşen geliştirdim. [Hesap karşılaştırması](https://aliemrealtuntas.com/tr/projeler/directory/) · [Portal girişi](https://aliemrealtuntas.com/tr/projeler/ldap/)

## Kaynak kodu ve kurulum rehberi açık olan projeler

### SAP HCM · SGK Vizite

[![SGK istirahat raporunun SAP devamsızlık kaydıyla ilişkisini gösteren proje kapağı.](https://raw.githubusercontent.com/Cheditte/abap-sgk-vizite/main/docs/img/vizite-cover.png)](https://github.com/Cheditte/abap-sgk-vizite/blob/main/WALKTHROUGH.tr.md)

İK ekibi SGK istirahat raporlarını inceler, SAP’deki devamsızlık kayıtlarıyla karşılaştırır ve işveren bildirimini hazırlar. Deneme bilgileriyle SAP’den SGK’ya bağlantıyı kontrol ettim. Gerçek işveren hesabıyla rapor alma, devamsızlık kaydetme ve bildirim gönderme henüz doğrulanmadı.

[Ekranlı rehber](https://github.com/Cheditte/abap-sgk-vizite/blob/main/WALKTHROUGH.tr.md) · [Kaynak kodu](https://github.com/Cheditte/abap-sgk-vizite)

### Diğer açık kaynak araçlar

| Proje | Hangi iş için kullanılabilir? |
| --- | --- |
| [TCMB döviz kurları](https://github.com/Cheditte/abap-tcmb-rates) | TCMB’nin yayımladığı kurları SAP’deki değerlerle karşılaştırıp seçilen kurları kaydetmek için. |
| [SAP gelen kutusu](https://github.com/Cheditte/abap-imap-inbound) | IMAP posta kutusuna gelen iletileri ve eklerini SAP içinde işlemek için. |
| [Netgsm SMS](https://github.com/Cheditte/abap-sms-netgsm) | SAP’den SMS hazırlamak ve gönderim öncesinde alıcıları, parça sayısını ve tahmini kredi kullanımını görmek için. |
| [Mükerrer iş ortağı kontrolü](https://github.com/Cheditte/abap-partner-duplicates) | Olası mükerrer müşteri ve tedarikçi kayıtlarını bulup eşleşen alanları incelemek için. |
