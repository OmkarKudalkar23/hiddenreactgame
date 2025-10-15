# Shadows of Bhangarh - React Version

A horror-themed hidden object game built with React and Three.js.

## 🎮 Game Features

- **Multi-Room System**: Explore 4 haunted rooms (Entrance Hall, Living Room, Study, Attic)
- **Hidden Objects**: Find cryptic artifacts with riddle-based clues
- **Scoring System**: +5 points for correct finds, -2 for wrong clicks
- **Timer Challenge**: 5 minutes per room
- **360° Panoramic Views**: Drag to look around the room
- **Jumpscare Mechanics**: Stay alert!
- **Door Transition Animations**: Cinematic room transitions
- **Mobile D-Pad Controls**: Touch-friendly navigation
- **Audio System**: Background music and sound effects
- **Score Persistence**: Scores saved to backend API

## 🚀 Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Copy Assets to Public Folder

Copy the following from the original project to `public/`:

```
public/
├── assets/
│   ├── bg.jpg, bg8.jpg, bg9.jpg, bg4.jpg (room backgrounds)
│   ├── dooropening.mp4
│   └── items/ (all PNG/JPG item images)
├── audio/
│   ├── background.mp3
│   ├── correct.mp3
│   └── wrong.mp3
└── jumpscare/
    └── jumpscare.mp4
```

### 3. Run Development Server

```bash
npm run dev
```

Visit: `http://localhost:3000`

### 4. Build for Production

```bash
npm run build
```

## 🎯 Game Controls

### Desktop
- **Mouse Drag**: Look around the room
- **Click**: Select objects
- **Mouse Wheel**: Zoom in/out

### Mobile
- **Drag**: Navigate view
- **Tap**: Select objects
- **D-Pad**: Arrow controls for camera rotation

## 📁 Project Structure

```
react-version/
├── public/
│   ├── assets/       # Backgrounds and items
│   ├── audio/        # Sound effects
│   └── jumpscare/    # Video files
├── src/
│   ├── Game.jsx      # Main game component
│   ├── Game.css      # All styles
│   ├── main.jsx      # React entry point
│   └── index.css     # Global styles
├── package.json
├── vite.config.js
└── README.md
```

## 🔧 Configuration

### Backend Score Integration

Update the API URL in `Game.jsx`:

```javascript
const NEXT_JS_API_URL = 'https://your-backend-url.com';
```

## 🎨 Customization

### Adding New Rooms

Edit the `roomsData` array in `Game.jsx`:

```javascript
const roomsData = [
  {
    name: 'Room Name',
    background: '/assets/your-background.jpg',
    objects: ['Object1', 'Object2'],
    fakeObjects: ['Decoy1'],
    doorPosition: { x: 0, y: -50, z: -250 },
    doorRotation: { x: 0, y: 0, z: 0 }
  }
];
```

### Adding Clues

Update the `clueMap` object:

```javascript
const clueMap = {
  'Object Name': 'Your cryptic riddle here...'
};
```

## 🐛 Troubleshooting

### Black Screen Issue
- Ensure all background images are in `public/assets/`
- Check browser console for texture loading errors
- Verify Three.js material uses `side: THREE.DoubleSide`

### Audio Not Playing
- Modern browsers require user interaction before playing audio
- Click anywhere to enable audio playback

### Performance Issues
- Reduce texture quality
- Lower sphere geometry segments in `Game.jsx`
- Disable shadow effects

## 📝 Original Credits

Converted from vanilla HTML/CSS/JS to React + Three.js
Original game: Shadows of Bhangarh Hidden Object Game

## 🏗️ Tech Stack

- **React 18**: UI framework
- **Three.js**: 3D rendering and panorama
- **Vite**: Build tool and dev server
- **CSS3**: Animations and styling
