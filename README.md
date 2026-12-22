# 🪸 Coral Draft

## 📌 Proje Durumu

> Bu proje, Coral Travel'daki staj sürecimde içerik üretimi ile geliştirme arasındaki akışı standartlaştırmak ve çıktıları hazır kod şablonlarına entegre etmek amacıyla geliştirdiğim ilk prototiptir. Stajımın sona ermesi nedeniyle geliştirmeye devam edemedim; sunumumun ardından fikir ekip tarafından devralınıp genişletilerek kullanıma alındı. Şirket, aktif olarak projeyi kullanıyor. Bu repo, ilk prototip ve konsept çalışması olarak arşivlenmiştir.

---

> **İçerik Yazarı İçin Standardizasyon, Yazılımcı İçin Otomasyon.**

`Coral Draft`, web platformları için içerik üreten yazarların (copywriter/SEO editörleri) serbest formatta hazırladığı dokümanları standart bir veri mimarisine oturtan, **yapılandırılmış bir içerik editörüdür (Structured Content Editor)**.

Google Docs veya serbest metin editörlerinin yarattığı "kirli HTML" ve "kuralsız format" problemlerini kökten çözer; hem yazarların kullanıcı deneyimini iyileştirir hem de yazılım ekibinin içerik entegrasyonu ve otomasyon süreçlerini sıfır maliyete indirir.

---

## 📐 Problem ve Motivasyon

Geleneksel içerik oluşturma süreçlerinde yazarlar genellikle Google Docs veya benzeri kelime işlemciler kullanır. Bu durum, teknik ekipler için ciddi operasyonel yükler yaratır:

- **Yapısal Düzensizlik:** H1, H2, H3 başlık hiyerarşilerinin rastgele kullanılması, web platformundaki tasarım düzenini ve SEO yapısını bozar.
- **Kirli HTML ve Inline Stiller:** Google Docs veya web sayfalarından yapılan kopyala-yapıştıralarda HTML içerisine `<div>`, `<style>`, font ve renk çöpleri sızar. Bu durum CMS'e veri aktarılırken tasarım kırılmalarına yol açar.
- **Yazılımcı Üzerindeki Planlama Yükü:** Tasarımcı ve geliştiriciler, her bir yeni makale veya sayfa için gelen metni manuel olarak incelemek, temizlemek ve frontend/CMS şablonlarına uygun hale getirmek zorunda kalır.

---

## 🎯 Vizyon ve Stratejik Değer

`Coral Draft`, içerik üretimini serbest metin formatından çıkarıp **Modüler Blok Tabanlı (Block-based AST)** bir veri modeline dönüştürür.

### 1. Kısa Vadeli Kazanım (Standardizasyon)

Yazarlara yalnızca belirlenmiş satır türlerini (H1–H4, Paragraf, Görsel Linki, Yazılımcıya Not) ve izin verilen biçimlendirmeleri (**Bold**, _Italic_, Link) kullanma imkanı tanır. Böylece yazılımcının "içeriği web formatına dönüştürme" yükü ortadan kalkar.

### 2. Uzun Vadeli Kazanım (Otomasyon Potansiyeli)

Sistemin ürettiği çıktı **temiz ve şematik bir JSON** veri yapısıdır. Bu yapı sayesinde:

- **Headless CMS Entegrasyonu:** İçerikler tek tıkla doğrudan veritabanına veya CMS mimarisine aktarılabilir.
- **CI/CD & Otomasyon Hatları:** Metinler üzerinde otomatik SEO analizi, dil kontrolü veya doğrudan canlıya alma otomasyonları (Pipeline) tetiklenebilir.

---

## ✨ Öne Çıkan Özellikler

- **🧱 Modüler Blok Mimarısı:** İçerik; Bloklar ve bu bloklara bağlı başlık/paragraf/görsel linki/geliştirici notu (`devnote`) satırları halinde yönetilir.
- **✍️ Temiz Rich Text Desteği:** Yapıştırmada dış biçimlendirmeleri ayıklayıp düz metin (`text/plain`) ekler; yazım sırasında `<div>` etiketlerini temizler, başlık/görsel linki dönüşümlerinde HTML etiketlerini soyar. `Ctrl+B`, `Ctrl+I`, `Ctrl+K` kısayolları ve format temizleme aracı içerir.
- **💾 Gerçek Zamanlı Yerel Otokayıt (Autosave Engine):** Debounce ve reaktif state tabanlı mekanizma ile taslaklar yerel `documents/` dizinine JSON olarak otomatik kaydedilir. Silinen taslaklar kalıcı olarak silinmek yerine `documents/deleted/` klasörüne zaman damgalı arşivlenir (Soft Delete).
- **🌐 Çoklu Dil Desteği (TR / RU / EN):** `translations.js` üzerinden Türkçe, Rusça ve İngilizce arayüz desteği (varsayılan `ru`, seçim `localStorage`'da saklanır).
- **📄 Çifte Dışa Aktarım (Dual Export):**
  - **JSON Export:** Web uygulamaları, API'ler ve CMS entegrasyonları için yapısını koruyan temiz AST çıktısı.
  - **DOCX Export:** Word uyumlu, zengin metin stillerini ve sarı vurgulu geliştirici notlarını (`docx.js` motoru ile) koruyan doküman çıktısı.

---

## 🏗️ Mimarisi ve Teknik Tasarım Kararları

Proje, frontend tarafında reaktif ve modüler bir mimari sunmak için **Vue 3 Composition API**, backend tarafında ise hafif ve hızlı bir servis katmanı için **Python Flask** üzerine kurgulanmıştır.

```text
+-----------------------------------------------------------------------+
| CORAL DRAFT                                                           |
+-----------------------------------------------------------------------+
|                                                                       |
| [ Content Input ] (Write / Paste Clean Text)                         |
| │                                                                     |
| ▼                                                                     |
| [ Content Clean-up & DOM Parser ] (Plain-text paste, strip <div>)      |
| │                                                                     |
| ▼                                                                     |
| [ Reactive State Manager ] (useEditor.js Composable)                 |
| │                                                                     |
| ├───────────────────────────────┐                                      |
| ▼                             ▼                                      |
| [ Autosave API / Flask ]       [ Export Engines ]                    |
| (Local JSON Storage)           ├── JSON Engine (Clean AST)            |
|                               └── DOCX Engine (docx.js Parser)        |
+-----------------------------------------------------------------------+
```

### Mühendislik Kararları ve Teknik İyileştirmeler

1. **`contenteditable` Tutarsızlıklarının Giderilmesi:**
   Tarayıcıların varsayılan `contenteditable` davranışları (paragraf ortasında `div` oluşturma, imlecin başa zıplaması vb.) özelleştirilmiş `getCursorPosition` ve `setCursorPosition` algoritmalarıyla tamamen soyutlanmıştır.
2. **Klavye Aksiyonları Sınır Koruması (Boundary Check):**
   `Ctrl + A` gibi çoklu seçim durumlarında silme eylemleri tespit edilerek tarayıcının doğal davranışı korunmuş; tekli imleç konumlarında ise güvenli blok birleştirme (`isCollapsed` kontrolü) devreye sokulmuştur.
3. **Regex Tabanlı Protokol Düzeltici:**
   Giriş yapılan linklerde `http/https` bulunmaması durumunda yerel dosya yolu karmaşasını önlemek adına dinamik URL standartlaştırma katmanı eklenmiştir.

---

## 📊 Veri Akışı ve JSON Şeması

Yazarın girdiği içerik arka planda şu temiz ve şematik yapıda saklanır:

```json
{
  "seo": {
    "h1": "Antalya Tatil Rehberi",
    "metaTitle": "Antalya Gezi Rehberi 2026",
    "metaDescription": "Antalya'da gezilecek yerler ve tatil rotaları.",
    "url": "antalya-gezi-rehberi"
  },
  "blocks": [
    {
      "name": "Giriş Bloğu",
      "lines": [
        {
          "type": "h1",
          "content": "Antalya Tatil Rehberi"
        },
        {
          "type": "p",
          "content": "Akdeniz'in en popüler tatil merkezlerinden biri olan Antalya'da <b>mutlaka görülmesi gereken</b> yerleri derledik. Detaylar için <a href=\"https://coral.ru\">sitemizi</a> ziyaret edin."
        }
      ]
    }
  ]
}
```

## 📁 Proje Yapısı

```text
coral-draft/
├── app.py                      # Flask API ve Dosya Yolu Yönetimi
├── requirements.txt            # Python Bağımlılıkları
├── run.bat                     # Windows Tek Tıkla Başlatma Betiği
├── static/
│   ├── css/
│   │   └── style.css           # Editör Stilleri ve Tipografi
│   └── js/
│       ├── app.js              # Vue 3 Ana Uygulama Girişi
│       ├── config/
│       │   ├── editorConfig.js # Satır Türleri ve Otokayıt Ayarları
│       │   └── translations.js # Çoklu Dil Sözlüğü (TR / RU / EN)
│       ├── composables/
│       │   └── useEditor.js    # Editör Mantığı, State ve DOM Yönetimi
│       ├── services/
│       │   ├── apiService.js   # Flask API Entegrasyon Katmanı
│       │   └── exportService.js# DOCX / JSON Export Motoru
│       └── utils/
│           └── helpers.js      # Yardımcı Araçlar ve Regex Süzgeçleri
├── templates/
│   └── index.html              # Ana Arayüz Şablonu
└── documents/                  # Saklanan Taslak JSON Verileri
    └── deleted/                # Arşivlenen (Soft Delete) Taslaklar
```

## 🚀 Kurulum ve Çalıştırma

- **Windows:** `run.bat` dosyasını çalıştırın (`.venv` oluşturur, bağımlılıkları kurar ve tarayıcıyı açar).
- **Manuel:** `pip install -r requirements.txt` ardından `python app.py` çalıştırıp `http://127.0.0.1:5213` adresine gidin.
- **API Endpoint'leri:** `GET /api/docs`, `POST /api/save`, `GET /api/doc/<doc_id>`, `DELETE /api/doc/<doc_id>`

---

# 🪸 Coral Draft

## 📌 Статус проекта

> Этот проект представляет собой первый прототип, созданный мной во время стажировки в Coral Travel для стандартизации рабочего процесса между контент-командой и разработкой с последующей интеграцией в готовые шаблоны кода. В связи с завершением стажировки я не смог продолжить его развитие; после презентации идея была подхвачена и расширена командой и впоследствии внедрена в работу. Компания активно использует проект. Данный репозиторий сохранён как архив первоначального прототипа и концепции.

---

> **Стандартизация для контент-редактора, автоматизация для разработчика.**

`Coral Draft` — это **структурированный редактор контента (Structured Content Editor)**, который преобразует документы, создаваемые авторами веб-контента (копирайтерами и SEO-редакторами) в свободном формате, в стандартизированную архитектуру данных.

Он полностью устраняет проблемы «грязного HTML» и «хаотичного форматирования», характерные для Google Docs и других текстовых редакторов, улучшая пользовательский опыт авторов и сводя практически к нулю затраты команды разработки на интеграцию контента и автоматизацию процессов.

---

## 📐 Проблема и мотивация

В традиционных процессах создания контента авторы обычно используют Google Docs или аналогичные текстовые редакторы. Это создает значительную операционную нагрузку для технических команд:

- **Нарушение структуры:** Случайное использование заголовков H1, H2, H3 приводит к нарушению визуальной структуры веб-страницы и ухудшению SEO.
- **Грязный HTML и встроенные стили:** При копировании из Google Docs или веб-страниц в HTML попадают лишние `<div>`, `<style>`, шрифты, цвета и другие ненужные элементы, что вызывает проблемы при переносе данных в CMS.
- **Дополнительная нагрузка на разработчиков:** Дизайнеры и разработчики вынуждены вручную анализировать, очищать и адаптировать каждый новый материал под шаблоны CMS или frontend.

---

## 🎯 Видение и стратегическая ценность

`Coral Draft` переводит процесс создания контента из свободного текстового формата в **модульную блочную модель данных (Block-based AST)**.

### 1. Краткосрочная выгода (Стандартизация)

Авторы могут использовать только заранее определенные типы строк (H1–H4, Параграф, Ссылка на изображение, Заметка для разработчика) и разрешенные элементы форматирования (**Bold**, _Italic_, Ссылка). Благодаря этому разработчикам больше не требуется вручную адаптировать контент для публикации.

### 2. Долгосрочная выгода (Потенциал автоматизации)

Результатом работы системы становится **чистая и структурированная JSON-модель данных**. Это открывает возможности для:

- **Интеграции с Headless CMS:** публикация материалов напрямую в базу данных или CMS одним нажатием.
- **CI/CD и автоматизации:** запуск автоматической SEO-проверки, языкового анализа или полного пайплайна публикации.

---

## ✨ Ключевые возможности

- **🧱 Модульная блочная архитектура:** Контент организован в блоки, содержащие строки заголовков, параграфов, ссылок на изображения и заметок для разработчика (`devnote`).
- **✍️ Чистая поддержка Rich Text:** Вставка выполняется как простой текст (`text/plain`) без внешнего форматирования; при вводе удаляются лишние теги `<div>`, а при переходе к заголовкам и ссылкам на изображения очищаются HTML-теги. Поддерживаются сочетания клавиш `Ctrl+B`, `Ctrl+I`, `Ctrl+K` и сброс форматирования.
- **💾 Локальное автосохранение в реальном времени (Autosave Engine):** Debounce- и reactive state-механизм автоматически сохраняет черновики в локальную папку `documents/` в формате JSON. Удалённые черновики перемещаются в архив `documents/deleted/` с меткой времени (Soft Delete).
- **🌐 Мультиязычность (TR / RU / EN):** Интерфейс поддерживает турецкий, русский и английский языки через `translations.js` (по умолчанию `ru`, выбор сохраняется в `localStorage`).
- **📄 Двойной экспорт (Dual Export):**
  - **Экспорт в JSON:** Чистая AST-структура для веб-приложений, API и интеграции с CMS.
  - **Экспорт в DOCX:** Документ Microsoft Word с сохранением форматирования и жёлтым выделением заметок для разработчика благодаря движку `docx.js`.

---

## 🏗️ Архитектура и технические решения

Проект построен на **Vue 3 Composition API** для реализации реактивной и модульной архитектуры на стороне frontend и на **Python Flask** для легковесного и быстрого backend-сервиса.

```text
+-----------------------------------------------------------------------+
| CORAL DRAFT                                                           |
+-----------------------------------------------------------------------+
|                                                                       |
| [ Content Input ] (Write / Paste Clean Text)                         |
| │                                                                     |
| ▼                                                                     |
| [ Content Clean-up & DOM Parser ] (Plain-text paste, strip <div>)      |
| │                                                                     |
| ▼                                                                     |
| [ Reactive State Manager ] (useEditor.js Composable)                 |
| │                                                                     |
| ├───────────────────────────────┐                                      |
| ▼                             ▼                                      |
| [ Autosave API / Flask ]       [ Export Engines ]                    |
| (Local JSON Storage)           ├── JSON Engine (Clean AST)            |
|                               └── DOCX Engine (docx.js Parser)        |
+-----------------------------------------------------------------------+
```

### Ключевые инженерные решения

1. **Устранение недостатков `contenteditable`:**  
   Стандартное поведение браузеров (`div` внутри абзацев, скачки курсора и т.д.) полностью абстрагировано с помощью собственных алгоритмов `getCursorPosition` и `setCursorPosition`.

2. **Защита граничных сценариев при работе с клавиатурой (Boundary Check):**  
   При массовом выделении (`Ctrl + A`) сохраняется стандартное поведение браузера, тогда как при одиночном курсоре используется безопасное объединение блоков с проверкой `isCollapsed`.

3. **Коррекция URL на основе регулярных выражений:**  
   Если пользователь вводит ссылку без `http/https`, система автоматически приводит её к корректному формату, предотвращая интерпретацию как локального пути.

---

## 📊 Поток данных и схема JSON

Контент, созданный автором, хранится в следующей чистой и структурированной форме:

```json
{
  "seo": {
    "h1": "Путеводитель по отдыху в Анталье",
    "metaTitle": "Путеводитель по Анталье 2026",
    "metaDescription": "Места для посещения и туристические маршруты в Анталье.",
    "url": "antalya-gezi-rehberi"
  },
  "blocks": [
    {
      "name": "Вводный блок",
      "lines": [
        {
          "type": "h1",
          "content": "Путеводитель по отдыху в Анталье"
        },
        {
          "type": "p",
          "content": "Мы собрали <b>места, которые обязательно стоит посетить</b> в Анталье — одном из самых популярных курортов Средиземноморья. Подробнее смотрите на <a href=\"https://coral.ru\">нашем сайте</a>."
        }
      ]
    }
  ]
}
```

## 📁 Структура проекта

```text
coral-draft/
├── app.py                      # Flask API и управление файловыми путями
├── requirements.txt            # Зависимости Python
├── run.bat                     # Скрипт запуска в один клик для Windows
├── static/
│   ├── css/
│   │   └── style.css           # Стили редактора и типографика
│   └── js/
│       ├── app.js              # Точка входа Vue 3
│       ├── config/
│       │   ├── editorConfig.js # Типы строк и настройки автосохранения
│       │   └── translations.js # Словарь локализации (TR / RU / EN)
│       ├── composables/
│       │   └── useEditor.js    # Логика редактора, состояние и работа с DOM
│       ├── services/
│       │   ├── apiService.js   # Слой интеграции с Flask API
│       │   └── exportService.js# Механизм экспорта DOCX / JSON
│       └── utils/
│           └── helpers.js      # Вспомогательные функции и Regex-фильтры
├── templates/
│   └── index.html              # Основной шаблон интерфейса
└── documents/                  # Сохраненные JSON-черновики
    └── deleted/                # Архив удаленных черновиков (Soft Delete)
```

## 🚀 Установка и запуск

- **Windows:** Запустите `run.bat` (создаст `.venv`, установит зависимости и откроет браузер).
- **Вручную:** `pip install -r requirements.txt`, затем `python app.py` и откройте `http://127.0.0.1:5213`.
- **API-эндпоинты:** `GET /api/docs`, `POST /api/save`, `GET /api/doc/<doc_id>`, `DELETE /api/doc/<doc_id>`

---

# 🪸 Coral Draft

## 📌 Project Status

> This project is the initial prototype I built during my internship at Coral Travel to standardize the workflow between content writers and developers, with the goal of feeding structured output directly into ready-made code templates. Since my internship came to an end, I was unable to continue developing it; following my presentation, the team picked up the concept, expanded it further, and put it into use. The company is actively using the project. This repository is kept archived as the original prototype and proof of concept.

---

> **Standardization for Content Writers, Automation for Developers.**

`Coral Draft` is a **Structured Content Editor** that transforms free-form documents created by web content writers (copywriters and SEO editors) into a standardized data architecture.

It fundamentally eliminates the problems of "dirty HTML" and "unstructured formatting" commonly produced by Google Docs and similar text editors, improving the writing experience while reducing the development team's content integration and automation costs to virtually zero.

---

## 📐 Problem & Motivation

In traditional content creation workflows, writers typically use Google Docs or similar word processors. While convenient for authors, this introduces significant operational overhead for technical teams:

- **Structural Inconsistency:** Random use of H1, H2, and H3 heading hierarchies disrupts both the website's visual consistency and its SEO structure.
- **Dirty HTML & Inline Styles:** Copy-pasting content from Google Docs or web pages introduces unnecessary `<div>` elements, `<style>` tags, fonts, colors, and other unwanted markup, often breaking layouts during CMS integration.
- **Developer Overhead:** Designers and developers must manually inspect, clean, and adapt every article before it can be integrated into the frontend or CMS templates.

---

## 🎯 Vision & Strategic Value

`Coral Draft` transforms content creation from free-form text into a **Modular Block-based AST (Abstract Syntax Tree)** data model.

### 1. Short-Term Benefit (Standardization)

Writers are limited to predefined line types (H1–H4, Paragraph, Image Link, Developer Note) and approved formatting options (**Bold**, _Italic_, and Links). This completely removes the developer's responsibility of converting raw content into production-ready web content.

### 2. Long-Term Benefit (Automation Potential)

The editor produces a **clean, structured JSON** output. This enables:

- **Headless CMS Integration:** Content can be published directly into databases or CMS platforms with a single click.
- **CI/CD & Automation Pipelines:** Automatic SEO validation, language analysis, or even fully automated publishing workflows can be triggered without manual intervention.

---

## ✨ Key Features

- **🧱 Modular Block Architecture:** Content is organized into blocks containing headings, paragraphs, image links, and developer note (`devnote`) lines.
- **✍️ Clean Rich Text Support:** Pastes as plain text (`text/plain`) to strip external formatting, removes extra `<div>` tags during input, and strips HTML tags when switching to heading/image link lines. Includes `Ctrl+B`, `Ctrl+I`, `Ctrl+K` shortcuts and format clearing.
- **💾 Real-Time Local Autosave (Autosave Engine):** Debounce- and reactive state-based autosave writes drafts as JSON files into the local `documents/` directory. Deleted drafts are moved to `documents/deleted/` with a timestamp (Soft Delete) instead of being permanently removed.
- **🌐 Multi-Language Support (TR / RU / EN):** Turkish, Russian, and English UI via `translations.js` (defaults to `ru`, preference saved in `localStorage`).
- **📄 Dual Export System:**
  - **JSON Export:** Clean AST output designed for web applications, APIs, and CMS integrations.
  - **DOCX Export:** Microsoft Word-compatible documents preserving rich text formatting and yellow-highlighted developer notes using the `docx.js` engine.

---

## 🏗️ Architecture & Technical Design Decisions

The frontend is built with **Vue 3 Composition API**, providing a reactive and modular architecture, while the backend leverages **Python Flask** as a lightweight and high-performance service layer.

```text
+-----------------------------------------------------------------------+
| CORAL DRAFT                                                           |
+-----------------------------------------------------------------------+
|                                                                       |
| [ Content Input ] (Write / Paste Clean Text)                         |
| │                                                                     |
| ▼                                                                     |
| [ Content Clean-up & DOM Parser ] (Plain-text paste, strip <div>)      |
| │                                                                     |
| ▼                                                                     |
| [ Reactive State Manager ] (useEditor.js Composable)                 |
| │                                                                     |
| ├───────────────────────────────┐                                      |
| ▼                             ▼                                      |
| [ Autosave API / Flask ]       [ Export Engines ]                    |
| (Local JSON Storage)           ├── JSON Engine (Clean AST)            |
|                               └── DOCX Engine (docx.js Parser)        |
+-----------------------------------------------------------------------+
```

### Engineering Decisions

1. **Eliminating `contenteditable` Inconsistencies:**  
   Native browser behaviors such as unexpected `<div>` creation, cursor jumping, and inconsistent editing are fully abstracted through custom `getCursorPosition` and `setCursorPosition` algorithms.

2. **Keyboard Boundary Protection:**  
   Bulk selections (`Ctrl + A`) preserve the browser's native behavior, while single-caret operations safely merge blocks using `isCollapsed` boundary checks.

3. **Regex-Based URL Normalization:**  
   Links entered without `http://` or `https://` are automatically normalized, preventing browsers from interpreting them as local file paths.

---

## 📊 Data Flow & JSON Schema

Content created by the writer is stored internally in the following clean and structured format:

```json
{
  "seo": {
    "h1": "Antalya Vacation Guide",
    "metaTitle": "Antalya Travel Guide 2026",
    "metaDescription": "Places to visit and travel routes in Antalya.",
    "url": "antalya-gezi-rehberi"
  },
  "blocks": [
    {
      "name": "Introduction Block",
      "lines": [
        {
          "type": "h1",
          "content": "Antalya Vacation Guide"
        },
        {
          "type": "p",
          "content": "We've compiled the <b>must-see destinations</b> in Antalya, one of the Mediterranean's most popular holiday destinations. Visit <a href=\"https://coral.ru\">our website</a> for more details."
        }
      ]
    }
  ]
}
```

## 📁 Project Structure

```text
coral-draft/
├── app.py                      # Flask API & File Management
├── requirements.txt            # Python Dependencies
├── run.bat                     # One-Click Windows Launcher
├── static/
│   ├── css/
│   │   └── style.css           # Editor Styling & Typography
│   └── js/
│       ├── app.js              # Vue 3 Application Entry Point
│       ├── config/
│       │   ├── editorConfig.js # Line Types & Autosave Config
│       │   └── translations.js # Localization Dictionary (TR / RU / EN)
│       ├── composables/
│       │   └── useEditor.js    # Editor Logic, State & DOM Management
│       ├── services/
│       │   ├── apiService.js   # Flask API Integration Layer
│       │   └── exportService.js# DOCX / JSON Export Engine
│       └── utils/
│           └── helpers.js      # Utility Functions & Regex Helpers
├── templates/
│   └── index.html              # Main Interface Template
└── documents/                  # Stored JSON Draft Files
    └── deleted/                # Archived (Soft-Deleted) Drafts
```

## 🚀 Getting Started

- **Windows:** Run `run.bat` (creates `.venv`, installs dependencies, and opens the browser).
- **Manual:** Run `pip install -r requirements.txt`, then `python app.py`, and visit `http://127.0.0.1:5213`.
- **API Endpoints:** `GET /api/docs`, `POST /api/save`, `GET /api/doc/<doc_id>`, `DELETE /api/doc/<doc_id>`
