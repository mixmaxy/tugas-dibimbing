# Accessibility Improvement Report

## 1. Semantic HTML Structure

# BEFORE

<!-- Menggunakan div sebagai button -->
<div onclick="handleClick()">Klik</div>

<!-- Input tanpa label -->
<input type="text" placeholder="Nama">

- Screen reader tidak tahu ini tombol
- Tidak bisa diakses dengan Tab

# AFTER

<!-- Menggunakan button semantic -->
<button type="button" onclick="handleClick()">
    Klik Saya
</button>

<!-- Input dengan label yang proper -->

<label for="nama">Nama Lengkap</label>
<input type="text" id="nama" name="nama">

- Screen reader tahu ini tombol
- Bisa di-Tab dan diakses keyboard
- Semantik yang jelas

## 2. Visual Accessibility (Color Contrast)

# BEFORE

.button-div {
background: #666; /_ Abu-abu _/
color: #999; /_ Abu-abu muda _/
}

- Kontras terlalu rendah
- Tidak lolos WCAG AA
- Sulit dibaca untuk low vision users

# AFTER

.button-after {
background: #2c3e50; /_ Navy gelap _/
color: #ffffff; /_ Putih _/
}

- Kontras tinggi dan mudah dibaca
- Lolos WCAG AA

## 3. Touch Target Size

# BEFORE

.button-div {
padding: 8px 15px; /_ ~32px tinggi _/
}

- Terlalu kecil untuk touch
- Tidak lolos WCAG 2.2

.button-after {
padding: 14px 28px;
min-height: 44px; /_ ✅ WCAG minimum _/
min-width: 44px;
}

- Mudah diklik di semua perangkat
- Lolos WCAG 2.2

## 4. Keyboard Navigation & Focus Management

# BEFORE

.input-before {
outline: none;
}

- Keyboard users tidak tahu dimana mereka berada
- Melanggar WCAG 2.4.7 (Focus Visible)

# AFTER

input:focus {
border-color: #3498db;
outline: 3px solid rgba(52, 152, 219, 0.3);
outline-offset: 2px;
box-shadow: 0 0 0 4px rgba(52, 152, 219, 0.1);
}

button-after:focus {
outline: 3px solid #3498db;
outline-offset: 3px;
}

- Keyboard users tahu posisi focus
- Visual indicator yang jelas

## 5. Forms & Error Handling

# BEFORE

<!-- Tidak ada hubungan label-input -->
<input type="text" placeholder="Nama">

<!-- Error hanya pakai warna -->

<span style="color: red;">Error!</span>

- Screen reader tidak tahu label untuk input apa
- Error tidak deskriptif

# AFTER

<label for="email">
    Email Address <span class="required" aria-label="wajib">*</span>
</label>
<input 
    class="input-after"
    type="email" 
    id="email" 
    name="email"
    required
    aria-describedby="email-error"
    aria-required="true"
>

<!-- Error yang deskriptif dan accessible -->
<div 
    id="email-error" 
    class="error-after" 
    role="alert" 
    aria-live="polite"
>
    Email tidak valid
</div>

- Screen reader membaca label saat focus ke input
- Error message dibacakan otomatis (aria-live)
- Hubungan programatik yang jelas (for/id)
