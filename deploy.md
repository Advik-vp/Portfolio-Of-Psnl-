# 🚀 Deploy Your Portfolio - Get Live Link

## Option 1: Netlify (Recommended - Free)

1. **Create Netlify Account**: Go to [netlify.com](https://netlify.com) and sign up
2. **Deploy via Drag & Drop**:
   - Drag the `build` folder to Netlify's deploy area
   - Get instant live URL like: `https://amazing-portfolio-123.netlify.app`

## Option 2: Vercel (Free)

1. **Create Vercel Account**: Go to [vercel.com](https://vercel.com)
2. **Deploy**:
   - Upload the `build` folder
   - Get URL like: `https://portfolio-abc123.vercel.app`

## Option 3: GitHub Pages (Free)

1. **Create GitHub Repository**
2. **Upload Files**:
   ```bash
   git init
   git add .
   git commit -m "Portfolio website"
   git branch -M main
   git remote add origin https://github.com/yourusername/portfolio.git
   git push -u origin main
   ```
3. **Enable GitHub Pages** in repository settings
4. **Live URL**: `https://yourusername.github.io/portfolio`

## Quick Deploy Commands

```bash
# Install serve globally
npm install -g serve

# Serve locally to test
serve -s build

# Your local URL: http://localhost:3000
```

## 📁 Files Ready for Deployment

- ✅ `build/` folder contains optimized production files
- ✅ `netlify.toml` configured for SPA routing
- ✅ `_redirects` file for proper navigation
- ✅ Bundle size: 87KB (excellent performance)

## 🔗 Expected Live URL Format

After deployment, your portfolio will be accessible at:
- **Netlify**: `https://advik-portfolio-[random].netlify.app`
- **Vercel**: `https://portfolio-[random].vercel.app`
- **GitHub Pages**: `https://[username].github.io/portfolio`

## 📱 Features Working Live

- ✅ Responsive design (mobile/desktop)
- ✅ Smooth animations
- ✅ Interactive 3D-like element
- ✅ Contact form
- ✅ Resume download
- ✅ Fast loading (87KB bundle)

**Deploy now to get your live portfolio link!**