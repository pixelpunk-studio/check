# Deployment Instructions

## Project Structure
```
pixelpunk/
├── index.html                 # Main website
├── index.css                 # Styles
├── wxwee21c3c34f43fwe12/     # Admin panel (hidden folder)
│   └── index.html            # Admin interface
├── config/                   # Configuration files
│   └── sensitive-data.js     # Sensitive data (DO NOT COMMIT)
├── vercel.json              # Vercel configuration
├── netlify.toml             # Netlify configuration
└── .gitignore              # Git ignore rules
```

## Security Notes
- The admin panel is located in a randomly named folder: `wxwee21c3c34f43fwe12/`
- Sensitive data is stored in `config/sensitive-data.js` (excluded from git)
- Admin panel is protected with `noindex, nofollow` headers
- All sensitive credentials are base64 encoded

## Deployment Options

### Option 1: Vercel (Recommended)
1. Install Vercel CLI: `npm i -g vercel`
2. Navigate to project directory
3. Run: `vercel`
4. Follow the prompts
5. Your site will be deployed at `https://your-project.vercel.app`

**Features:**
- Automatic HTTPS
- Global CDN
- Automatic deployments from Git
- Custom domain support

### Option 2: Netlify
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Or connect your Git repository
4. Your site will be deployed automatically

**Features:**
- Automatic HTTPS
- Form handling
- Branch previews
- Custom domain support

## Post-Deployment Setup

### 1. Update Sensitive Data
After deployment, you'll need to update the `config/sensitive-data.js` file with your actual credentials:

```javascript
const SENSITIVE_CONFIG = {
    telegram: {
        botToken: "YOUR_BOT_TOKEN",
        chatId: "YOUR_CHAT_ID"
    },
    users: [
        {
            id: 1,
            name: 'Your Name',
            username: 'yourusername',
            passEncoded: 'YOUR_BASE64_PASSWORD',
            role: 'admin'
        }
    ]
};
```

### 2. Test Admin Panel
1. Visit: `https://your-domain.com/wxwee21c3c34f43fwe12/`
2. Login with your credentials
3. Test all functionality

### 3. Test Main Site
1. Visit: `https://your-domain.com/`
2. Test image popups in the portfolio section
3. Test contact form
4. Test all navigation

## Troubleshooting

### Admin Panel 404 Error
- Ensure the folder name is exactly `wxwee21c3c34f43fwe12`
- Check that `index.html` exists in the admin folder
- Verify the redirect rules in `vercel.json` or `netlify.toml`

### Image Popup Issues
- Check browser console for JavaScript errors
- Ensure all CSS is loading properly
- Test on different screen sizes

### Contact Form Not Working
- Verify Telegram bot token and chat ID
- Check browser console for errors
- Test with different browsers

## Security Best Practices

1. **Never commit sensitive data** - The `config/sensitive-data.js` file is in `.gitignore`
2. **Use strong passwords** - Generate secure passwords for admin users
3. **Regular updates** - Keep dependencies updated
4. **Monitor access** - Check Telegram notifications for admin logins
5. **Backup data** - Regular backups of your content

## Support

If you encounter issues:
1. Check browser console for errors
2. Verify all file paths are correct
3. Test on different devices/browsers
4. Check deployment platform logs
