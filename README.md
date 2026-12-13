<div align="center">

```text
  ███████╗███╗   ███╗███╗   ██╗██╗██╗   ██╗███████╗████████╗
  ██╔════╝████╗ ████║████╗  ██║██║╚██╗ ██╔╝██╔════╝╚══██╔══╝
  █████╗  ██╔████╔██║██╔██╗ ██║██║ ╚████╔╝ █████╗     ██║   
  ██╔══╝  ██║╚██╔╝██║██║╚██╗██║██║  ╚██╔╝  ██╔══╝     ██║   
  ███████╗██║ ╚═╝ ██║██║ ╚████║██║   ██║   ███████╗   ██║   
  ╚══════╝╚═╝     ╚═╝╚═╝  ╚═══╝╚═╝   ╚═╝   ╚══════╝   ╚═╝   
       K R İ T İ K   S İ S T E M L E R   M Ü F R E D A T I  
```

# 🛡️ Emniyet-Kritik Sistemler Müfredatı & Mühendislik El Kitabı
### *Safety-Critical Systems Engineering, Architecture & Certification Bible*

**Havacılık (Aerospace) · Savunma (Defense) · Uzay (Space) · Otonom Otomotiv (Automotive) · Raylı Sistemler (Rail)**

[![CI Status](https://img.shields.io/badge/CI-Passing-2ea44f.svg?style=for-the-badge&logo=githubactions&logoColor=white)](#)
[![Systems](https://img.shields.io/badge/Systems-ARP4754B_%7C_ISO_26262-6f42c1.svg?style=for-the-badge)](#)
[![Safety](https://img.shields.io/badge/Safety-ARP4761A_%7C_MIL--STD--882E-d73a49.svg?style=for-the-badge)](#)
[![Software](https://img.shields.io/badge/Software-DO--178C_(DAL_A)_%7C_DO--333-0366d6.svg?style=for-the-badge)](#)
[![Hardware](https://img.shields.io/badge/Hardware-DO--254_%7C_DO--160G-f66a0a.svg?style=for-the-badge)](#)
[![CyberSecurity](https://img.shields.io/badge/Security-DO--326A_%7C_ISO_21434-e11d48.svg?style=for-the-badge)](#)
[![RTM Audit](https://img.shields.io/badge/RTM_Audit-100%25_Verified-success.svg?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<br/>

> *"Emniyet, bileşenlerin tek başlarına ne kadar kusursuz çalıştığıyla değil; bu bileşenlerin birbirleriyle, operatörle ve çevreyle nasıl etkileşime girdiğiyle ilgilidir. Bir sistem, onu oluşturan en zayıf halkanın tasarımı ve izlenebilirliği kadar emniyetlidir."*  
> — **Prof. Dr. Nancy Leveson**, *MIT Sistem Emniyeti Laboratuvarı*

---

### 📌 Hızlı Navigasyon Haritası
[🎯 Manifesto](#-giriş-ve-müfredat-manifestosu) • [📐 10⁻⁹ Matematiği](#-matematiksel-emniyet-temelleri-10-9-kuralı) • [🗺️ V-Model](#️-v-model-ve-yaşam-döngüsü-mimarisi) • [📚 10 Temel Modül](#-kapsamlı-müfredat-modülleri-10-ana-eksen) • [🏛️ Mimari Paternler](#-emniyet-odaklı-mimari-paternler-ve-karar-matrisi) • [⚡ 10 Ölümcül Kodlama Hatası](#-emniyet-kritik-yazılımlarda-10-ölümcül-günah-misra-c2012) • [🔬 2 Çalışan Örnek Vaka](#-çalışan-mühendislik-vaka-incelemeleri-c99--python) • [💥 Tarihsel Kazalar](#-tarihten-İbretlik-5-büyük-emniyet-kritik-facia) • [🧠 10 Mülakat Sorusu](#-emniyet-mühendisliği-teknik-mülakat-soruları-ve-cevapları) • [📋 SOI Denetimleri](#-sertifikasyon-denetim-aşamaları-soi-1---soi-4) • [🛠️ Otomasyon Laboratuvarı](#️-uygulama-laboratuvarı-rtm-nicel-fta-mcdc--misra-otomasyonu)

---

</div>

## 🎯 Giriş ve Müfredat Manifestosu

Hatanın telafisinin olmadığı; bir yazılım istisnasının (*Unhandled Exception*), donanımsal tekil parçacık devrilmesinin (*SEU - Single Event Upset*) veya bellek taşmasının **can kaybına, devasa maddi yıkımlara ve çevresel felaketlere** yol açabileceği sistemlere **Emniyet-Kritik (Safety-Critical) Sistemler** denir.

Geleneksel yazılım ve donanım geliştirme paradigmalarında "Hızlı hareket et ve bir şeyleri boz" (*Move fast and break things*) anlayışı geçerliyken; emniyet-kritik sistemlerde geçerli tek yasa vardır:  
**"Doğru tasarlandığını öngör, emniyet sınırlarını kanıtla, her satırın varoluş nedenini geriye doğru izle (Bi-directional Traceability) ve sıfır hata toleransıyla doğrula."**

Bu açık kaynaklı müfredat ve mühendislik el kitabı; havacılık (**DO-178C, DO-254, DO-160G, DO-326A, DO-330/331/333, ARP4754B, ARP4761A**), savunma (**MIL-STD-882E, MIL-STD-1553B**), otonom otomotiv (**ISO 26262, ISO 21448 SOTIF, ISO/SAE 21434**), uzay (**ECSS**) ve raylı sistemler (**EN 50128**) alanında çalışan veya uzmanlaşmak isteyen mühendisler için yapılandırılmış uçtan uca bir başvuru kaynağı ve çalışan doğrulama laboratuvarıdır.

---

## 📐 Matematiksel Emniyet Temelleri: $10^{-9}$ Kuralı

Sivil havacılıkta (FAA 14 CFR § 25.1309 ve EASA CS-25.1309) en kritik fonksiyonların (Catastrophic / DAL A) başarısızlık olasılığı **$10^{-9}$/uçuş saati** olarak sınırlandırılmıştır.

```mermaid
graph LR
    subgraph FILO ["Küresel Havacılık Filo Modeli"]
        A["Filo Operasyon Süresi<br/>10^7 saat/yıl"]
        B["Hava Aracı Ömrü<br/>~30 Yıl (10^8 saat)"]
    end
    subgraph ARTIK_RISK ["Risk Paylaşımı"]
        C["Kritik Arıza Modu Sayısı<br/>~100 Bağımsız Sistem"]
        D["Hedef Güvenilirlik Sınırı<br/>P < 10^-9 / uçuş saati"]
    end
    A --> D
    B --> D
    C --> D

    classDef dark fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff;
    class A,B,C,D dark;
```

### Neden Test Ederek Kanıtlayamazsınız?
Bir sistemin hata olasılığının $10^{-9}$ olduğunu sadece kara kutu testleriyle (Black-box testing) %95 güven aralığında istatistiksel olarak kanıtlamak için yaklaşık **$3 \times 10^{9}$ saat (3 milyar saat)** kesintisiz test koşturmanız gerekir.  
$$3 \times 10^9 \text{ saat} \approx 342.465 \text{ Yıl!}$$
Bu fiziksel ve zamansal olarak imkansızdır. Bu sebeple emniyet-kritik sistemlerde sertifikasyon **"sonradan test etmeye"** değil; **"baştan hata yapmayı engelleyen süreç güvencesine (Process Assurance), matematiksel ispatlara (Formal Methods - DO-333) ve mimari yedekliliğe (Architectural Redundancy)"** dayanır.

---

## 🗺️ V-Model ve Yaşam Döngüsü Mimarisi

Emniyet-kritik sistemlerin omurgasını teşkil eden V-Model; sol kanatta tehlike analizlerinden kaynak koda iner, sağ kanatta ise MC/DC ve HIL entegrasyonuyla sertifikasyona tırmanır.

```mermaid
flowchart TD
    subgraph SOL_KANAT ["Tasarım & Dekompozisyon (ARP 4754B / DO-178C / DO-254 / DO-326A)"]
        A["1. Konsept, FHA & Tehdit Analizi (ARP 4761A / DO-326A)"] --> B["2. Sistem Emniyet Analizi & Mimarisi (PSSA / FTA / FMEA / STPA)"]
        B --> C["3. Sistem Seviyesi Gereksinimler (SYSR - ARP 4754B)"]
        C --> D["4. Üst Seviye Yazılım/Donanım Gerek. (HLR / HWR / MBSE DO-331)"]
        D --> E["5. Alt Seviye Tasarım & LLR (Yazılım Mimarisi / RTL)"]
    end

    subgraph TABAN ["Uygulama & Determinizm (Kodlama & Sentez)"]
        E --> F["6. Emniyetli Kodlama (MISRA C:2012 / SPARK Ada) & FPGA (VHDL)"]
    end

    subgraph SAG_KANAT ["Doğrulama, Test & Sertifikasyon (V&V - DO-178C / DO-333 / DO-160G)"]
        F --> G["7. Birim Testi, Formel İspat (DO-333) & MC/DC Kapsamı"]
        G --> H["8. Donanım-Yazılım Entegrasyonu (HIL / Iron Bird Rig Tests)"]
        H --> I["9. Sistem Doğrulama & Çevresel Testler (DO-160G / EMI-EMC)"]
        I --> J["10. Sistem Emniyet Doğrulaması (SSA & CCA - ARP 4761A)"]
        J --> K["11. Sertifikasyon & Operasyon İzni (SOI#1..#4 - FAA / EASA)"]
    end

    E -.->|Birim Doğrulama| G
    D -.->|Entegrasyon Testi| H
    C -.->|Sistem Doğrulama| I
    B -.->|Nihai SSA Eşleme| J
    A -.->|Kabul Testi & Geçerleme| K

    classDef sol fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef orta fill:#0f172a,stroke:#22c55e,stroke-width:2px,color:#fff;
    classDef sag fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#fff;

    class A,B,C,D,E sol;
    class F orta;
    class G,H,I,J,K sag;
```

---

## 📚 Kapsamlı Müfredat Modülleri (10 Ana Eksen)

Müfredat 10 ana eksende, 22 derinlikli teknik doküman ve çalışan kod örnekleriyle yapılandırılmıştır:

| Modül | Konu Başlığı | Odak Standartlar | Dokümanlar |
| :---: | :--- | :--- | :--- |
| **01** | **Sistem ve Fonksiyonel Emniyet Analizleri** | ARP 4761A, MIL-STD-882E, STAMP/STPA | • [Yaşam Döngüsü, V&V & 5 Ana Plan](modules/01-safety-assessment/01-safety-critical-lifecycle.md)<br/>• [FHA, PSSA, SSA & CCA (ZSA/PRA/CMA)](modules/01-safety-assessment/02-safety-assessment-fha.md)<br/>• [FTA, FMEA & Modern STPA Analizi](modules/01-safety-assessment/03-fta-fmea-stpa.md) |
| **02** | **Sistem Mimarisi & Gereksinim Mühendisliği** | ARP 4754B, INCOSE, EARS | • [ARP 4754B Süreçleri & FDAL/IDAL](modules/02-system-architecture/01-arp4754b-processes.md)<br/>• [COM/MON, TMR & Yedeklilik Mimarileri](modules/02-system-architecture/02-safety-architectures-redundancy.md)<br/>• [EARS ile Atomik Gereksinim Yazımı](modules/02-system-architecture/03-ears-requirements-engineering.md) |
| **03** | **Kritik Yazılım Geliştirme (DO-178C)** | RTCA DO-178C, MISRA C:2012 | • [DO-178C İlkeleri & DAL A-E Hedefleri](modules/03-software-do178c/01-do178c-principles-dal.md)<br/>• [HLR, LLR & Türetilmiş Gereksinimler](modules/03-software-do178c/02-software-requirements-hlr-llr.md)<br/>• [MC/DC Yapısal Kapsam Kanıtı](modules/03-software-do178c/03-mcdc-and-structural-coverage.md)<br/>• [MISRA C:2012 Deterministik Kodlama](modules/03-software-do178c/04-misra-c-deterministic-coding.md) |
| **04** | **Karmaşık Elektronik Donanım (DO-254)** | RTCA DO-254, DO-160G, MIL-STD-810H | • [DO-254 CEH, STA, CDC & Safe FSM VHDL](modules/04-hardware-do254/01-do254-complex-electronic-hardware.md)<br/>• [SEU Radyasyonu & FPGA TMR Tasarımı](modules/04-hardware-do254/02-seu-radiation-tmr-fpga.md)<br/>• [DO-160G Çevresel, HIRF & Yıldırım Testleri](modules/04-hardware-do254/03-do160g-environmental-testing.md) |
| **05** | **Deterministik RTOS & Partisyonlama** | ARINC 653, CAST-32A, IMA | • [Hard Real-Time, WCET, RMS & Priority Inversion](modules/05-rtos-arinc653/01-realtime-determinism-scheduling.md)<br/>• [ARINC 653 Zamansal & Uzamsal İzolasyon](modules/05-rtos-arinc653/02-arinc653-partitioning-ima.md) |
| **06** | **Emniyet-Kritik Aviyonik ve Otomotiv Ağları** | ARINC 429, MIL-1553B, AFDX, CAN-FD, TSN | • [ARINC 429, MIL-1553B & AFDX](modules/06-avionics-buses/01-arinc429-mil1553-afdx.md)<br/>• [CAN-FD, AUTOSAR E2E, FlexRay & Bus Guardian](modules/06-avionics-buses/02-automotive-can-flexray-safebus.md) |
| **07** | **Yeni Nesil Otonomi & Yapay Zeka (AI)** | EASA AI Roadmap 2.0, SOTIF, ASTM F3269 | • [EASA W-Model, ARP6983 & ISO 21448 SOTIF](modules/07-ai-and-cots/01-safety-critical-ai-easa-roadmap.md)<br/>• [Run-Time Assurance (RTA) & Simplex Mimarisi](modules/07-ai-and-cots/02-run-time-assurance-simplex.md) |
| **08** | **Çapraz Sektörel Standartlar Karşılaştırması** | Havacılık vs Otomotiv vs Savunma vs Raylı | • [Standartlar Matrisi (DAL vs ASIL vs SIL)](modules/08-cross-standards/01-aerospace-automotive-defense-matrix.md) |
| **09** | **Emniyet-Kritik Siber Güvenlik (Safety & Security)** | RTCA DO-326A / DO-356A, ISO/SAE 21434 | • [DO-326A Uçuşa Elverişlilik Güvenliği, SAL & MILS](modules/09-cybersecurity-safety/01-do326a-airworthiness-security.md)<br/>• [ISO 21434 TARA, AUTOSAR SecOC & HSM Secure Boot](modules/09-cybersecurity-safety/02-iso21434-automotive-tara-hsm.md) |
| **10** | **Formel Yöntemler, MBSE & Araç Kalifikasyonu** | RTCA DO-330, DO-331, DO-333 | • [DO-331 Model Tabanlı Geliştirme & DO-333 Formel İspat](modules/10-formal-methods-and-tools/01-do331-mbse-and-do333-formal-methods.md)<br/>• [DO-330 Araç Kalifikasyonu (TQL 1-5 & TCL 1-3)](modules/10-formal-methods-and-tools/02-do330-tool-qualification-tql.md) |

---

## 🏛️ Emniyet Odaklı Mimari Paternler ve Karar Matrisi

Emniyet-kritik sistem tasarımında tek bir mimari tüm ihtiyaçları karşılamaz. Sistemin hata anındaki operasyonel toleransına göre mimari patern seçilmelidir:

| Mimari Patern | Arıza Davranışı | Donanım Maliyeti | Avantajı | Tipik Kullanım Alanı |
| :--- | :---: | :---: | :--- | :--- |
| **Tekil Kanallı + Dahili Monitör (Watchdog)** | Fail-Safe | Düşük | Düşük maliyet, basit tasarım | DAL C / D sistemler, kabin aydınlatma |
| **Command & Monitor (COM/MON)** | Fail-Passive | Orta (2x CPU) | Çok hızlı arıza izolasyonu, sıfır hatalı kumanda | Uçuş Kontrol Bilgisayarı (FCC), İrtifa aktüatörü |
| **Dual-Dual Redundant (2 COM + 2 MON)** | Fail-Operational / Fail-Passive | Yüksek (4x CPU) | İlk arızada operasyon devam eder, ikinci arızada pasifleşir | Fly-By-Wire birincil uçuş bilgisayarı |
| **Triple Modular Redundancy (TMR)** | Fail-Operational | Yüksek (3x CPU + Voter) | Kesintisiz anlık oylama, arıza anında sıfır kesinti | Uzay araçları, Nükleer reaktör kontrolü, FPGA yazmaçları |
| **Run-Time Assurance (Simplex / RTA)** | Fail-Safe / Recovery | Orta (COTS + DAL A Monitör) | Sertifikasız yapay zeka/öğrenen modelleri güvenle çalıştırma | Otonom İHA seyrüsefer, Taksi ve iniş otonomisi |

---

## ⚡ Emniyet-Kritik Yazılımlarda 10 Ölümcül Günah (MISRA C:2012)

C dili doğası gereği donanım seviyesinde çok hızlıdır ancak tip güvenliği ve bellek sınır kontrolleri sunmaz. DO-178C DAL A/B ve ISO 26262 ASIL D projelerinde aşağıdaki 10 pratik **kesinlikle yasaklanmıştır**:

```c
/* ========================================================================= */
/* ❌ ÖLÜMCÜL KOD ÖRNEKLERİ (YASAK) vs ✅ GÜVENLİ MISRA ALTERNATİFLERİ       */
/* ========================================================================= */

// 1. DİNAMİK BELLEK TAHSİSİ (MISRA C Rule 21.3)
void *p = malloc(1024);                   // ❌ YASAK: Heap parçalanması & bellek tükenmesi
static uint8_t g_buffer[1024];            // ✅ DOĞRU: Statik derleme zamanı tahsisi

// 2. ÖZYİNELEME / RECURSION (MISRA C Rule 17.2)
uint32_t Fact(uint32_t n) { return (n<=1)?1:n*Fact(n-1); } // ❌ YASAK: Stack taşması riski
// ✅ DOĞRU: Sınırları belirli iteratif döngü kullanın.

// 3. BOYUTSUZ TİP KULLANIMI (MISRA C Dir 4.6)
int speed; unsigned long timestamp;       // ❌ YASAK: İşlemciye göre boyutu değişir
int32_t speed_mps; uint32_t timestamp_ms; // ✅ DOĞRU: <stdint.h> açık tipleri

// 4. FLOATING-POINT DOĞRUDAN EŞİTLİK KARŞILAŞTIRMASI
if (sensor_voltage == 3.3f) { ... }       // ❌ YASAK: Kayan nokta hassasiyet yuvarlaması
if (fabsf(sensor_voltage - 3.3f) < 0.001f) { ... } // ✅ DOĞRU: Tolerans aralığı kontrolü

// 5. SINIRSIZ / SONSUZ DÖNGÜLER
while (1) { wait_for_ready(); }           // ❌ YASAK: Donanım kilitlenirse sistem asılı kalır
uint32_t timeout = 1000U;
while ((!is_ready()) && (timeout > 0U)) { timeout--; } // ✅ DOĞRU: Bounded timeout

// 6. GİZLİ TİP DÖNÜŞÜMÜ (IMPLICIT TYPE CONVERSION)
uint16_t a = 50000; uint16_t b = 50000;
uint32_t c = a + b;                       // ❌ YASAK: 16-bit aritmetik taşma oluşur
uint32_t c_safe = (uint32_t)a + (uint32_t)b; // ✅ DOĞRU: Açık tip genişletme (Explicit cast)

// 7. NULL POINTER KONTROLSÜZ ERİŞİM
void Process(SensorData_t *dev) { dev->val = 10; } // ❌ YASAK: Dereferencing NULL riski
void Process(SensorData_t * const dev) {
    if (dev != (void *)0) { dev->val = 10; }       // ✅ DOĞRU: Savunmacı programlama
}

// 8. İŞARETÇİ ARİTMETİĞİ İLE BELLEK GEZME (POINTER ARITHMETIC)
uint8_t *ptr = buffer; ptr += 12;         // ❌ YASAK: Dizi sınır aşımı tespiti zordur
uint8_t val = buffer[12U];                // ✅ DOĞRU: Dizi indisleme tercih edilir

// 9. YAN ETKİLİ MAKROLAR (MACRO SIDE-EFFECTS)
#define SQUARE(x) ((x) * (x))
int res = SQUARE(i++);                    // ❌ YASAK: i değişkeni iki kez artar!
static inline uint32_t Square(uint32_t x) { return x * x; } // ✅ DOĞRU: Inline fonksiyon

// 10. VOLATILE BİLDİRİMİ YAPILMAMIŞ DONANIM REGISTER'LARI
uint32_t *status_reg = (uint32_t*)0x4000; // ❌ YASAK: Derleyici döngüyü optimize edip kaldırabilir
volatile uint32_t * const status_reg = (volatile uint32_t *)0x4000; // ✅ DOĞRU
```

---

## 📊 RTCA DO-178C Hedef Dağılımı ve Teknoloji Ekleri (Supplements)

DO-178C Ek A (Annex A), yazılımın geliştirme ve doğrulama süreçlerini 10 tablo ve 71 spesifik hedefe ayırır:

| Tablo No | Süreç Tanımı | DAL A Hedef | DAL A Bağımsız | DAL B Hedef | DAL C Hedef | DAL D Hedef |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **A-1** | Yazılım Planlama Süreci (PSAC, SDP, SVP, SCMP, SQAP) | 7 | 0 | 7 | 5 | 2 |
| **A-2** | Yazılım Geliştirme Süreçleri (HLR, Mimari, LLR, Kod) | 7 | 0 | 7 | 6 | 3 |
| **A-3** | Yazılım Gereksinim Doğrulama (HLR) | 7 | 3 | 5 | 2 | 0 |
| **A-4** | Yazılım Mimari Tasarım & LLR Doğrulama | 13 | 4 | 11 | 4 | 0 |
| **A-5** | Kaynak Kod & Nesne Kodu (Assembly) Doğrulama | 9 | 5 | 6 | 0 | 0 |
| **A-6** | Test Süreci Doğrulama Çıktıları (Hedef Donanım) | 5 | 4 | 5 | 4 | 2 |
| **A-7** | Test Kapsamı & Yapısal Doğrulama (**MC/DC**) | 9 | 9 | 8 | 5 | 0 |
| **A-8** | Konfigürasyon Yönetimi (SCM) | 6 | 0 | 6 | 6 | 4 |
| **A-9** | Yazılım Kalite Güvencesi (SQA) | 5 | 5 | 5 | 4 | 2 |
| **A-10**| Sertifikasyon İrtibat Süreci (SAS, SCI) | 3 | 3 | 3 | 3 | 2 |
| **TOPLAM**| *(Tüm Yaşam Döngüsü)* | **71** | **33** | **69** | **62** | **28** |

---

## ⏱️ ARINC 653 Zaman Çizelgesi (Major / Minor Frame Mimarisi)

Entegre Modüler Aviyonik (IMA) sistemlerinde zaman dilimleri katı bir determinizmle bölünür:

```mermaid
flowchart LR
    subgraph MF1 ["Minor Frame 1 (0 - 50 ms)"]
        direction LR
        P1_1["Partisyon 1 (0-20ms)<br/>DAL A: Uçuş Kontrol"] --> P2_1["Partisyon 2 (20-35ms)<br/>DAL B: Kabin Basınç"] --> P3_1["Partisyon 3 (35-50ms)<br/>DAL D: Uçuş Kaydedici"]
    end
    subgraph MF2 ["Minor Frame 2 (50 - 100 ms)"]
        direction LR
        P1_2["Partisyon 1 (50-70ms)<br/>DAL A: Uçuş Kontrol"] --> P2_2["Partisyon 2 (70-85ms)<br/>DAL B: Kabin Basınç"] --> IDLE["Yedek Dilim (85-100ms)<br/>Spare CPU Budget"]
    end
    MF1 --> MF2

    classDef dalA fill:#065f46,stroke:#34d399,stroke-width:2px,color:#fff;
    classDef dalB fill:#1e3a8a,stroke:#60a5fa,stroke-width:2px,color:#fff;
    classDef dalD fill:#334155,stroke:#94a3b8,stroke-width:2px,color:#fff;
    class P1_1,P1_2 dalA;
    class P2_1,P2_2 dalB;
    class P3_1,IDLE dalD;
```

---

## 📡 Aviyonik ve Otomotiv Ağ Protokolleri Karşılaştırma Matrisi

| Parametre | ARINC 429 | MIL-STD-1553B | AFDX (ARINC 664 P7) | CAN-FD (E2E + SecOC) | FlexRay |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fiziksel Katman** | Korumalı Bükümlü Çift (STP) | Çift Yedekli Kuplaj Trafosu | Korumalı Çift STP / Fiber | Diferansiyel İki Telli | Diferansiyel İki Telli |
| **İletişim Türü** | Simplex (Tek yönlü) | Half-Duplex Komut/Yanıt | Full-Duplex Anahtarlamalı | Multi-Master Broadcast | Zaman & Olay Tetiklemeli |
| **Maksimum Hız** | 100 kbps | 1 Mbps | 100 Mbps (1 Gbps yeni) | 5 - 8 Mbps | 10 Mbps |
| **Kelime/Paket Boyu**| 32-bit sabit | 20-bit kelime (16-bit veri) | 64 - 1518 bayt Ethernet | 64 bayt payload | 254 bayt payload |
| **Determinizm** | Donanımsal Hat İzolasyonu | Bus Controller (BC) Anketi | Virtual Link (VL) & BAG | Öncelik Arbitrasyonu | Statik TDMA Zaman Dilimi |
| **Hata & Güvenlik** | 1-bit Parite + SSM | Parite & Senkronizasyon | 32-bit CRC & Sıra No | 17/21-bit CRC + E2E + CMAC | 24-bit CRC + Bus Guardian |

---

## 💥 Tarihten İbretlik 5 Büyük Emniyet-Kritik Facia

Mühendislik hatalarından ders çıkarmak emniyet disiplininin temel taşıdır:

### 1. 🚀 Ariane 5 Uçuş 501 Faciası (1996)
* **Kaza:** Roket kalkıştan 37 saniye sonra infilak etti (500 milyon dolar kayıp).
* **Kök Neden:** 64-bitlik yatay sapma hızı (horizontal bias), 16-bitlik işaretli tamsayıya (`int16_t`) dönüştürülürken aritmetik taşma (**Arithmetic Overflow**) oluştu. Ada dili istisna fırlattı, ana ve yedek seyrüsefer bilgisayarları (IRS) kendini kapattı.
* **Mühendislik Dersi:** Kod kalıntısı (*Dead Code/Deactivated Code*). Ariane 4 için yazılan ve Ariane 5'te uçuş sırasında hiç ihtiyaç duyulmayan bir rutin kapatılmamıştı!

### 2. ☢️ Therac-25 Tıbbi Hızlandırıcı Kazaları (1985–1987)
* **Kaza:** 6 hasta aşırı radyasyon dozu nedeniyle hayatını kaybetti.
* **Kök Neden:** Yazılımsal yarış durumu (**Race Condition**). Operatör veriyi çok hızlı girdiğinde, donanımsal koruyucu plaka (target) yerine oturmadan yüksek enerjili elektron demeti ateşlendi.
* **Mühendislik Dersi:** Donanımsal emniyet kilitlerinin (Interlock) yazılımla değiştirilmemesi gerektiği ve yazılımın bağımsız emniyet monitörleriyle denetlenmesi zorunluluğu.

### 3. ✈️ Boeing 737 MAX MCAS Kazaları (2018–2019)
* **Kaza:** Lion Air 610 ve Ethiopian Airlines 302 uçuşlarında toplam 346 kişi hayatını kaybetti.
* **Kök Neden:** MCAS (Maneuvering Characteristics Augmentation System) yazılımı **tek bir Hücum Açısı (AoA) sensörüne** bağımlı tasarlandı (Single Point of Failure). Sensör bozulduğunda yazılım uçağın burnunu defalarca dalışa zorladı.
* **Mühendislik Dersi:** ARP 4761A uyarınca Catastrophic/Hazardous bir fonksiyon tekil sensöre dayandırılamaz! Çift kanallı dissymmetry ve pilot override kısıtları zorunludur.

### 4. 🎯 Patriot Hava Savunma Bataryası Dhahran Faciası (1991)
* **Kaza:** Scud füzesi önlenemedi ve 28 asker hayatını kaybetti.
* **Kök Neden:** Saat kayması (**Clock Drift**). Patriot sistem saati saniyenin onda biri cinsinden tutuluyor ve 24-bitlik sabit noktalı registerda saklanıyordu. 100 saatlik kesintisiz çalışma sonucunda biriken yuvarlama hatası **0.34 saniye** oldu. Saatte 6000 km hızla gelen bir füze için bu 500 metrelik ıskalama anlamına geliyordu.
* **Mühendislik Dersi:** Deterministik zaman sayacı taşmaları ve periyodik yeniden başlatma (re-zeroing) gereksinimleri.

### 5. 🚗 Toyota İstenmeyen Ani İvmelenme (Unintended Acceleration - 2000'ler)
* **Kaza:** Araçların kendi kendine gaz açması sonucu 89 ölüm iddiası ve 1.2 milyar dolar ceza.
* **Kök Neden (NASA ve Michael Barr Raporu):** Elektronik Gaz Kelebeği (ETCS) yazılımında 10.000'den fazla küresel değişken (Global Variables), tek bir bellek alanına yığın taşması (Stack Overflow) ve kritik görevlerin çökmesini izlemeyen hatalı Watchdog tasarımı.
* **Mühendislik Dersi:** MISRA C kurallarına riayet, küresel değişken kısıtlaması ve bağımsız Watchdog zamanlayıcıları.

---

## 🧠 Emniyet Mühendisliği Teknik Mülakat Soruları ve Cevapları

Havacılık (TUSAŞ/TAI, Baykar, Aselsan, Roketsan, TEI, Havelsan, Airbus, Boeing) ve Otomotiv mülakatlarında en sık sorulan 10 kritik soru:

<details>
<summary><b>1. Bir sistem %100 güvenilir (Reliable) olup yine de emniyetsiz (Unsafe) olabilir mi?</b></summary>
<br/>
<b>Cevap:</b> Evet, kesinlikle olabilir! Güvenilirlik (Reliability), bir bileşenin kendisine verilen spesifikasyona göre bozulmadan çalışma olasılığıdır ($R(t)$). Emniyet (Safety) ise sistemin insan hayatına veya çevreye zarar vermeme durumudur.
<br/><i>Örnek:</i> Bir seyir füzesinin hedef tespit yazılımı %100 güvenilir çalışarak dost bir birliği "düşman" olarak tespit edip kusursuz bir hassasiyetle vurursa; sistem <b>%100 güvenilirdir ancak feci şekilde emniyetsizdir (Unsafe)</b>. Emniyet, spesifikasyonun ve etkileşimlerin doğruluğuyla ilgilenir (STAMP/STPA yaklaşımı).
</details>

<details>
<summary><b>2. Türetilmiş Gereksinim (Derived Requirement) nedir ve neden sistem emniyet grubuna bildirilmelidir?</b></summary>
<br/>
<b>Cevap:</b> Doğrudan bir üst seviye sistem gereksiniminden gelmeyen; yazılım veya donanım mimari tasarımı sırasında ortaya çıkan gereksinimlere <b>Türetilmiş Gereksinim</b> denir (Örn: Bir mikroişlemcinin dahili register saat frekans ayarı veya bellek temizleme rutini).
<br/><i>Emniyet Bildirimi Nedir?</i> Türetilmiş gereksinimler üst seviye sistem mühendisi tarafından öngörülmediği için hava aracında istenmeyen yeni bir fonksiyonel tehlike (Hazard) yaratabilir. DO-178C kuralı gereği sistem emniyet mühendisi (ARP 4761A) bu gereksinimi onaylamadan kod yazılamaz.
</details>

<details>
<summary><b>3. Dead Code ile Deactivated Code arasındaki fark nedir?</b></summary>
<br/>
<b>Cevap:</b> 
<ul>
  <li><b>Dead Code (Ölü Kod):</b> Hiçbir gereksinimi olmayan ve sistemin hiçbir operasyonel fazında çalıştırılamayacak koddur (Örn: Hiçbir zaman çağrılmayan unutulmuş fonksiyonlar). DAL A projelerde <b>kesinlikle yasaktır ve silinmelidir</b>.</li>
  <li><b>Deactivated Code (Devre Dışı Kod):</b> Varlığı bilinen ve bir gereksinime dayanan ancak belirli uçuş fazlarında (örneğin sadece yer bakım modunda) aktif olan koddur. Uçuş sırasında yanlışlıkla tetiklenemeyeceği (Inadvertent activation) kanıtlanmalıdır.</li>
</ul>
</details>

<details>
<summary><b>4. MC/DC test kapsamı neden DAL A seviyesinde zorunludur? Statement ve Decision kapsamı neden yetmez?</b></summary>
<br/>
<b>Cevap:</b> Çoklu koşul içeren kararlarda (`if ((A || B) && C)`), Statement kapsamı sadece kararın içindeki gövdenin çalışmasını denetler. Decision kapsamı tüm kararın TRUE/FALSE olmasını test eder ancak A ve B'nin bağımsız etkisini denetlemez (A bozuksa B arızayı maskeleyebilir). MC/DC ise $N+1$ test vakası ile <i>"diğer tüm koşullar sabitken, test edilen koşulun nihai sonucu tek başına değiştirdiğini"</i> kanıtlar. Bu, gizli mantıksal kısa devre hatalarını engeller.
</details>

<details>
<summary><b>5. Single Event Upset (SEU) nedir ve FPGA'de nasıl bertaraf edilir?</b></summary>
<br/>
<b>Cevap:</b> Yüksek irtifadaki nötron parçacıklarının silikon yarıiletkene çarpmasıyla flip-flop'taki bir bitin 0'dan 1'e dönmesidir (Soft error). FPGA'de bu risk <b>Triple Modular Redundancy (TMR)</b> ile her bir kritik yazmacın 3 kopyaya çıkarılması ve çoğunluk oylayıcı (voter) ile birleştirilmesiyle çözülür. Ayrıca SRAM konfigürasyon belleği döngüsel olarak taranıp (Memory Scrubbing) CRC/ECC ile onarılır.
</details>

<details>
<summary><b>6. C derleyicisi (GCC / Clang) uçuş kodunu üretmesine rağmen neden DO-330 TQL-1 olarak kalifiye edilmez?</b></summary>
<br/>
<b>Cevap:</b> DO-330'a göre bir aracın çıktısı başka bir süreçle tamamen doğrulanıyorsa araç kalifikasyonu gerekmez. DO-178C'de tüm fonksiyonel ve MC/DC testleri <b>derlenmiş makine kodunun çalıştığı gerçek hedef işlemci (Target Hardware)</b> üzerinde koşturulur. Ayrıca DAL A seviyesinde derleyicinin kaynak kodda olmayan gizli bir dallanma eklemediğini kanıtlamak için <b>Kaynak Koddan Nesne Koduna İzlenebilirlik (Source-to-Object Code / Assembly Traceability)</b> yapılır.
</details>

<details>
<summary><b>7. Priority Inversion (Öncelik Tersinmesi) nedir ve gerçek zamanlı işletim sistemlerinde nasıl önlenir?</b></summary>
<br/>
<b>Cevap:</b> Yüksek öncelikli bir görevin, düşük öncelikli bir görevin tuttuğu Mutex kaynağını beklerken; kilitle ilgisi olmayan orta öncelikli bir görevin araya girip düşük öncelikli görevi kesmesi ve dolaylı olarak yüksek öncelikli görevi süresiz bloke etmesidir (1997 Mars Pathfinder hatası). <b>Priority Inheritance Protocol (PIP)</b> veya <b>Immediate Priority Ceiling Protocol (PCP - OSEK/AUTOSAR & Ada Ravenscar)</b> ile önlenir.
</details>

<details>
<summary><b>8. Çok çekirdekli (Multi-Core) işlemciler neden tek çekirdekli işlemcilere göre DO-178C sertifikasyonunda çok daha zordur (CAST-32A / AMC 20-193)?</b></summary>
<br/>
<b>Cevap:</b> Çok çekirdekli işlemcilerde çekirdekler L2/L3 önbelleği (Cache), bellek denetleyicisini (DDR Controller) ve dahili veri yolunu paylaşır. Bir çekirdekteki düşük kritiklikli (DAL D) görev yoğun bellek erişimi yaptığında, diğer çekirdekteki DAL A uçuş kontrol görevinin bellek erişimini geciktirerek <b>WCET (En Kötü Durum İcra Süresi)</b> sınırını 5-10 kat patlatabilir. Bu girişim kanalları (Interference Channels) analiz edilmeli ve sınırlandırılmalıdır.
</details>

<details>
<summary><b>9. FDAL (Fonksiyonel DAL) A olan bir sistemi, DAL A yazılım geliştirmeden iki adet DAL B bileşenle sertifiye edebilir misiniz (ARP 4754B)?</b></summary>
<br/>
<b>Cevap:</b> Evet! ARP 4754B mimari ayrıştırma (Architectural Mitigation & Independence) kurallarına göre; ortak nedenli arıza (Common Cause Failure - CCF) olasılığını ortadan kaldırmak şartıyla (farklı işlemci mimarisi, farklı geliştirme ekibi ve bağımsız güç hattı - Dissimilar Redundancy), bir <b>FDAL A</b> fonksiyonu <b>iki bağımsız IDAL B</b> kanalın paralel/COM-MON birleşimiyle gerçekleştirilebilir.
</details>

<details>
<summary><b>10. Sertifikasız bir Yapay Zeka (Derin Öğrenme) modelini DAL A uçuş kontrol döngüsünde nasıl emniyetle kullanırsınız (ASTM F3269)?</b></summary>
<br/>
<b>Cevap:</b> <b>Run-Time Assurance (RTA) / Simplex Mimarisi</b> kullanılarak. Karmaşık yapay zeka kontrolcüsünün (Complex Controller) çıktısı doğrudan aktüatöre verilmez; önünde DAL A seviyesinde sertifiye edilmiş deterministik bir <b>Emniyet Monitörü (Safety Monitor)</b> ve <b>Kurtarma Kontrolcüsü (Recovery Controller)</b> bulunur. AI çıktısı uçuş zarfını (AoA, yatış açısı, irtifa sınırı) ihlal etmeye yaklaştığı anda Simplex anahtarı kontrolü kilitli (latched) olarak DAL A kurtarma kontrolcüsüne devreder.
</details>

---

## 🔗 Çok Dallı Çift Yönlü İzlenebilirlik (Traceability)

> *"Bir kaynak kod satırının ya da donanım lojik kapısının neden var olduğunu geriye doğru operasyonel bir tehlikeye bağlayamıyorsanız, o satır sistemi tehlikeye atacak bir 'hayalet'tir."*

```mermaid
graph LR
    HAZ["Tehlike Kaydı<br/>[HAZ-XXX]<br/>(ARP 4761A / DO-326A)"] -->|Emniyet Kısıtı| SYS["Sistem Gereksinimi<br/>[SYS-XXX]<br/>(ARP 4754B)"]
    SYS -->|Yazılıma Tahsis| HLR["Üst Seviye Yazılım<br/>[HLR-XXX]<br/>(DO-178C)"]
    SYS -->|Donanıma Tahsis| HWR["Donanım Kısıtı<br/>[HWR-XXX]<br/>(DO-254)"]
    HLR -->|Algoritma| LLR["Alt Seviye Tasarım<br/>[LLR-XXX]<br/>(DO-178C)"]
    LLR -->|Gerçekleme| CODE["Deterministik Kod<br/>(MISRA C:2012)"]
    LLR -->|Doğrulama| TEST["Birim / MC-DC Testi<br/>[UTEST-XXX]"]
    CODE -.->|Yapısal Kapsam| TEST
    HWR -->|Donanım Doğrulama| HIL["HIL / Rig Testi<br/>[HIL-XXX]"]

    classDef haz fill:#dc2626,stroke:#991b1b,stroke-width:2px,color:#fff;
    classDef sys fill:#7c3aed,stroke:#5b21b6,stroke-width:2px,color:#fff;
    classDef sw fill:#2563eb,stroke:#1e40af,stroke-width:2px,color:#fff;
    classDef hw fill:#ea580c,stroke:#9a3412,stroke-width:2px,color:#fff;
    classDef val fill:#16a34a,stroke:#166534,stroke-width:2px,color:#fff;

    class HAZ haz;
    class SYS sys;
    class HLR,LLR sw;
    class HWR hw;
    class CODE,TEST,HIL val;
```

---

## 🔬 Çalışan Mühendislik Vaka İncelemeleri (C99 & Python)

Müfredatın teorisinin pratiğe nasıl dönüştüğünü gösteren, `%100 MISRA C:2012` ve `%100 MC/DC` kapsamlı **2 tam teşekküllü çalışan proje dizini** mevcuttur:

### 1. ✈️ Örnek Vaka 1: Uçuş Kontrol Bilgisayarı (FCC) COM/MON Pitch Runaway Koruması
* **Dizin:** [`examples/fcc-pitch-runaway/`](examples/fcc-pitch-runaway/)
* **Odak:** Command ve Monitor kanalları arasındaki $1.5^\circ$ üzeri tutarsızlığı geçici gürültü filtrelemesiyle (2 ardışık döngü) yakalayıp aktüatörü Fail-Passive (Latched Bypass) durumuna geçiren DAL A C99 modülü.
```bash
python examples/fcc-pitch-runaway/sim_pitch_monitor.py
```

### 2. 🚁 Örnek Vaka 2: ASTM F3269 Run-Time Assurance (RTA) & Simplex Otonom İHA Zarf Koruması
* **Dizin:** [`examples/rta-simplex-drone/`](examples/rta-simplex-drone/)
* **Odak:** Sertifikasız bir Yapay Zeka (AI) uçuş kontrolcüsünü 4 boyutlu emniyet zarfına ($\text{AoA} \le 15^\circ$, $|\text{Roll}| \le 45^\circ$, $\text{AGL} \ge 30\text{ m}$ ve AI Heartbeat/Slew) göre 5 ms periyotla denetleyen ve zarf ihlalinde kontrolü DAL A Kurtarma Kontrolcüsüne devreden Simplex anahtarlama modülü.
```bash
python examples/rta-simplex-drone/sim_rta_simplex.py
```

---

## 🔍 Sertifikasyon Denetim Aşamaları (SOI-1 - SOI-4)

Havacılık otoriteleri (FAA DER / EASA Certification Verification Engineer) projeyi 4 ana aşamada denetler:

```mermaid
flowchart LR
    SOI1["SOI#1: Planlama<br/>(PSAC, SDP, SVP, SCMP, SQAP)"] --> SOI2["SOI#2: Geliştirme<br/>(HLR, LLR, Mimari, Kod İnceleme)"]
    SOI2 --> SOI3["SOI#3: Doğrulama<br/>(Test Sonuçları, MC/DC, RTM)"]
    SOI3 --> SOI4["SOI#4: Nihai Onay<br/>(SAS, SCI, Konfigürasyon İndeksi)"]
```

1. **SOI#1 (Planlama Denetimi):** Yaşam döngüsü planlarının ([PSAC Şablonu](templates/PSAC_Template.md)) standartlara uyumu.
2. **SOI#2 (Geliştirme Denetimi):** Yazılım mimarisi, HLR ve LLR'ların kalitesi, türetilmiş gereksinimlerin emniyet grubuna aktarımı.
3. **SOI#3 (Doğrulama Denetimi):** Donanım üzerinde koşturulan testler, %100 MC/DC yapısal kapsamı ve izlenebilirlik açıklığı denetimi.
4. **SOI#4 (Nihai Onay):** Yazılım Başarım Özeti (SAS - Software Accomplishment Summary) ve uçuşa elverişlilik sertifikası verilmesi.

---

## 🛠️ Uygulama Laboratuvarı: RTM, Nicel FTA, MC/DC & MISRA Otomasyonu

Repoda `scripts/` altında 3 adet sıfır bağımlılıklı, doğrudan çalıştırılabilir mühendislik doğrulama aracı yer almaktadır:

```bash
# 1. Çift Yönlü İzlenebilirlik Matrisi (RTM) & İnteraktif HTML Dashboard Üretici
python scripts/rtm_generator.py --docs-dir . --output-csv rtm_report.csv --output-html rtm_dashboard.html

# 2. SAE ARP 4761A Nicel Hata Ağacı (10^-9/FH MCS & Fussell-Vesely) ve Otomatik DO-178C MC/DC Çözücü
python scripts/fta_mcdc_analyzer.py

# 3. MISRA C:2012 & DO-178C Statik Kod Uyum Denetleyicisi (Static Linter)
python scripts/misra_static_checker.py
```

---

## 🧰 Emniyet Mühendisinin Araç Seti (The Safety Toolchain)

Endüstride kullanılan lider yazılım ve analiz araçları:

| Kategori | Araçlar | Standart Uyumu |
| :--- | :--- | :--- |
| **Gereksinim & RTM Yönetimi** | IBM Engineering Requirements Management DOORS, PTC Integrity, Jama Connect, Polarion ALM | ARP 4754B / DO-178C |
| **Model Tabanlı Geliştirme (MBSE)** | Ansys SCADE Suite (KCG TQL-1), MathWorks MATLAB/Simulink/Embedded Coder, Eclipse Capella | DO-331 / ISO 26262 |
| **Statik Analiz & Formel İspat** | MathWorks Polyspace Code Prover, AbsInt Astrée & aiT (WCET), Frama-C, SPARK Ada, Coverity | DO-330 / DO-333 / MISRA |
| **Birim Testi & MC/DC Kapsamı** | VectorCAST/C++, LDRA Testbed, QA Systems Cantata, Rapita RapiCover | DO-178C DAL A / ISO 26262 ASIL D |
| **Emniyet & Güvenilirlik Analizleri** | Ansys medini analyze, Isograph FaultTree+, PTC Windchill FTA/FMEA, ReliaSoft | ARP 4761A / MIL-STD-882E |
| **Gerçek Zamanlı İşletim Sistemleri** | Wind River VxWorks 653, SYSGO PikeOS, Green Hills INTEGRITY-178 tuMP, LynxOS-178, DDC-I Deos | ARINC 653 / CAST-32A |

---

## 📋 Mühendislik Şablonları ve Kılavuzlar

Sertifikasyon denetimlerine hazır sektörel şablonlar:

| Şablon / Kılavuz | Standart Referansı | Açıklama |
| :--- | :--- | :--- |
| [PSAC Sertifikasyon Planı Şablonu](templates/PSAC_Template.md) | RTCA DO-178C (SOI#1) | Sertifikasyon Yazılım Boyutu Planı (Partisyon, DAL, TQL ve SOI takvimi) |
| [FHA Şablonu](templates/FHA_Template.md) | SAE ARP 4761A | Fonksiyonel tehlike değerlendirmesi ve hata şiddet tablosu |
| [Gereksinim Şablonu](templates/Requirements_Template.md) | EARS / ARP 4754B | "Shall/When/While" sözdizimli atomik gereksinim dokümanı |
| [GSN Safety Case Şablonu](templates/Safety_Case_GSN_Template.md) | Goal Structuring Notation | Emniyet argüman ve kanıt hiyerarşisi |
| [Hazard Log Şablonu](templates/Hazards_Log_Template.md) | MIL-STD-882E | Sistem seviyesi tehlike takip ve önlem kayıt defteri |
| [İzlenebilirlik Matrisi (CSV)](templates/Traceability_Matrix_Template.csv) | DO-178C / DO-254 | Çift yönlü RTM şablonu |
| [MISRA C Kodlama Kılavuzu](docs/coding_guidelines_misra.md) | MISRA C:2012 | Emniyet-kritik C/C++ altın kuralları ve örnek kod desenleri |
| [Safety Case Hazırlama Rehberi](docs/safety_case_guidelines.md) | GSN / ARP 4761A | İddia-Argüman-Kanıt yapılandırma rehberi |
| [Standartlar & Terminoloji Sözlüğü](docs/standards_glossary.md) | Havacılık / Otomotiv / Savunma | 55+ temel kısaltma ve mühendislik kavramı sözlüğü |

---

## 📂 Depo Dizin Mimarisi

```text
Emniyet-Kritik-Sistemler-Mufredati/
├── .github/
│   └── workflows/safety-ci.yml         # GitHub Actions: C99 Derleme, MC/DC, FTA, MISRA ve RTM CI
├── docs/                               # Detaylı Teknik Dokümanlar ve Kılavuzlar
│   ├── coding_guidelines_misra.md      # Emniyet-Kritik C/C++ Kodlama Kuralları
│   ├── safety_case_guidelines.md       # Emniyet Dosyası Hazırlama Rehberi
│   └── standards_glossary.md           # 55+ Terimli Havacılık ve Otomotiv Sözlüğü
├── examples/                           # Çalışan Örnek Mühendislik Uygulamaları (C99 & Python)
│   ├── fcc-pitch-runaway/              # Örnek 1: Uçuş Kontrol Bilgisayarı COM/MON Pitch Koruması
│   │   ├── include/fcc_pitch_monitor.h
│   │   ├── src/fcc_pitch_monitor.c
│   │   ├── tests/test_fcc_pitch_monitor.c
│   │   ├── CMakeLists.txt
│   │   └── sim_pitch_monitor.py
│   └── rta-simplex-drone/              # Örnek 2: ASTM F3269 RTA Simplex Otonom İHA Zarf Koruması
│       ├── include/rta_simplex_monitor.h
│       ├── src/rta_simplex_monitor.c
│       ├── tests/test_rta_simplex_monitor.c
│       ├── CMakeLists.txt
│       └── sim_rta_simplex.py
├── modules/                            # 10 Temel Müfredat Modülü (22 Teknik Bölüm)
│   ├── 01-safety-assessment/           # V-Model, FHA, PSSA, SSA, CCA, FTA, FMEA, STPA
│   ├── 02-system-architecture/         # ARP 4754B, FDAL/IDAL, COM/MON, TMR, EARS
│   ├── 03-software-do178c/             # DO-178C, HLR/LLR, MC/DC, MISRA C:2012
│   ├── 04-hardware-do254/              # DO-254 CEH, Safe VHDL FSM, SEU, FPGA TMR, DO-160G
│   ├── 05-rtos-arinc653/               # Hard Real-Time, WCET, RMS, Priority Inversion, ARINC 653
│   ├── 06-avionics-buses/              # ARINC 429, MIL-STD-1553B, AFDX, CAN-FD, AUTOSAR E2E
│   ├── 07-ai-and-cots/                 # EASA AI Roadmap 2.0, W-Model, SOTIF, RTA & Simplex
│   ├── 08-cross-standards/             # Sektörel Karşılaştırma Matrisi (DAL / ASIL / SIL)
│   ├── 09-cybersecurity-safety/        # DO-326A/356A, SAL, MILS, ISO/SAE 21434, TARA, SecOC, HSM
│   └── 10-formal-methods-and-tools/    # DO-331 MBSE, DO-333 Formel İspat, DO-330 Araç Kalifikasyonu
├── scripts/                            # Mühendislik Otomasyon ve Doğrulama Araçları
│   ├── fta_mcdc_analyzer.py            # Nicel FTA (10^-9/FH MCS) & Otomatik MC/DC Çözücü
│   ├── misra_static_checker.py         # MISRA C:2012 & DO-178C Statik Kod Denetleyicisi
│   └── rtm_generator.py                # Çift Yönlü RTM & İnteraktif HTML Dashboard Üretici
├── templates/                          # Sertifikasyona Hazır Şablonlar
│   ├── FHA_Template.md
│   ├── Hazards_Log_Template.md
│   ├── PSAC_Template.md
│   ├── Requirements_Template.md
│   ├── Safety_Case_GSN_Template.md
│   └── Traceability_Matrix_Template.csv
├── rtm_dashboard.html                  # Otomatik Üretilen İnteraktif RTM Dashboard Raporu
├── rtm_report.csv                      # Otomatik Üretilen Çift Yönlü RTM Veri Seti
├── requirements.txt                    # Python Bağımlılıkları
├── LICENSE                             # MIT Lisansı
└── README.md                           # Ana Müfredat Dokümanı
```

---

## 🤝 Katkıda Bulunma (Contributing)

Bu müfredat; Türkiye'de ve dünyada emniyet-kritik sistemler alanında yetişen mühendislerin standartlara erişimini kolaylaştırmak için açık kaynaklıdır.

1. Depoyu Fork'layın (`Fork`).
2. Yeni bir özellik veya standart dalı açın (`git checkout -b feature/CAST-32A-MultiCore`).
3. Değişikliklerinizi commit'leyin (`git commit -m 'feat: Add CAST-32A multi-core interference benchmarks'`).
4. Dalınıza push yapın (`git push origin feature/CAST-32A-MultiCore`).
5. Bir **Pull Request (PR)** açın.

---

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) kapsamında lisanslanmıştır. Eğitim, akademik araştırma ve savunma/havacılık sanayii ekosistemini güçlendirme amacıyla özgürce kullanılabilir, geliştirilebilir ve paylaşılabilir.
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🛡️ Emniyet-Kritik Sistemler Müfredatı &amp; Mühendislik El Kitabı — YAPAY ZEKA</h3>

<p>
  <i>Akıllı sistemler, veri ve geleceğin teknolojileri için geliştirilen öncü çalışma.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Emniyet-Kritik-Sistemler-Mufredati#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAPAY%20ZEKA-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAPAY ZEKA" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Emniyet-Kritik-Sistemler-Mufredati#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
