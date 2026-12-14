> **Uyarı:** Bu içerik, SCÜ Şarkışla UBYO Web Programlama I dersi kapsamında eğitim amaçlı derlenmiştir. Orijinal dokümantasyon kaynakları kendi lisanslarına tabidir. Bu çalışmanın hiçbir ticari amacı yoktur.

# Soru-Cevap (QA) — Web Forms, HTTP ve Client-Side Toolchain

**Ders:** Web Programlama I  
**Modül:** 07-extension-modules-2 (Extension Modules — 2. Grup)  
**Konu:** Web Forms, Constraint Validation API, HTTP İletişimi ve Client-Side Toolchain (Node/npm, Vite, Bundlers)  
**Takım:** Ş.B. Mimari  
**Ekip:** Musa Korkut (Çeviri), Mert Özsoy (Uygulama & Kod), Yaren Soysal (Sunum), Turan Tosun (Soru-Cevap)  
**Zorluk:** ⭐⭐⭐⭐ Orta-İleri Düzey

---

## Sorular

### 1. Soru ⭐⭐⭐⭐

```html
<form id="uploadForm" action="/api/avatar" method="POST">
  <input type="text" name="username" value="mert_ozsoy">
  <input type="file" name="avatar" accept="image/png">
  <button type="submit">Yükle</button>
</form>

<script>
  const form = document.getElementById("uploadForm");
  form.addEventListener("submit", async (e) => {
    e.preventDefault();
    const formData = new FormData(form);
    await fetch("/api/avatar", {
      method: "POST",
      headers: { "Content-Type": "multipart/form-data" },
      body: formData
    });
  });
</script>
```

JS olmadan gönderilse dosya neden ulaşmaz? JS ile gönderilince sunucu neden hata döndürür?

---

### 2. Soru ⭐⭐⭐⭐

```json
{
  "name": "sbmimari-studio",
  "version": "1.0.0",
  "dependencies": {
    "super-validator": "^2.4.1",
    "axios": "~1.6.2",
    "vite": "^5.0.0"
  },
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

```bash
# Yeni yayınlanan sürümler: super-validator@2.5.0, axios@1.7.0, vite@6.0.0
rm -rf node_modules package-lock.json
npm install
```

Kurulum sonrası hangi paket yeni sürüme geçer, hangileri geçmez? `package-lock.json` sürümlerini birebir kurmak için hangi komut kullanılır?

---

### 3. Soru ⭐⭐⭐⭐

```html
<form id="serverForm" action="/deploy" method="POST">
  <label for="srvCode">Sunucu Kodu:</label>
  <input type="text" id="srvCode" name="srvCode"
         pattern="^SRV-[0-9]{4}$"
         minlength="8"
         maxlength="8"
         placeholder="SRV-1024">
  <button type="submit">Deploy Et</button>
</form>

<script>
  const input = document.getElementById("srvCode");
  console.log(input.validity.patternMismatch, input.validity.valid);
</script>
```

Alan tamamen boşken konsolda ne yazar ve form gönderilir mi? Neden?

---

### 4. Soru ⭐⭐⭐⭐

```html
<form id="techForm">
  <label><input type="checkbox" name="services" value="Auth-API" checked> Auth</label>
  <label><input type="checkbox" name="services" value="Payment-Gateway" checked> Payment</label>
  <label><input type="checkbox" name="services" value="Logger-Service" checked> Logger</label>
  <input type="text" name="env" value="prod" readonly>
  <input type="text" name="secret" value="v2" disabled>
  <button type="submit">Kaydet</button>
</form>

<script>
  const form = document.getElementById("techForm");
  form.addEventListener("submit", (e) => {
    e.preventDefault();
    const formData = new FormData(form);
    const payload = Object.fromEntries(formData);
    console.log(payload);
  });
</script>
```

Form gönderildiğinde konsolda ne yazar? Tüm `services` değerleri hangi metotla alınır?

---

### 5. Soru ⭐⭐⭐⭐

```javascript
// dosya-a.js (100 fonksiyonluk modül)
const { validateIPv4 } = require("./network-tools.js");
const ip = "10.0.0.1";
if (validateIPv4(ip)) {
  console.log("Geçerli IP:", ip);
}

// dosya-b.js (100 fonksiyonluk modül)
import { validateIPv4 } from "./network-tools.js";
const ip = "10.0.0.1";
if (validateIPv4(ip)) {
  console.log("Geçerli IP:", ip);
}
```

Build sonrası kullanılmayan 99 fonksiyon neden yalnızca `dosya-b.js`'te paketten atılır? Bu optimizasyonun adı nedir?

---

## Cevap Anahtarı

1. Formda `enctype="multipart/form-data"` eksik olduğu için yalnızca dosya adı gider. `fetch`'te `Content-Type` elle yazılırsa tarayıcının otomatik eklediği `boundary` ezilir.
2. Sadece `super-validator` (`2.5.0`) güncellenir; `~` yalnızca patch'e izin verdiği için `axios`, `^` major sürümü geçirmediği için `vite` güncellenmez. Birebir kurulum için `npm ci` kullanılır.
3. `false true` yazar ve form gönderilir. `required` yoksa `pattern` ve `minlength` boş alanda kontrol edilmez.
4. `{ services: "Logger-Service", env: "prod" }` yazar (`disabled` alan `FormData`'ya alınmaz, `Object.fromEntries` aynı anahtarı ezer). Tümü `formData.getAll("services")` ile alınır.
5. Adı **Tree-Shaking**'dir. CommonJS (`require`) dinamiktir, derleme anında analiz edilemez; ES Modules (`import/export`) statiktir, kullanılmayan kodlar ayıklanabilir.
