# ערב הניגונים - גלריית זיכרונות 🎵

A beautiful, dynamic gallery showcasing cherished photos and videos from an unforgettable singing evening. This project features a prominent 8:46-minute group song video as the centerpiece, complemented by an elegant masonry gallery of memories.

## ✨ Features

- **Featured Video Player** - The full 8:46-minute shared song takes center stage
- **Interactive Gallery** - Masonry grid displaying all 8 photo and video items
- **Full-Screen Modal** - Click any thumbnail to view in an immersive glassmorphism modal
- **High-Quality Media** - Direct Google Photos URLs optimized for crisp playback
- **RTL Hebrew Support** - Right-to-left layout for Hebrew text
- **Responsive Design** - Perfectly optimized for mobile and desktop
- **Dark CyberNexus Theme** - Deep black background with vibrant blue accents
- **Smooth Animations** - Elegant hover effects and transitions
- **WhatsApp Ready** - OpenGraph meta tags for beautiful link previews

## 🚀 Quick Start

Simply open `index.html` in any modern web browser. No build process or dependencies required!

## 📦 Deployment to Cloudflare Pages

### Option 1: GitHub Integration (Recommended)

1. Push this repository to GitHub
2. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. Navigate to **Pages** → **Create a project**
4. Select **Connect to Git**
5. Choose your repository
6. Configure build settings:
   - **Build command**: (leave empty)
   - **Build output directory**: `/`
7. Click **Save and Deploy**

Your site will be live at `https://your-project.cloudflare.pages.dev`

### Option 2: Direct Upload

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Navigate to **Pages** → **Create a project**
3. Select **Direct Upload**
4. Drag and drop the `index.html` file
5. Click **Deploy**

### Custom Domain (Optional)

1. In your Pages project, go to **Custom domains**
2. Click **Set up a custom domain**
3. Follow the DNS configuration instructions

## 🔧 Tech Stack

- **HTML5** - Semantic markup with video element support
- **CSS3** - Glassmorphism effects, flexbox, CSS Grid, responsive media queries
- **Vanilla JavaScript** - No frameworks or libraries
- **Google Photos** - Direct `lh3.googleusercontent.com` URLs for media hosting

### Why Single-File Architecture?

- Zero build tools or dependencies
- Instant deployment
- No JavaScript framework overhead
- Perfect for Cloudflare Pages static hosting
- Easy to maintain and share

## 🖼️ Updating Google Photos URLs

If you need to update media URLs in the future:

1. Open `index.html` in a text editor
2. Locate the `GALLERY_ITEMS` constant in the `<script>` section
3. Update URLs while maintaining this format:

```javascript
const GALLERY_ITEMS = [
  {
    url: 'https://lh3.googleusercontent.com/pw/YOUR_ID_HERE',
    type: 'video', // or 'photo'
    id: 'unique-identifier'
  }
];
```

4. For the featured video, update `FEATURED_VIDEO_URL`
5. Save and redeploy

### Google Photos URL Tips

- **High-quality images**: Append `=w2048` to photo URLs
- **Video quality**: Append `=dv` to video URLs
- **Thumbnail generation**: The app automatically creates thumbnails from `=w400-h300-c`
- Ensure URLs are from **shared albums** or **public links**

## 🎨 Customization

### Theme Colors

Modify CSS variables in the `<style>` section:

```css
:root {
  --bg-primary: #0a0a0f;     /* Deep black background */
  --accent-blue: #00d4ff;     /* Vibrant blue accent */
  --text-primary: #ffffff;    /* White text */
  --text-secondary: #a0a0a0;  /* Gray text */
}
```

### Layout Adjustments

- **Gallery columns**: Adjust `.masonry-grid` grid template columns
- **Featured video size**: Modify `.featured-video-wrapper` max-width
- **Modal behavior**: Customize `.modal` backdrop-filter blur effect

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile Safari (iOS 14+)
- Chrome Mobile

All modern browsers with HTML5 video and CSS backdrop-filter support.

## 🔒 Privacy & Performance

- **No tracking** - Zero analytics or third-party scripts
- **No cookies** - Fully stateless application
- **Lazy loading** - Gallery items load progressively for fast initial render
- **CDN delivery** - Cloudflare's global network ensures low latency
- **Direct media links** - No unnecessary proxy servers

## 📄 File Structure

```
.
├── index.html        # Complete single-file application
├── .gitignore       # Git ignore rules
├── .env.example     # Empty example (no secrets needed)
└── README.md        # This file
```

## 🐛 Troubleshooting

### Videos Not Playing

- Ensure Google Photos URLs are from **shared/public albums**
- Check browser console for CORS or network errors
- Verify URLs end with `=dv` for video quality parameter

### Gallery Items Not Loading

- Open browser DevTools Network tab
- Check if image/video requests return 200 status
- URLs might have expired - regenerate from Google Photos

### Modal Not Closing

- ESC key and click-outside both trigger close
- Check browser console for JavaScript errors
- Clear cache and hard reload (Ctrl+Shift+R)

## 🤝 Contributing

This is a personal memory gallery, but feel free to fork and adapt for your own events!

## 📜 License

Personal project - all media content remains private property of the event participants.

---

**Made with ❤️ for an unforgettable singing evening**

*Last updated: 2024*