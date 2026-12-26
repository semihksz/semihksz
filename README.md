<div align="center">

<h1>Semih Öksüz</h1>
<h3>Full Stack Developer · Go, Laravel & React/Next.js · Docker/Kubernetes</h3>
<p><em>Uçtan uca web uygulamaları geliştiriyor, canlıya çıkışa kadar sahipleniyorum.</em></p>

<a href="https://semihoksuz.com/"><img src="https://img.shields.io/badge/Portfolio-semihoksuz.com-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/semih-oksuz/"><img src="https://img.shields.io/badge/LinkedIn-Semih%20%C3%96ks%C3%BCz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:semihoksuz06@gmail.com"><img src="https://img.shields.io/badge/E--posta-semihoksuz06@gmail.com-1e3a8a?style=for-the-badge&logo=gmail&logoColor=white" alt="Mail" /></a>

<br/>

![Konum](https://img.shields.io/badge/📍_Ankara,_Türkiye-0f172a?style=flat-square)
![Deneyim](https://img.shields.io/badge/💼_3+_yıl_deneyim-0f172a?style=flat-square)
![Projeler](https://img.shields.io/badge/🚀_20+_tamamlanan_proje-0f172a?style=flat-square)
![Durum](https://img.shields.io/badge/🟢_Yeni_fırsatlara_açık-16a34a?style=flat-square)

</div>

---

## 👨‍💻 Hakkımda

3+ yıllık deneyime sahip bir Full Stack Developer olarak **Go, PHP/Laravel, Node.js, React ve Next.js** ile uçtan uca web uygulamaları geliştiriyorum. Son rolümde geliştirici ekibe teknik liderlik yaparak planlama, kod inceleme, CI/CD ve **Docker/Kubernetes** ile canlıya çıkış süreçlerini yönettim.

Backend tarafında **Service / Repository** katmanlarıyla test edilebilir sistemler kurmaya, REST API tasarımına ve **LLM entegrasyonlarına** odaklanıyorum; frontend tarafında **Next.js + TypeScript** ile hızlı, SEO uyumlu ve erişilebilir arayüzler geliştiriyorum.

## 🎯 Odak Alanlarım

| | |
|---|---|
| 🏗️ **Backend Mimarisi** | Go ve Laravel ile katmanlı yapı, SOLID, REST API ve gRPC tasarımı |
| ☸️ **DevOps** | Docker, Kubernetes, Helm, GitHub Actions ile CI/CD, Nginx, Cloudflare |
| 🔌 **Gerçek Zamanlı Sistemler** | WebSocket, SSE tabanlı bildirimler, WebRTC ile görüntülü görüşme |
| 🧪 **Test** | PHPUnit, Go test, Vitest ve Playwright ile katmanlı test stratejisi |
| 🤖 **Yapay Zekâ Entegrasyonu** | OpenAI ve Anthropic Claude API ile ürünlere LLM tabanlı özellikler |
| 👥 **Teknik Liderlik** | Planlama, iş dağılımı, kod inceleme ve canlıya çıkış süreçleri |

## 🧰 Teknoloji Yığını

<div align="center">

**Backend**

<img src="https://skillicons.dev/icons?i=go,php,laravel,nodejs,express&perline=10" alt="backend" />

**Frontend & Mobil**

<img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,tailwind,html,css&perline=10" alt="frontend" />

**Veritabanı & Altyapı**

<img src="https://skillicons.dev/icons?i=postgres,mysql,redis,mongodb,docker,kubernetes,nginx,cloudflare,linux&perline=10" alt="infra" />

**Araçlar**

<img src="https://skillicons.dev/icons?i=git,github,githubactions,postman&perline=10" alt="tools" />

</div>

---

## 🚀 Öne Çıkan Projeler

### 🔔 go-notify-service — Gerçek zamanlı bildirim servisi

Go ile yazılmış, birden fazla sunucuya yatay ölçeklenen bildirim servisi. Bildirim PostgreSQL'e kaydedilir, Redis Pub/Sub ile tüm sunuculara dağıtılır ve **Server-Sent Events** ile kullanıcıya anında iletilir.

- Kopan bağlantılar `Last-Event-ID` ile kaldığı yerden devam eder; hiçbir bildirim kaybolmaz
- Yavaş istemciler diğerlerini yavaşlatmadan ayrıştırılır
- JWT ile iki rollü yetkilendirme, graceful shutdown, readiness kontrolleri
- Docker Compose ile iki sunuculu canlı demo, Helm chart, GitHub Actions CI

[![Repo](https://img.shields.io/badge/İncele-go--notify--service-0ea5e9?style=for-the-badge&logo=github)](https://github.com/semihksz/go-notify-service)

### 🧮 ToolLarder — İki dilli SaaS araç kutusu

Matematik, sağlık, finans, tarih/saat ve geliştirici araçlarını kategori bazlı tek bir arayüzde toplayan, **TR/EN** çalışan bir SaaS ürünü. Kodun tamamı ticari olduğu için mimarisini seçilmiş iki modülle herkese açık bir vitrin reposunda paylaştım.

- **Next.js App Router + TypeScript (strict)**, Tailwind, next-intl
- Hesaplama mantığı React'ten bağımsız, saf ve test edilebilir modüller
- Vitest + Testing Library + Playwright ile katmanlı test stratejisi
- Laravel Sanctum ile HttpOnly cookie tabanlı oturum, CSRF koruması
- Yerelleştirilmiş SEO: canonical, hreflang, yapılandırılmış veri (JSON-LD)

[![Repo](https://img.shields.io/badge/İncele-toollarder--frontend--showcase-0ea5e9?style=for-the-badge&logo=github)](https://github.com/semihksz/toollarder-frontend-showcase)

### 🛒 YapıMarket — Laravel 12 e-ticaret platformu

Yapı malzemeleri odaklı full stack bir e-ticaret platformu. Ürünün tamamını yayınlamadan sipariş, fiyatlandırma ve katalog alanlarının nasıl tasarlandığını gösteren bir mimari vitrini.

- Kategoriye özel filtreler, SKU üretimi ve vergi/komisyon ayrımlı fiyatlandırma
- Tutarları sunucuda yeniden hesaplayan, stoğu veritabanı işlemi içinde doğrulayan ödeme adımı
- Altı durumlu sipariş yaşam döngüsü, PDF fatura ve e-posta bildirimleri

[![Repo](https://img.shields.io/badge/İncele-yapimarket--showcase-0ea5e9?style=for-the-badge&logo=github)](https://github.com/semihksz/yapimarket-showcase)

## 👥 Teknik Lideri Olduğum Projeler

Şirket ve müşteri projelerinde teknik ekip lideri olarak issue planlama, pull request testi ve staging ile production yayınlarını yürüttüm. Kaynak kodlar özel; her biri için teknolojileri ve geliştirme düzenini anlatan bir vitrin hazırladım.

| Proje | Öne çıkan teknolojiler | Vitrin |
| --- | --- | --- |
| 🎓 **Eğitim ve Koçluk Platformu** | Go, React, React Native, LiveKit, Helm | [İncele](https://github.com/semihksz/education-coaching-showcase) |
| ⏱️ **Personel Mesai Takip Sistemi** | Node.js, MongoDB, React, Expo | [İncele](https://github.com/semihksz/attendance-showcase) |
| 🧩 **Modüler Kurum Platformu** | Go, PostgreSQL, React, Turborepo, OpenAPI | [İncele](https://github.com/semihksz/modular-platform-showcase) |
| 📊 **Şube Operasyon Takip Paneli** | Next.js, TypeScript, PostgreSQL, Drizzle | [İncele](https://github.com/semihksz/operations-tracking-showcase) |
| 🤖 **Sosyal Medya ve İçerik Otomasyonu** | Python, n8n, Claude API, Docker | [İncele](https://github.com/semihksz/social-automation-showcase) |

Sunucu tarafında ayrıca projeleri yalıtılmış ortamlarda yayınlayan; otomatik deploy, geri alma, yedekleme ve izleme sunan ortak bir altyapı geliştirdik.

Detaylar için [portfolyoma](https://semihoksuz.com/) göz atabilirsin.

## 🧭 Mühendislik Prensiplerim

```text
✔ Her katmanın tek bir sorumluluğu olsun
✔ İş mantığı framework'ten bağımsız yaşasın
✔ Test, sonradan eklenen değil tasarımın parçası olsun
✔ Güvenlik, erişilebilirlik ve performans baştan düşünülsün
✔ Branch stratejisi net olsun: main / dev / feature / release / staging
```

## 📈 Katkı Grafiği

<div align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/semihksz/semihksz/output/github-contribution-grid-snake-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/semihksz/semihksz/output/github-contribution-grid-snake.svg">
<img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/semihksz/semihksz/output/github-contribution-grid-snake.svg">
</picture>
</div>

---

<div align="center">

### 🤝 Birlikte bir şeyler üretelim

Bir proje, iş birliği ya da sohbet için [LinkedIn](https://www.linkedin.com/in/semih-oksuz/) veya [e-posta](mailto:semihoksuz06@gmail.com) üzerinden ulaşabilirsin.

</div>
