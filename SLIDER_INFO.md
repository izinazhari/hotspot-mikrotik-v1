# Slider Configuration Guide

## Slider Specifications

### Lokasi
- **Posisi**: Di bawah form login
- **Container Width**: Max 1200px (responsive)
- **Tinggi**: 600px (desktop), 350px (mobile)

### Gambar yang Diperlukan
Letakkan 3 gambar di folder `img/` dengan nama dan ukuran:

| Nama File | Ukuran | Path |
|-----------|--------|------|
| slider-1.jpg | 1200 x 600 px | img/slider-1.jpg |
| slider-2.jpg | 1200 x 600 px | img/slider-2.jpg |
| slider-3.jpg | 1200 x 600 px | img/slider-3.jpg |

### Fitur Slider

✅ **Auto-Play**: Berputar otomatis setiap 5 detik  
✅ **Manual Navigation**: Tombol prev/next dengan Font Awesome icons  
✅ **Dot Indicators**: 3 dot untuk indikator slide (clickable)  
✅ **Drag/Swipe Support**: Bisa digeser dengan mouse/touch  
✅ **Responsive Design**: Menyesuaikan ukuran pada mobile  
✅ **Smooth Transition**: Animasi 0.5 detik antar slide  

### Fitur Interaktif

#### Navigasi dengan Button
- Click tombol `<` (Prev) untuk slide sebelumnya
- Click tombol `>` (Next) untuk slide berikutnya

#### Navigasi dengan Dot
- Click dot untuk langsung ke slide tertentu
- Dot yang aktif akan highlight/scale

#### Swipe/Drag
- **Desktop**: Klik & drag ke kiri/kanan
- **Mobile**: Swipe ke kiri/kanan
- Threshold drag: minimal 50px untuk trigger slide

#### Auto-Play Behavior
- Otomatis rotate setiap 5 detik
- Auto-play reset ketika user melakukan interaksi (click/drag)
- Cycle: Slide 1 → 2 → 3 → 1 (loop)

## Customization

### Mengubah Delay Auto-Play
Edit file `login.html`, cari di bagian script:
```javascript
function startAutoPlay() {
    autoPlayInterval = setInterval(nextSlide, 5000); // Ubah 5000 ke nilai lain (ms)
}
```

Contoh:
- `3000` = 3 detik
- `5000` = 5 detik
- `8000` = 8 detik

### Mengubah Drag Threshold
Cari variabel:
```javascript
const DRAG_THRESHOLD = 50; // Minimal 50px untuk trigger slide
```

Ubah nilai untuk membuat drag lebih/kurang sensitif.

### Mengubah Ukuran Slider
Edit CSS di `login.html`:
```css
.slider-container {
    max-width: 1200px;
    height: 600px;
}

@media (max-width: 768px) {
    .slider-container {
        height: 350px; /* Ubah height untuk mobile */
    }
}
```

## HTML Structure

```html
<!-- Image Slider Section -->
<div class="slider-container">
    <div class="slider-wrapper" id="sliderWrapper">
        <!-- Slides -->
        <div class="slider-item" style="background-image: url('img/slider-1.jpg');"></div>
        <div class="slider-item" style="background-image: url('img/slider-2.jpg');"></div>
        <div class="slider-item" style="background-image: url('img/slider-3.jpg');"></div>
    </div>
    
    <!-- Navigation -->
    <button class="slider-arrow prev">← Prev</button>
    <button class="slider-arrow next">Next →</button>
    
    <!-- Dots -->
    <div class="slider-controls">
        <button class="slider-dot active"></button>
        <button class="slider-dot"></button>
        <button class="slider-dot"></button>
    </div>
</div>
```

## Styling Details

### Slider Container
- Background: Gradient dengan overlay
- Border Radius: 12px
- Shadow: 0 10px 40px rgba(0,0,0,0.2)
- Responsive: Max-width di desktop, full-width di mobile

### Navigation Buttons
- Posisi: Left/Right side (50% dari height)
- Background: Semi-transparent white (30-60% on hover)
- Icon: Font Awesome chevron-left/chevron-right
- Responsive: Smaller size pada mobile

### Dot Indicators
- Posisi: Bottom center
- Size: 12x12px (scale 1.2 when active)
- Color: White when active, semi-transparent when inactive
- Spacing: 12px gap

## Browser Support

✅ Chrome/Chromium (Latest)
✅ Firefox (Latest)
✅ Safari (Latest)
✅ Edge (Latest)
✅ Mobile browsers (Touch support)

## Troubleshooting

**Gambar tidak tampil?**
- Pastikan file sudah ada di folder `img/`
- Pastikan nama file exact: `slider-1.jpg`, `slider-2.jpg`, `slider-3.jpg`
- Check console untuk error messages

**Slider tidak bergerak?**
- Pastikan JavaScript enabled di browser
- Check file `login.html` tidak corrupt
- Refresh page dan clear cache

**Auto-play tidak jalan?**
- Click di slider area untuk trigger
- Check interval value di JavaScript
- Scroll ke slider untuk melihatnya

---
**Last Updated**: January 15, 2026
