# SmartHome Dashboard

## Overview
A modern SmartHome dashboard with interactive controls for home automation, energy monitoring, and device management. Features a clean, mobile-first design with dark theme support.

## Features

### 🏠 Dashboard
- **Quick Scenes**: Home, Away, Movie, Sleep modes
- **Active Devices**: Real-time device status and controls
- **Weather Integration**: Live weather display
- **Music Player**: Built-in audio controls with playlist

### 🤖 Automation
- **Smart Scenes**: Pre-configured automation templates
- **Custom Automations**: Time/location/device-based triggers
- **Scene Editor**: Visual automation builder
- **AI Suggestions**: Intelligent automation recommendations

### ⚡ Energy Monitoring
- **Real-time Usage**: Live power consumption tracking
- **Cost Analysis**: Daily/monthly expense calculations
- **Device Breakdown**: Individual device energy usage
- **Eco Mode**: Energy-saving optimizations

### 🎛️ Device Control
- **Light Control**: Brightness and color temperature
- **Thermostat**: Temperature and mode settings
- **Security**: Door locks and camera feeds
- **TV Control**: Entertainment device management

### ⚙️ Settings
- **Profile Management**: User preferences and settings
- **Device Management**: Connected device overview
- **Family Members**: Multi-user support
- **System Preferences**: Theme and app settings

## Files Structure

```
mobile_app/
├── index.html          # Main dashboard
├── automation.html     # Automation & scenes
├── energy.html         # Energy monitoring
├── settings.html       # App settings
├── lamp-control.html   # Device control
├── insights.html       # Analytics & insights
├── onboarding.html     # Setup wizard
├── cameras.html        # Security cameras
├── voice.html          # Voice control
├── music/              # Audio files
└── README.md          # This file
```

## How to Use

1. **Start**: Open `index.html` in your browser
2. **Navigate**: Use bottom navigation or direct links
3. **Interact**: Click buttons, adjust sliders, toggle switches
4. **Customize**: Modify settings and preferences
5. **Reset**: Use "Clear Data" to reset all settings

## Technical Features

- **Responsive Design**: Mobile-optimized interface
- **Dark Theme**: Consistent dark mode throughout
- **Interactive Controls**: Real-time UI updates
- **Data Persistence**: Settings saved in localStorage
- **Smooth Animations**: CSS transitions and micro-interactions

## Browser Compatibility

- Modern browsers with ES6+ support
- Mobile browsers (iOS Safari, Chrome Mobile)
- Desktop browsers (Chrome, Firefox, Safari, Edge)

## Development

Built with:
- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first styling
- **Vanilla JavaScript** - Interactive functionality
- **Material Symbols** - Icon system
- **Google Fonts** - Typography

## Local Server

To run with a local server:

```bash
cd mobile_app
python3 -m http.server 8000
# Then visit http://localhost:8000/index.html
```