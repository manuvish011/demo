# 🚀 TechNest Solutions - Website with Netlify CMS

A modern, responsive business website with a complete content management system powered by Netlify CMS.

## ✨ Features

- **Professional Design**: Modern dark theme with gradient accents
- **Content Management**: Full Netlify CMS integration for easy content editing
- **Responsive**: Optimized for all devices and screen sizes
- **Fast Performance**: Static site with CDN delivery
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Secure**: Netlify Identity authentication and HTTPS

## 🏗️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **CMS**: Netlify CMS with Git Gateway
- **Authentication**: Netlify Identity
- **Hosting**: Netlify (recommended)
- **Version Control**: Git-based content management

## 🚀 Quick Start

### Option 1: Deploy to Netlify (Recommended)

1. **Fork/Clone** this repository
2. **Push to GitHub** (or GitLab/Bitbucket)
3. **Connect to Netlify**:
   - Go to [netlify.com](https://netlify.com)
   - Click "New site from Git"
   - Connect your repository
   - Deploy settings:
     - Build command: (leave empty)
     - Publish directory: `.`
4. **Enable Netlify Identity**:
   - Go to Identity tab in Netlify dashboard
   - Click "Enable Identity"
   - Enable "Git Gateway" in settings
5. **Create Admin User**:
   - Invite yourself as admin user
   - Complete registration via email
6. **Access CMS**: Visit `https://your-site.netlify.app/admin`

### Option 2: Local Development

```bash
# Clone the repository
git clone <your-repo-url>
cd admin

# Start local server
python -m http.server 8000
# OR
npx serve .
# OR
php -S localhost:8000

# Visit http://localhost:8000
```

## 📁 Project Structure

```
admin/
├── admin/                 # CMS admin interface
│   ├── config.yml        # CMS configuration
│   └── index.html        # Admin panel
├── data/                 # Content managed by CMS
│   ├── services/         # Service offerings
│   ├── testimonials/     # Client testimonials
│   ├── team/            # Team member profiles
│   ├── blog/            # Blog posts
│   ├── site.yml         # Global settings
│   ├── hero.yml         # Hero section content
│   └── about.yml        # About page content
├── assets/
│   └── uploads/         # Media files
├── js/
│   └── data-loader.js   # Dynamic content loading
├── technest-solutions.html # Main website
├── netlify.toml         # Netlify configuration
├── _redirects          # URL routing
└── README.md
```

## 🎨 Content Management

### Available Collections

1. **Site Settings**: Global configuration (title, contact info, social links)
2. **Hero Section**: Homepage banner content
3. **Services**: Service offerings with features and pricing
4. **Testimonials**: Client reviews and ratings
5. **Team Members**: Staff profiles and bios
6. **Blog Posts**: Article management with SEO
7. **About Page**: Company information and values

### Editing Content

1. Navigate to `/admin` on your live site
2. Login with admin credentials
3. Select collection to edit
4. Make changes in the rich editor
5. Preview changes in real-time
6. Publish to save changes to repository
7. Site automatically rebuilds and deploys

## 🔧 Configuration

### CMS Configuration

Edit `admin/config.yml` to:
- Add new content collections
- Modify field types and validation
- Configure media handling
- Set up custom preview templates

### Site Configuration

Edit data files to update:
- `data/site.yml`: Global site settings
- `data/hero.yml`: Homepage hero content
- `data/about.yml`: About page information

## 🎯 Customization

### Adding New Content Types

1. **Update CMS Config**: Add collection to `admin/config.yml`
2. **Create Data Directory**: Add folder in `data/`
3. **Update Data Loader**: Add collection to `js/data-loader.js`
4. **Add Preview Template**: Register in `admin/index.html`

### Styling

- **CSS Variables**: Modify color scheme in `:root` selector
- **Fonts**: Update Google Fonts imports in `<head>`
- **Layout**: Adjust grid and flexbox configurations
- **Animations**: Customize loading and hover effects

## 🔐 Security

- **Authentication**: Netlify Identity with email verification
- **Access Control**: Admin-only CMS access
- **HTTPS**: Automatic SSL certificates
- **Content Security**: Git-based version control
- **Headers**: Security headers in `netlify.toml`

## 📱 Responsive Design

The website is fully responsive with:
- Mobile-first design approach
- Breakpoints at 768px and 480px
- Touch-friendly navigation
- Optimized content layout for all screens

## 🚀 Performance

- **Static Site**: Fast loading times
- **CDN**: Global content delivery
- **Caching**: Optimized cache headers
- **Image Optimization**: Automatic via Netlify
- **Minification**: CSS and JS optimization

## 🛠️ Development

### Prerequisites

- Web server (for local development)
- Git (for version control)
- Text editor/IDE
- Modern web browser

### Local Development

```bash
# Start local server
npx serve . -l 8000

# OR with Python
python -m http.server 8000

# Visit http://localhost:8000
```

### Testing CMS Locally

For local CMS testing, you'll need:
1. Netlify CLI installed
2. Netlify account connected
3. Identity service configured

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Start dev server with Identity
netlify dev
```

## 🐛 Troubleshooting

### Common Issues

1. **CMS Won't Load**:
   - Check Netlify Identity is enabled
   - Verify Git Gateway configuration
   - Check browser console for errors

2. **Can't Save Content**:
   - Ensure admin user permissions
   - Check repository access rights
   - Verify Git Gateway is active

3. **Media Upload Issues**:
   - Confirm `assets/uploads` exists
   - Check media folder permissions
   - Verify CMS media configuration

### Debug Mode

Enable debug logging in browser console:

```javascript
localStorage.setItem('netlify-cms-debug', 'true');
```

## 📄 License

This project is proprietary software for TechNest Solutions.

## 🤝 Support

For technical support or questions:
- Email: tech-support@technest-solutions.com
- Documentation: See `NETLIFY-CMS-SETUP.md`
- Issues: Check troubleshooting section above

---

**Built with ❤️ by TechNest Solutions**

# TechNest Solutions - Website & Admin Panel

A modern, responsive website with a comprehensive admin panel for content management.

## 🌟 Features

### Main Website
- Modern responsive design
- Dark theme with gradient accents
- Service showcase
- Client testimonials
- Contact forms
- SEO optimized

### Admin Panel
- **Dashboard** with analytics overview
- **Content Management** for all website sections
- **Services Management** with CRUD operations
- **Testimonials Management**
- **Media Library** with file uploads
- **User Management** system
- **Analytics & Reports**
- **Settings & Configuration**

## 🚀 Live Demo

- **Website**: Visit your deployed Netlify URL
- **Admin Panel**: Add `/admin` to your URL
- **Login**: `admin@technest.com` / `admin123`

## 📁 Project Structure

```
├── index.html              # Root redirect to main site
├── technest-solutions.html # Main website
├── admin/
│   └── index.html          # Admin panel
├── _redirects              # Netlify routing configuration
├── netlify.toml           # Netlify build configuration
└── docs/
    ├── NETLIFY-DEPLOYMENT.md
    └── SERVER-SETUP.md
```

## 🛠 Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Hosting**: Netlify (optimized)
- **Icons**: Font Awesome 6
- **Fonts**: Inter, Plus Jakarta Sans, Figtree
- **Authentication**: LocalStorage (demo - replace for production)

## ⚡ Quick Deploy to Netlify

1. **Drag & Drop**: Go to [netlify.com](https://netlify.com), drag your project folder
2. **Git Integration**: Push to GitHub and connect repository
3. **Custom Domain**: Configure in Netlify dashboard

See [`NETLIFY-DEPLOYMENT.md`](./NETLIFY-DEPLOYMENT.md) for detailed instructions.

## 🔧 Local Development

### Using Python
```bash
python -m http.server 8000
# Visit: http://localhost:8000
# Admin: http://localhost:8000/admin
```

### Using Node.js
```bash
npx http-server -p 8000
# Visit: http://localhost:8000
# Admin: http://localhost:8000/admin
```

## 🎯 Admin Panel Features

### Content Management
- Edit hero section content
- Update company metrics
- Modify about section
- Update contact information

### Services Management
- Add/edit/delete services
- Manage service features
- Update service descriptions

### Media Library
- File upload with drag & drop
- Support for images, documents, videos
- File organization and management

### Analytics Dashboard
- Traffic overview
- Visitor statistics
- Conversion tracking
- Export capabilities

## 🔐 Security

### Current Implementation (Demo)
- LocalStorage authentication
- Client-side validation
- Basic security headers

### Production Recommendations
- Implement backend authentication
- Add JWT tokens or session management
- Enable rate limiting
- Add 2FA support
- Implement proper access controls

## 🎨 Customization

### Color Scheme
The design uses CSS custom properties for easy theming:

```css
:root {
    --primary-green: #00ff9d;
    --primary-blue: #33c2ff;
    --primary-purple: #613fe7;
    /* ... more variables */
}
```

### Responsive Design
- Mobile-first approach
- Flexible grid layouts
- Adaptive navigation
- Touch-friendly interfaces

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues or questions:
1. Check the deployment guides in `/docs`
2. Review browser console for errors
3. Test in different browsers
4. Check Netlify deploy logs

## ✨ What's Next?

### Planned Features
- [ ] Backend API integration
- [ ] Real-time content updates
- [ ] Advanced analytics
- [ ] Multi-user permissions
- [ ] Email notifications
- [ ] Automated backups

### Integrations
- [ ] Google Analytics
- [ ] Contact form submissions
- [ ] Email marketing tools
- [ ] Social media APIs

---

**Built with ❤️ for modern web experiences**
