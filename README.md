# Music Generation System | Applied AI

> React and Python/Flask project exploring machine learning for musical note analysis and MIDI generation.

**Status:** Project documentation describes the implementation; runtime behavior, tests and deployment have not been independently verified.

A comprehensive music generation system with **synthwave-themed frontend** and **ML-powered backend** that transforms musical notes into realistic compositions.

## ✨ Features

### Frontend (React + Synthwave Theme)
- 🎨 **Synthwave UI**: Retro-futuristic interface with neon colors and animations
- 📝 **Two-Page Flow**: Input → Analysis → Generation
- 📊 **Real-time Analysis**: ML-powered note analysis and statistics
- 📱 **Responsive Design**: Works on all devices

### Backend (Python + ML)
- 🤖 **ML Algorithms**: K-means clustering, PCA, statistical analysis
- 🎹 **Music Generation**: Realistic MIDI generation with proper timing
- 📈 **Note Analysis**: Melody, rhythm, and harmonic analysis
- 🎵 **Multiple Instruments**: Piano, violin, flute, guitar, and more
- ⚡ **Optimized Timing**: Natural note progression and flow

## 🏗️ Architecture

```
Frontend (React) ←→ Backend (Flask + ML)
     ↓                    ↓
Synthwave UI         Music Generation
Note Input           ML Analysis
Style Selection      MIDI Output
```

## 🚀 Quick Start

**Source layout:** The application is currently stored in `Music Generation.zip`, with the project under `NoteCrafter-main/`. Extract the archive and enter that folder before running the commands below. GitHub Actions validates archive integrity, expected source files, Python syntax and the React production build. API behavior, ML quality and deployment are separate, unverified checks.


### Prerequisites
- **Node.js** (v14+) for frontend
- **Python** (v3.8+) for backend
- **npm** or **yarn**

### 1. Frontend Setup
```bash
# Install dependencies
npm install

# Start development server
npm start
```
Frontend will run on `http://localhost:3000`

### 2. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Install Python dependencies
pip install -r requirements.txt

# Start Flask server
python app.py
```
Backend will run on `http://localhost:5000`

## 🎯 How to Use

### Step 1: Input Notes
1. Enter musical notes in standard notation: `C4 E4 G4 A4 B4 C5`
2. Supports sharps: `C#4 D#5 F#3`
3. Click "Parse Notes" to analyze

### Step 2: Review Analysis
- **Basic Stats**: Note count, frequency range
- **Melody Analysis**: Direction, intervals, variety
- **Harmonic Analysis**: Note distribution, most common notes
- **ML Insights**: Clustering, feature importance

### Step 3: Generate Music
1. Select music style (Classical, Jazz, Pop, Ambient)
2. Click "Generate Music"
3. Download the MIDI file

## 🧠 ML Algorithms Used

### Note Analysis
- **K-means Clustering**: Groups similar notes
- **PCA (Principal Component Analysis)**: Dimensionality reduction
- **Statistical Analysis**: Frequency, velocity, timing patterns

### Music Generation
- **Frequency Analysis**: Note-to-frequency conversion
- **Timing Optimization**: Natural note progression
- **Style Templates**: Genre-specific parameters

### Libraries Used
- **scikit-learn**: ML algorithms
- **librosa**: Audio analysis
- **music21**: Music theory and generation
- **pretty_midi**: MIDI file handling
- **numpy/pandas**: Data processing

## 🎼 Supported Music Styles

| Style | Tempo | Instrument | Characteristics |
|-------|-------|------------|-----------------|
| **Classical** | 120 BPM | Piano | Legato, moderate dynamics |
| **Jazz** | 140 BPM | Piano | Swing, staccato |
| **Pop** | 100 BPM | Piano | Bright, normal articulation |
| **Ambient** | 80 BPM | Flute | Soft, legato |

## 📁 Project Structure

```
music-generation-system/
├── src/                    # React frontend
│   ├── App.js             # Main component
│   ├── App.css            # Synthwave styling
│   └── index.css          # Global styles
├── backend/               # Python backend
│   ├── app.py            # Flask server
│   ├── note_parser.py    # Note parsing logic
│   ├── ml_processor.py   # ML algorithms
│   ├── music_generator.py # Music generation
│   └── requirements.txt  # Python dependencies
└── package.json          # Node.js dependencies
```

## 🔧 API Endpoints

### POST `/api/parse-notes`
Parse and analyze musical notes
```json
{
  "notes": "C4 E4 G4 A4 B4 C5"
}
```

### POST `/api/generate-music`
Generate music from parsed notes
```json
{
  "parsed_notes": [...],
  "style": "classical"
}
```

### GET `/api/download/<filename>`
Download generated MIDI file

## 🎨 Customization

### Frontend Theme
Modify colors in `src/App.css`:
```css
--primary-color: #00ffff;    /* Cyan */
--secondary-color: #ff00ff;  /* Magenta */
--background: #0a0a0a;       /* Dark background */
```

### Backend Styles
Add new styles in `backend/music_generator.py`:
```python
'custom_style': {
    'tempo': 110,
    'instrument': 'guitar',
    'dynamics': 'bright',
    'articulation': 'normal'
}
```

## 🐛 Troubleshooting

### Frontend Issues
- **CORS Error**: Ensure backend is running on port 5000
- **No Audio**: This version generates MIDI files, not real-time audio
- **Styling Issues**: Check browser compatibility

### Backend Issues
- **Import Errors**: Install all requirements: `pip install -r requirements.txt`
- **Port Conflicts**: Change port in `app.py`
- **ML Errors**: Ensure scikit-learn and numpy are installed

## 🔮 Future Enhancements

- [ ] Real-time audio playback
- [ ] More music styles and instruments
- [ ] Advanced ML models (LSTM, Transformer)
- [ ] User accounts and saved compositions
- [ ] Collaborative music creation
- [ ] AI-powered melody suggestions

## 📄 License

Consult the repository license file, if available, for applicable terms.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Built with ❤️ using React, Python, and Machine Learning**
