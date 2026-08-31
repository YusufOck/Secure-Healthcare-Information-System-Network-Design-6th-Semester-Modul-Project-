# Secure Healthcare Information System Network Design

![Network Topology](image_3bbf8c.png)

## Proje Özeti
Bu proje, modern bir hastane veya sağlık kuruluşu için tasarlanmış kapsamlı ve güvenli bir ağ mimarisini simüle etmektedir. Cisco Packet Tracer üzerinde geliştirilen bu sistem; ağ segmentasyonu, güvenlik duvarı (firewall) kuralları, IPSec VPN bağlantıları ve IoT cihazlarının entegrasyonu gibi kritik ağ güvenliği bileşenlerini içermektedir. Temel amaç, hasta verilerinin (EHR) güvenliğini sağlarken, tıbbi personel, yöneticiler, misafirler ve IoT cihazları için kesintisiz ve izole bir ağ altyapısı sunmaktır.

## Ağ Mimarisi ve Topoloji (Network Zones)

Sistem, güvenliği ve performansı artırmak amacıyla mantıksal ve fiziksel olarak çeşitli bölgelere (zones) ayrılmıştır:

*   **Hospital Security Edge (Güvenlik Sınırı):** Cisco ASA Firewall üzerinden dış ağ ve iç ağ arasındaki trafiği denetler. NAT, ACL (Erişim Kontrol Listeleri) ve IPSec VPN yapılandırmalarını barındırır.
*   **DMZ / Server Zone (Alt Ağ: 172.16.50.0/24):** Dışarıdan kısıtlı erişime açık olan Randevu Portalı (Appointment Portal Server) ve iç ağdan erişilen Elektronik Sağlık Kayıtları (EHR Server) bu bölgededir.
*   **Core / Distribution Layer:** Inter-VLAN yönlendirme (routing) işlemlerini gerçekleştirir ve ASA Firewall'a OSPF protokolü üzerinden bağlanır.
*   **Remote & Lab Site:** Uzak laboratuvar birimi, hastane merkezine güvenli bir IPSec VPN tüneli üzerinden bağlanır.

### VLAN Yapılandırmaları
Ağ trafiğini izole etmek için aşağıdaki VLAN'lar oluşturulmuştur:
*   **VLAN 10 - Administration (Yönetim):** Hastane idari personelinin bilgisayar, tablet ve telefonlarını içerir. Yönetimsel (Management) cihazlara SSH erişimi kısıtlanmıştır.
*   **VLAN 20 - Medical Staff (Tıbbi Personel):** Doktor ve hemşirelerin cihazlarını barındırır. EHR sunucusuna, IoT cihazlarına ve Uzak Laboratuvar (Remote Lab) VPN ağına erişim yetkileri vardır.
*   **VLAN 30 - Medical IoT (Tıbbi Nesnelerin İnterneti):** Kalp monitörü (Heart Monitor), MRI, sıcaklık sensörleri ve akıllı kameralar gibi tıbbi cihazları içerir. Güvenlik amacıyla bu cihazların internet erişimi tamamen engellenmiştir.
*   **VLAN 40 - Guest WiFi (Misafir Ağı):** Ziyaretçiler için ayrılmış ağdır. İç ağa (Internal Network) erişimleri tamamen engellenmiş olup, DHCP üzerinden IP alarak yalnızca izole bir Edge Router üzerinden internete çıkabilirler.
*   **VLAN 99 - Management (Yönetim Ağı):** Ağ cihazlarının yönetimi için ayrılmıştır. Switch ve router'lara SSH erişimi yalnızca bu VLAN'da bulunan yetkili `Mgmt_PC` üzerinden yapılabilir.

## Uygulanan Güvenlik Politikaları
*   **Sıfır Güven (Zero Trust) Yaklaşımı:** Her VLAN kendi içerisinde izole edilmiştir. Sadece yetkili VLAN'lar (Örn: VLAN 20) kritik veri sunucularına erişebilir.
*   **IoT İzolasyonu:** Tıbbi IoT cihazlarının dış dünya ile bağlantısı kesilerek siber saldırı (botnet, ransomware) riski minimize edilmiştir.
*   **VPN Tünelleme:** Hassas laboratuvar verilerinin aktarımı için Remote Lab ve merkez hastane arasında site-to-site IPSec VPN kullanılmıştır.
*   **Erişim Kontrolü (ACL):** Misafir ağının (Guest WiFi) hastane iç kaynaklarına erişimi donanımsal router seviyesinde engellenmiştir.

## Kullanılan Teknolojiler ve Protokoller
*   **Yazılım:** Cisco Packet Tracer
*   **Güvenlik:** Cisco ASA Firewall, IPSec VPN, Access Control Lists (ACL)
*   **Yönlendirme (Routing):** OSPF, Inter-VLAN Routing (Router-on-a-Stick veya Layer 3 Switch)
*   **Ağ Hizmetleri:** NAT, PAT, DHCP, DNS, SSH
*   **Cihazlar:** Cisco Router'lar, Layer 2 / Layer 3 Switch'ler, Access Point'ler, IoT Sensörleri/Cihazları, Sunucular.

## Kurulum ve Kullanım
1.  Bilgisayarınızda **Cisco Packet Tracer**'ın güncel sürümünün yüklü olduğundan emin olun.
2.  Depoyu bilgisayarınıza klonlayın veya indirin.
3.  `Modul Projesi .pkt` dosyasını Cisco Packet Tracer ile açın.
4.  Proje detayları, IP adresleme tabloları ve ağ gereksinimleri için `Secure Healthcare Information System.docx` belgesini inceleyebilirsiniz.
5.  Farklı VLAN'lardaki PC'lerden ping atarak veya web tarayıcılarını kullanarak (EHR Server, Randevu Portalı) erişim kısıtlamalarını test edebilirsiniz.
