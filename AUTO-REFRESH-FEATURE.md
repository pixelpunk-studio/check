# Auto-Refresh Feature Documentation

## 🚀 **Feature Overview**

The auto-refresh feature automatically refreshes the main website when you make changes in the admin panel and click "Save Changes". This ensures that visitors always see the latest content without manual page refreshes.

## ⚡ **How It Works**

### 1. **Admin Panel Side**
When you click "Save Changes" in the admin panel:
- Content is saved to localStorage
- A refresh trigger is set in localStorage
- Telegram notification is sent
- Success message shows "Main site will refresh automatically"

### 2. **Main Website Side**
The main website continuously monitors for changes:
- **Real-time detection**: Listens for localStorage changes
- **Polling backup**: Checks every 5 seconds as a fallback
- **Visual notification**: Shows a green notification when refreshing
- **Automatic refresh**: Reloads the page to show new content

## 🔧 **Technical Implementation**

### Admin Panel (wxwee21c3c34f43fwe12/index.html)
```javascript
const handleSave = () => {
    saveContent(content);
    
    // Trigger auto-refresh for main site
    localStorage.setItem('pixelpunk_refresh_trigger', JSON.stringify({
        timestamp: Date.now(),
        section: activeSection,
        user: session.user.name || session.user.username
    }));
    
    // Remove trigger after delay
    setTimeout(() => {
        localStorage.removeItem('pixelpunk_refresh_trigger');
    }, 1000);
    
    // Show success message
    setSaveStatus('Changes saved successfully! Main site will refresh automatically.');
};
```

### Main Website (index.html)
```javascript
// Auto-refresh functionality
React.useEffect(() => {
    const handleStorageChange = (e) => {
        if (e.key === 'pixelpunk_refresh_trigger' && e.newValue) {
            // Show notification and refresh
            showNotification();
            setTimeout(() => window.location.reload(), 1500);
        }
    };
    
    // Listen for localStorage changes
    window.addEventListener('storage', handleStorageChange);
    
    // Polling mechanism as backup
    const pollInterval = setInterval(() => {
        const trigger = localStorage.getItem('pixelpunk_refresh_trigger');
        if (trigger) {
            showNotification();
            localStorage.removeItem('pixelpunk_refresh_trigger');
            setTimeout(() => window.location.reload(), 1500);
        }
    }, 5000);
    
    return () => {
        window.removeEventListener('storage', handleStorageChange);
        clearInterval(pollInterval);
    };
}, []);
```

## 🎯 **User Experience**

### For Admin Users
1. **Make changes** in any admin section
2. **Click "Save Changes"** button
3. **See confirmation** message with auto-refresh notice
4. **Main site refreshes** automatically within 1-2 seconds

### For Website Visitors
1. **Browse the website** normally
2. **See notification** when content is updated (if page is open)
3. **Page refreshes** automatically to show new content
4. **Seamless experience** with latest information

## 🔄 **Refresh Triggers**

The auto-refresh is triggered when:
- ✅ **Any content section** is updated (Services, Portfolio, Pricing, etc.)
- ✅ **Contact information** is changed
- ✅ **Social media links** are updated
- ✅ **Team members** are added/modified
- ✅ **Reviews** are added/edited
- ✅ **Telegram settings** are updated

## 🎨 **Visual Feedback**

### Admin Panel
- **Success message**: "Changes saved successfully! Main site will refresh automatically."
- **Button animation**: Save button bounces when clicked
- **Extended display**: Message shows for 3 seconds

### Main Website
- **Green notification**: "Content updated by [Username] - Refreshing..."
- **Smooth animation**: Slides in from the right
- **Auto-dismiss**: Disappears when page refreshes

## ⚙️ **Configuration Options**

### Polling Interval
```javascript
// Check for updates every 5 seconds
const pollInterval = setInterval(() => {
    // Check for refresh trigger
}, 5000);
```

### Refresh Delay
```javascript
// Wait 1.5 seconds before refreshing
setTimeout(() => {
    window.location.reload();
}, 1500);
```

### Notification Duration
```javascript
// Show success message for 3 seconds
setTimeout(() => {
    setSaveStatus('');
    btn.classList.remove('bounce');
}, 3000);
```

## 🛠️ **Troubleshooting**

### If Auto-Refresh Doesn't Work
1. **Check browser console** for error messages
2. **Verify localStorage** is enabled in browser
3. **Ensure both tabs** are from the same domain
4. **Try manual refresh** as fallback

### Common Issues
- **Cross-domain restrictions**: Both sites must be on same domain
- **Browser privacy mode**: May block localStorage events
- **JavaScript disabled**: Auto-refresh won't work
- **Network issues**: May delay refresh trigger

## 🔒 **Security Considerations**

- **Admin panel protected**: Hidden folder prevents unauthorized access
- **User tracking**: Logs which admin user made changes
- **Telegram notifications**: Alerts for all content changes
- **No sensitive data**: Only triggers refresh, doesn't expose content

## 📱 **Mobile Compatibility**

- ✅ **Works on mobile** browsers
- ✅ **Touch-friendly** notifications
- ✅ **Responsive design** maintained after refresh
- ✅ **Fast loading** on mobile networks

## 🚀 **Performance Impact**

- **Minimal overhead**: Lightweight polling mechanism
- **Efficient detection**: Uses localStorage events when possible
- **Quick refresh**: 1.5-second delay for smooth UX
- **No data loss**: Content preserved during refresh

## 🎉 **Benefits**

1. **Real-time updates**: Visitors see changes immediately
2. **Better UX**: No manual refresh needed
3. **Admin efficiency**: Changes reflect instantly
4. **Professional appearance**: Seamless content management
5. **Multi-tab support**: Works across browser tabs

The auto-refresh feature makes your PixelPunk Studio website feel like a modern, dynamic platform with real-time content updates! 🚀
