> **Uyarı:** Bu içerik, SCÜ Şarkışla UBYO Web Programlama I dersi kapsamında eğitim amaçlı derlenmiştir. Orijinal dokümantasyon kaynakları kendi lisanslarına tabidir. Bu çalışmanın hiçbir ticari amacı yoktur.

# Soru-Cevap (QA) — Web Forms, HTTP ve Client-Side Toolchain

**Ders:** Web Programlama I  
**Modül:** 07-extension-modules-2 (Extension Modules — 2. Grup)  
**Konu:** Web Forms, Constraint Validation API, HTTP İletişimi ve Client-Side Toolchain (Node/npm, Vite, Bundlers)  
**Takım:** Ş.B. Mimari  
**Ekip:** Musa Korkut (Çeviri), Mert Özsoy (Uygulama & Kod), Yaren Soysal (Sunum), Turan Tosun (Soru-Cevap)

---

### Soru 1 — Dosya Yükleme (`enctype` ve `FormData`)

Bir HTML formundan sunucuya fotoğraf (dosya) göndermek için `<form>` etiketine hangi öznitelik **mutlaka** eklenmelidir?

- A) `method="GET"`
- B) `enctype="multipart/form-data"`
- C) `type="file"`
- D) `content="binary"`

* **Cevap:** **B** — Varsayılan form ayarı dosya içeriğini gönderemez; dosya yüklemek için `enctype="multipart/form-data"` şarttır. (`fetch` ile `FormData` kullanırken ise `Content-Type` başlığı hiç yazılmaz, tarayıcıya bırakılır.)

---

### Soru 2 — npm Sürüm Kilitleme

Ekip çalışmalarında `package-lock.json` dosyasındaki **birebir aynı** paket sürümlerini sıfırdan kurmak için hangi komut çalıştırılır?

- A) `npm start`
- B) `npm update`
- C) `npm ci`
- D) `npm init`

* **Cevap:** **C** — `npm ci` (Clean Install), `package-lock.json` dosyasındaki kesin sürümleri indirir ve sürüm uyuşmazlığını önler.

---

### Soru 3 — Form Doğrulama (`required` ve `pattern`)

Bir `<input>` etiketinde `pattern` ve `minlength="8"` var ama **`required` yok**. Kullanıcı kutuyu **boş bırakıp** gönderirse ne olur?

- A) Form sorunsuz gönderilir.
- B) Tarayıcı `tooShort` hatası verir.
- C) Tarayıcı `patternMismatch` hatası verir.
- D) Sayfa çöker.

* **Cevap:** **A** — `required` özniteliği yoksa, `pattern` ve `minlength` boş bırakılan alanı kontrol etmez; form geçerli sayılır.

---

### Soru 4 — Çoklu Checkbox Verisi Alma

Aynı `name="services"` adına sahip 3 işaretli checkbox'ın **tamamını** bir dizi (array) olarak almak için `FormData`'nın hangi metodu kullanılır?

- A) `Object.fromEntries(formData)`
- B) `formData.get("services")`
- C) `formData.getAll("services")`
- D) `formData.set("services")`

* **Cevap:** **C** — `Object.fromEntries` sadece en son değeri alır; aynı isimdeki tüm seçimleri dizi olarak almak için `formData.getAll()` kullanılır.

---

### Soru 5 — ES Modules ve Tree-Shaking

Proje derlenirken (build) kullanılmayan kodların paketten atılıp dosya boyutunun küçültülmesi işlemine ne ad verilir?

- A) Tree-Shaking
- B) Debugging
- C) Routing
- D) Caching

* **Cevap:** **A** — **Tree-Shaking** (ölü kod ayıklama), ES Modules (`import/export`) kullanıldığında gereksiz fonksiyonları paketten atarak boyutu küçültür.
