# TechNest Solutions - Server Setup Guide

This guide helps you set up your web server to properly route `/admin` URL to the admin panel.

## File Structure
```
your-website/
├── technest-solutions.html    # Main website
├── admin/
│   └── index.html            # Admin panel
├── .htaccess                 # Apache configuration
└── SERVER-SETUP.md           # This file
```

## Server Configuration

### Apache (.htaccess)
The `.htaccess` file is already configured for Apache servers. It will:
- Redirect `/admin` to `/admin/` 
- Serve the admin panel at `/admin/`
- Handle main website routing
- Add security headers
- Enable compression and caching

### Nginx
If using Nginx, add this to your server block:
```nginx
location /admin {
    try_files $uri $uri/ /admin/index.html;
}

location / {
    try_files $uri $uri/ /technest-solutions.html;
}
```

### Node.js/Express
If using Express.js:
```javascript
app.use('/admin', express.static(path.join(__dirname, 'admin')));
app.get('/admin/*', (req, res) => {
    res.sendFile(path.join(__dirname, 'admin/index.html'));
});
app.get('*', (req, res) => {
    res.sendFile(path.join(__dirname, 'technest-solutions.html'));
});
```

### Python/Flask
If using Flask:
```python
@app.route('/admin')
@app.route('/admin/')
def admin_panel():
    return send_from_directory('admin', 'index.html')

@app.route('/')
@app.route('/<path:path>')
def main_site(path=''):
    return send_file('technest-solutions.html')
```

## Local Development

### Using Python (Simple HTTP Server)
```bash
python -m http.server 8000
# Access: http://localhost:8000/admin
```

### Using Node.js (http-server)
```bash
npx http-server -p 8000
# Access: http://localhost:8000/admin
```

### Using PHP Built-in Server
```bash
php -S localhost:8000
# Access: http://localhost:8000/admin
```

## Admin Panel Access

1. **From Main Website**: Scroll to footer and click "Admin Panel Access" link
2. **Direct URL**: Navigate to `yourwebsite.com/admin`
3. **Demo Credentials**: 
   - Email: `admin@technest.com`
   - Password: `admin123`

## Features Included

- ✅ Dashboard with analytics
- ✅ Content management (Hero, About, Contact)
- ✅ Services management
- ✅ Testimonials management
- ✅ Media library with file uploads
- ✅ User management
- ✅ Analytics & reports
- ✅ Settings & configuration
- ✅ Responsive design
- ✅ Session management
- ✅ Toast notifications
- ✅ Modal forms
- ✅ Auto-save functionality

## Security Notes

- The admin panel uses localStorage for demo authentication
- In production, implement proper backend authentication
- Consider adding HTTPS enforcement
- Regularly update admin credentials
- Enable server-side session management

## Need Help?

For additional server configurations or custom setups, refer to your specific server documentation or contact your hosting provider.
