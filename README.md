# Advik Vivan - AI/ML Portfolio Website

A modern, responsive portfolio website showcasing AI/ML projects and expertise with smooth animations and interactive 3D elements.

## 🚀 Features

- **Modern Design**: Clean, minimalist interface with professional styling
- **Smooth Animations**: Framer Motion powered transitions and micro-interactions
- **3D Interactive Elements**: Three.js/React Three Fiber 3D model integration
- **Mobile-First**: Fully responsive design optimized for all devices
- **Accessibility**: WCAG compliant with reduced motion support
- **Performance Optimized**: Lazy loading and optimized bundle sizes

## 🛠️ Tech Stack

- **Frontend**: React 18, JavaScript ES6+
- **Animations**: Framer Motion, Lottie React
- **3D Graphics**: Three.js, React Three Fiber, Drei
- **Styling**: CSS3 with CSS Variables, Flexbox, Grid
- **Build Tool**: Create React App
- **Performance**: Intersection Observer API, Lazy Loading

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/advik-vivan/portfolio-website.git
cd portfolio-website
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view in browser.

## 🎨 Customization

### Colors & Theme
Edit CSS variables in `src/index.css`:
```css
:root {
  --primary: #2563eb;
  --accent: #f59e0b;
  --bg-primary: #ffffff;
  /* ... */
}
```

### Content
Update personal information in component files:
- `src/components/Hero.js` - Main introduction
- `src/components/About.js` - Professional summary
- `src/components/Experience.js` - Work history
- `src/components/Projects.js` - Project showcase

### 3D Model
Replace the default 3D model in `src/components/Hero.js`:
1. Add your `.glb` file to `public/assets/`
2. Update the model path in the component
3. Ensure DRACO compression for optimal loading

## 📱 Responsive Breakpoints

- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## ♿ Accessibility Features

- Keyboard navigation support
- Screen reader compatible
- High contrast mode support
- Reduced motion preferences respected
- ARIA labels and semantic HTML

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Netlify/Vercel
1. Connect your GitHub repository
2. Set build command: `npm run build`
3. Set publish directory: `build`

## 📊 Performance Budget

- Initial bundle: < 300KB (excluding 3D assets)
- 3D model: < 2MB compressed
- First Contentful Paint: < 2s
- Largest Contentful Paint: < 3s

## 🔧 Development Notes

### Animation Implementation
```javascript
// Hero entrance animation
const heroVariants = {
  hidden: { opacity: 0, y: 50 },
  visible: { 
    opacity: 1, 
    y: 0,
    transition: { duration: 0.8, ease: [0.22, 0.9, 0.35, 1] }
  }
};
```

### 3D Model Integration
```javascript
// Basic 3D setup with OrbitControls
<Canvas camera={{ position: [0, 0, 5] }}>
  <ambientLight intensity={0.5} />
  <pointLight position={[10, 10, 10]} />
  <Model />
  <OrbitControls enableZoom={false} autoRotate />
</Canvas>
```

### Scroll Animations
```javascript
// Intersection Observer for scroll reveals
const [ref, inView] = useInView({
  threshold: 0.1,
  triggerOnce: true
});
```

## 📄 Asset Optimization

### Recommended Assets
- **3D Model**: `/public/assets/hero-model.glb` (DRACO compressed)
- **Resume**: `/public/assets/Advik_Vivan_Resume.pdf`
- **Icons**: SVG format for scalability
- **Images**: WebP format with fallbacks

### Compression Guidelines
- GLTF models: Use DRACO compression
- Images: Optimize with tools like ImageOptim
- Fonts: Use font-display: swap

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

- **Email**: advik.vivan@email.com
- **LinkedIn**: [linkedin.com/in/advik-vivan](https://www.linkedin.com/in/advik-vivan)
- **GitHub**: [github.com/advik-vivan](https://github.com/advik-vivan)

---

Built with ❤️ by Advik Vivan