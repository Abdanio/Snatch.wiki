# 🎯 SNATCH v1.5 - Information & Control Update

<div align="center">

![Version](https://img.shields.io/badge/version-1.5-blue.svg)
![Build](https://img.shields.io/badge/build-Enhanced%20GUI-green.svg)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
![Size](https://img.shields.io/badge/size-112MB-orange.svg)

**Enhanced Interface with Information Buttons**

[Download Latest Release](#-download) • [What's New](#-whats-new-in-v15) • [Features](#-complete-features)

</div>

## 📦 Download

### Enhanced GUI Standalone

| File | Size | Description |
|------|------|-------------|
| **snatch_v1.5.exe** | ~112 MB | GUI with info buttons and fixed window |

**Direct Download**: [snatch_v1.5.exe](../../releases/download/v1.5/snatch_v1.5.exe)

> ✨ **New in v1.5**: Information buttons, fixed resize bug, better layout!

## 🚀 What's New in v1.5

### Information Buttons

v1.5 adds four new buttons at the bottom to make the interface more informative and less empty:

**1. About Button**
- Shows application version
- Lists all features
- Credits and license info
- Contact information
- Built with info

**2. Open Downloads Folder**
- One-click access to downloads folder
- Opens in Windows Explorer
- Creates folder if doesn't exist
- Quick access to your files

**3. Settings Button (Preview)**
- Shows upcoming features
- Settings roadmap
- Currently informational only
- Full functionality in v1.6

**4. Help Button**
- Quick usage guide
- Step-by-step instructions
- Tips and tricks
- Contact information

### Fixed Resize Bug

**Problem in v1.4:**
- Window could be maximized/fullscreen
- Controls didn't resize properly
- Interface broke on fullscreen

**Solution in v1.5:**
- Fixed window size (700x640)
- No maximize button
- No resize handles
- Consistent layout always

### Updated Contact Information

**New Contact Details:**
- **Email**: cheeksparchezzi@gmail.com
- **Instagram**: @oktramdani
- **GitHub**: @Abdanio

All dialogs now show updated contact info.

### Better Layout

**Improvements:**
- Taller window (640px vs 600px)
- Space for info buttons at bottom
- Better proportions
- Professional appearance
- No wasted space

## 📋 Complete Features

### v1.5 New Features

**Information Access:**
- About dialog with full app info
- Help dialog with quick guide
- Settings preview dialog
- Quick access to downloads folder

**Interface Improvements:**
- Fixed window size (no resize bug)
- Optimized layout
- Four info buttons at bottom
- Professional appearance

### Inherited from v1.4

**GUI Features:**
- Modern Windows interface
- Drag and drop URLs
- System tray integration
- Visual queue management
- Progress bar with animation
- Clean status messages

**Download Features:**
- 7 quality options
- Video/Audio/Playlist support
- Batch queue (50 items)
- Hidden CMD processes
- Auto queue clear

**Core Features:**
- Standalone (no installation)
- Portable (run anywhere)
- Embedded tools (yt-dlp + FFmpeg)
- Fast extraction (<1 second)

## 🖥️ System Requirements

**Minimum:**
- Windows 7 or later
- 512 MB RAM
- 250 MB disk space
- 800x600 display

**Recommended:**
- Windows 10/11
- 2 GB RAM
- 1 GB disk space
- 1920x1080 display

**Note:** Window is fixed at 700x640 - no fullscreen needed or supported.

## 📥 Installation & Usage

### First Run

1. Download `snatch_v1.5.exe`
2. Double-click to launch
3. Wait for tool extraction (~1 sec)
4. Interface opens ready to use

### Using Info Buttons

**About:**
```
Click "About" → See version, features, contact
```

**Open Folder:**
```
Click "Open Downloads Folder" → Explorer opens
Navigate to your downloaded files
```

**Settings:**
```
Click "Settings" → See future features
Currently read-only preview
```

**Help:**
```
Click "Help" → See quick guide
Step-by-step instructions
Tips and contact info
```

### Downloading

Same as v1.4:
1. Enter URL
2. Choose type & quality
3. Add to queue
4. Start downloads

## 🎨 Window Layout

```
┌─────────────────────────────────────────────────┐
│  SNATCH v1.5 - YouTube Downloader       [_][X]  │
├─────────────────────────────────────────────────┤
│         SNATCH YouTube Downloader               │
│        Fast and Simple Video Downloads          │
│                                                 │
│ YouTube URL:                                    │
│ [_________________________________________]     │
│                                                 │
│ Type: [Video ▼]    Quality: [Best ▼]  [Add]    │
│                                                 │
│ Download Queue:                                 │
│ ┌─────────────────────────────────────────────┐ │
│ │                                             │ │
│ │        (Queue items appear here)            │ │
│ │                                             │ │
│ └─────────────────────────────────────────────┘ │
│                                                 │
│ [Clear Queue]  [Start Downloads]                │
│                                                 │
│ [████████████████░░░░░░░░░░░░]                 │
│                                                 │
│          Ready - Enter a URL to begin           │
│                                                 │
│ [About] [Open Folder] [Settings] [Help]         │
└─────────────────────────────────────────────────┘

Window Size: 700x640 (fixed, not resizable)
```

## 🆚 Version Comparison

| Feature | v1.4 | v1.5 (This Release) |
|---------|------|---------------------|
| About Button | ❌ | ✅ |
| Folder Button | ❌ | ✅ |
| Settings Button | ❌ | ✅ (Preview) |
| Help Button | ❌ | ✅ |
| Resize Bug | ⚠️ Exists | ✅ Fixed |
| Window Size | Resizable | Fixed 700x640 |
| Contact Info | Old | ✅ Updated |
| Empty Space | Yes | ✅ Filled |
| Layout Height | 600px | 640px |

## ❓ FAQ

### Why can't I resize the window?

Fixed window prevents the resize bug from v1.4. The 700x640 size is optimal for all features without scrolling.

### Why is Settings button disabled?

It's a preview. Shows planned features for v1.6. Currently informational only - click to see what's coming.

### How do I access downloads?

Click "Open Downloads Folder" button at the bottom. Opens directly in Explorer.

### Where is the About info?

Click "About" button at bottom left. Shows version, features, and contact.

### How do I get help?

Click "Help" button at bottom right. Quick guide with instructions.

### Can I add a custom icon?

Yes! See [ICON_GUIDE.md](ICON_GUIDE.md) for instructions. Use your eagle logo as .ico file.

## 🐛 Known Issues

### Minor Issues

**No Custom Icon Yet:** Uses default Windows icon. See ICON_GUIDE.md to add your logo.

**Settings Read-Only:** Settings button shows preview only. Full functionality in v1.6.

**Fixed Window Size:** Cannot maximize or resize. This is intentional to prevent bugs.

### Workarounds

**Want Bigger Window:** 700x640 is optimal size. For larger displays, just position window where convenient.

**Custom Icon:** Follow ICON_GUIDE.md or use ResourceHacker to add icon post-build.

Report bugs at: [GitHub Issues](https://github.com/Abdanio/Snatch/issues)

## 🗺️ Development Roadmap

### Version 1.6 - Smart Settings (Q1 2026)

**Release Date**: March 2026

**Functional Settings System:**
- ⚙️ Default quality preference (remember your choice)
- 📁 Custom download location (choose your folder)
- 🔄 Auto-clear queue toggle (on/off setting)
- 🔔 Notification sounds (completion alerts)
- 💾 Remember last settings (persistent config)
- 📊 Download statistics (track usage)

**Download History:**
- 📜 View download history (see what you've downloaded)
- 🔄 Re-download from history (easy re-fetch)
- 🗑️ Clear history option (privacy control)
- 📊 Statistics tracking (total downloads, data usage)
- 🔍 Search history (find past downloads)
- 📅 Date filtering (organize by date)

**Enhanced UI:**
- 🎨 Polish existing design (smoother animations)
- ⚡ Performance improvements (faster response)
- 🐛 Minor bug fixes (stability improvements)
- 📱 Better status messages (clearer feedback)
- 🖼️ Improved icons and visuals

**Technical Improvements:**
- Settings saved to INI file (portable config)
- History stored in SQLite (efficient database)
- Improved error handling (better crash prevention)
- Better resource management (lower memory usage)
- Auto-update checker (notification for new versions)

**File Size**: ~115 MB (SQLite adds ~3 MB)

---

### Version 1.7 - Customization & Themes (Q2 2026)

**Release Date**: May 2026

**Theme System:**
- 🌙 Dark mode (easy on the eyes)
- ☀️ Light mode (current default)
- 🎨 Custom color schemes (personalize your experience)
- 💫 Theme preview (see before applying)
- 💾 Save theme preferences (remember your choice)
- 🎭 Multiple theme presets (Nord, Dracula, Solarized, etc.)

**Download Enhancements:**
- 📺 Subtitle download option (save SRT/VTT files)
- 🎬 Thumbnail saving (video preview images)
- 📝 Description saving (save video description)
- 🏷️ Metadata preservation (keep video info)
- 📋 Format selection (MP4, MKV, WEBM, AVI)
- 🎵 Audio formats (MP3, AAC, FLAC, WAV, OGG)

**UI Improvements:**
- 🖼️ Larger window option (up to 1200x900)
- 📏 Resizable panels (drag to resize)
- 🎯 Customizable button layout (rearrange buttons)
- ⌨️ Keyboard shortcuts (hotkeys for common actions)
- 🖱️ Right-click context menus (quick actions)
- 📋 Clipboard monitoring (auto-detect URLs)

**Performance:**
- ⚡ Faster queue processing (improved threading)
- 💨 Optimized downloads (better bandwidth usage)
- 🔧 Better memory usage (reduced RAM footprint)
- 📊 Performance monitoring (real-time stats)
- 🚀 Startup optimization (faster launch)

**File Size**: ~118 MB (theme resources add ~3 MB)

---

### Version 1.8 - Advanced Features (Q3 2026)

**Release Date**: August 2026

**Parallel Downloads:**
- ⚡ Download multiple files simultaneously (2-5 parallel)
- 🔢 Configurable parallel count (user choice)
- 📊 Per-download progress (individual progress bars)
- ⏸️ Pause/resume individual downloads (granular control)
- 🎯 Priority queue system (download order control)
- 🔄 Smart resource allocation (balance speed)

**Smart Features:**
- 🤖 Auto-quality selection (based on internet speed)
- 📅 Scheduled downloads (set time to start)
- ⏰ Download timer (countdown to start)
- 🔄 Auto-retry failed downloads (3 attempts with backoff)
- 📊 Speed limiter (control bandwidth usage)
- 🎯 Smart resume (continue partial downloads)

**Browser Integration:**
- 🌐 Browser extension (Chrome, Firefox, Edge)
- 📋 One-click download from browser (context menu)
- 🔗 Monitor clipboard for URLs (auto-detect)
- 📱 QR code generation (download on mobile)
- 🔖 Bookmark integration (save for later)
- 📤 Share feature (export download info)

**Advanced Queue Management:**
- 🗂️ Queue categories (organize by type)
- 🎯 Smart queue ordering (auto-prioritize)
- 💾 Save/load queue (persistent queues)
- 📤 Export queue as text (share with others)
- 🔄 Queue templates (reusable patterns)
- 📋 Bulk operations (select multiple items)

**Network Features:**
- 🌐 Proxy support (HTTP/SOCKS5)
- 📡 Network monitoring (connection status)
- 🔄 Auto-reconnect (resume after disconnect)
- 🚀 Download acceleration (multi-connection)

**File Size**: ~125 MB (browser extension + features add ~7 MB)

---

### Version 1.9 - Pro Features (Q4 2026)

**Release Date**: November 2026

**Cross-Platform Support:**
- 🐧 Linux version (full feature parity)
- 🍎 macOS version (native Apple Silicon support)
- 🪟 Windows (existing, enhanced)
- 📦 Unified codebase (single source for all)
- 🔄 Settings sync across platforms (cloud sync)
- 💾 Cross-platform downloads (same format everywhere)

**Cloud Integration:**
- ☁️ Google Drive upload (auto-upload option)
- 📦 Dropbox integration (seamless sync)
- 📤 OneDrive support (Microsoft integration)
- 🗂️ Cloud storage management (view/delete files)
- 🔄 Auto-upload option (background sync)
- 📊 Storage quota monitoring (track usage)

**Video Processing:**
- ✂️ Trim videos (cut start/end)
- 🔗 Merge multiple videos (combine files)
- 🔄 Convert formats (transcode on-the-fly)
- 📏 Resize videos (change resolution)
- 🎵 Extract audio segments (select portions)
- 🎬 Split videos (create chapters)
- 🖼️ Extract frames (save as images)

**Professional Tools:**
- 📊 Detailed analytics dashboard
- 📈 Download graphs and charts
- 💾 Backup/restore settings (import/export)
- 📤 Export reports (PDF/CSV formats)
- 🔐 Password-protected queue (privacy)
- 👥 User profiles (multiple users)
- 🏷️ Advanced tagging system

**Network Features:**
- 🌐 Full proxy support (HTTP/HTTPS/SOCKS4/SOCKS5)
- 🔒 VPN integration (auto-detect and use)
- 🚀 CDN acceleration (faster downloads)
- 📡 Mirror selection (choose best server)
- 🔄 Auto-failover (switch servers on fail)
- 📊 Network diagnostics (troubleshoot issues)

**Advanced Media:**
- 🎥 4K support (3840x2160)
- 🎬 HDR video support (high dynamic range)
- 🎵 Hi-Res audio (up to 320 kbps)
- 🎼 Multi-track audio (multiple languages)
- 📺 Live stream recording (save livestreams)

**File Size**: ~140 MB (cross-platform libs + features add ~15 MB)

---

### Version 2.0 - Next Generation (2027)

**Release Date**: Q2 2027

**Complete Redesign:**
- 🎨 Modern Material Design UI (beautiful interface)
- 🖥️ Multi-window support (separate windows)
- 📱 Responsive design (adaptive layout)
- 🌈 Rich animations (smooth transitions)
- ⚡ Ultra-fast performance (rewritten core)
- 🎭 Custom themes marketplace (community themes)

**AI Integration:**
- 🤖 Smart content detection (auto-categorize)
- 🎯 Auto-categorization (organize automatically)
- 📝 AI-powered naming (smart file names)
- 🔍 Content recommendations (suggest similar)
- 🎬 Scene detection (chapter markers)
- 📊 Quality prediction (best quality for speed)

**Advanced Media Features:**
- 🎥 8K support (7680x4320)
- 🎬 HDR10+ / Dolby Vision support
- 🎵 Spatial audio support
- 🎼 Multi-track management
- 📺 Live stream scheduling
- 🎮 Game recording integration

**Enterprise Features:**
- 👥 Multi-user support (team accounts)
- 🔐 User permissions (role-based access)
- 📊 Admin dashboard (manage users)
- 📈 Usage analytics (track team usage)
- 🔄 Batch automation (scheduled tasks)
- 💼 Enterprise licensing (volume discounts)
- 🏢 On-premise deployment option

**Developer Tools:**
- 🔌 Plugin system (extend functionality)
- 📚 API access (integrate with apps)
- 🛠️ Custom scripts (automation)
- 🔧 Extension marketplace (community plugins)
- 📖 Developer documentation (complete API docs)
- 🧪 Testing framework (plugin testing)

**Cloud & Sync:**
- ☁️ Full cloud sync (all settings/history)
- 📱 Mobile companion app (iOS/Android)
- 🌐 Web interface (download from browser)
- 🔄 Real-time sync (instant updates)
- 💾 Unlimited cloud storage option

**File Size**: ~160 MB (AI models + enterprise features add ~20 MB)

---

### Long-Term Vision (2028+)

**Version 3.0 - Platform Expansion:**
- 📱 Native mobile apps (iOS/Android)
- 🌐 Web application (no installation)
- 🖥️ Server version (self-hosted)
- 🐳 Docker container (easy deployment)

**Version 4.0 - Ecosystem:**
- 🤝 Social features (share downloads)
- 🎮 Game streaming support
- 📺 TV app (smart TV integration)
- 🎧 Podcast manager
- 📚 E-learning integration

**Forever Free:**
Despite all advanced features, SNATCH will remain:
- ✅ Free and open source
- ✅ No ads or tracking
- ✅ No account required (for basic use)
- ✅ Community-driven development
- ✅ Transparent and privacy-focused

## 🎯 Changelog

### v1.5.0 (January 2026)

**New Features**
- Added "About" button with app information
- Added "Open Downloads Folder" button
- Added "Settings" preview button
- Added "Help" button with quick guide
- Fixed window size to prevent resize bugs
- Updated contact information

**Bug Fixes**
- Fixed resize/maximize breaking layout
- Fixed controls not adjusting to window size
- Fixed fullscreen display issues

**Improvements**
- Increased window height (600 → 640)
- Better button layout at bottom
- More professional appearance
- Eliminated empty space
- Updated all contact info in dialogs

**Technical**
- Changed window style to fixed size
- Added WS_OVERLAPPED instead of WS_OVERLAPPEDWINDOW
- Removed maximize and resize capabilities
- Added four new button controls
- Implemented four dialog functions

### Previous Versions

- **v1.4.0** - Modern GUI with drag-drop and system tray
- **v1.3.0** - Quality selection and batch queue
- **v1.2.0** - Revolutionary build system fix
- **v1.0.0** - Initial standalone release

## 📄 License & Credits

**SNATCH v1.5**
- **License**: MIT License
- **Author**: Abdanio Parchezzi
- **Project**: Project Alpha
- **Contact**: 
  - Email: cheeksparchezzi@gmail.com
  - Instagram: @oktramdani
  - GitHub: @Abdanio

**Dependencies:**
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - YouTube downloader
- [FFmpeg](https://ffmpeg.org) - Media processing

**Built With:**
- C language
- Win32 API
- MinGW-w64 GCC
- Windows Resource Compiler

## 🤝 Contributing

Have suggestions for v1.6? Found a bug?

- **Issues**: [GitHub Issues](https://github.com/Abdanio/Snatch/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Abdanio/Snatch/discussions)
- **Email**: cheeksparchezzi@gmail.com
- **Pull Requests**: Always welcome!

## 🌟 Thank You

SNATCH v1.5 completes the GUI with information access. No more empty space, better user guidance, and a more professional appearance.

The four buttons at the bottom provide instant access to:
- Application information
- Downloaded files
- Future settings
- Help and support

This makes SNATCH more user-friendly while maintaining its simplicity.

**Abdanio Parchezzi**  
*Creator of SNATCH*  
*January 2026*

---

<div align="center">

**SNATCH v1.5** - Project Alpha  
Made with C • Powered by yt-dlp & FFmpeg

**Contact**: cheeksparchezzi@gmail.com | @oktramdani

[⬆ Back to Top](#-snatch-v15---information--control-update)

</div>
