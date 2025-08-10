# Assets Folder

This folder is for storing images, icons, and other media files for your portfolio website.

## 📁 Recommended Structure

```
assets/
├── images/           # Profile photos, project screenshots
├── icons/            # Custom icons (if not using Font Awesome)
├── documents/        # Resume, CV, certificates
└── README.md         # This file
```

## 🖼️ Image Guidelines

### Profile Photo
- **Recommended size**: 300x300px or 400x400px
- **Format**: JPG, PNG, or WebP
- **File size**: Keep under 200KB for fast loading

### Project Images
- **Recommended size**: 800x600px or 1200x800px
- **Format**: JPG, PNG, or WebP
- **File size**: Keep under 500KB each

### Icons
- **Recommended size**: 64x64px to 128x128px
- **Format**: SVG (preferred), PNG, or ICO
- **File size**: Keep under 50KB each

## 🔧 How to Use

1. **Replace Placeholders**: Update the HTML to use your actual images
2. **Optimize Images**: Compress images for web use
3. **Responsive Images**: Consider using different sizes for different devices
4. **Alt Text**: Always provide descriptive alt text for accessibility

## 📝 Example Usage

```html
<!-- Profile Photo -->
<img src="assets/images/profile-photo.jpg" alt="Sonu - Full Stack Developer" class="profile-image">

<!-- Project Screenshot -->
<img src="assets/images/ecommerce-project.jpg" alt="E-Commerce Platform Screenshot" class="project-image">
```

## 🚀 Performance Tips

- Use WebP format when possible for better compression
- Implement lazy loading for images below the fold
- Consider using CSS sprites for multiple small images
- Optimize images before uploading to reduce file sizes
