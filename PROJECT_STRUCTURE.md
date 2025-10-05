# Project Structure

```
MANIM_OCR_INTEGRATION/
├── 📁 src/                          # React Frontend
│   ├── 📁 components/
│   │   ├── 📄 ExplanationViewer.jsx  # Text explanation display
│   │   ├── 📄 FloatingButton.jsx     # UI interaction buttons
│   │   ├── 📄 LoadingModal.jsx       # Progress tracking modal
│   │   ├── 📄 PdfViewer.jsx          # OCR image upload interface
│   │   ├── 📄 Toolbar.jsx            # Navigation toolbar
│   │   └── 📄 VideoPlayer.jsx        # Video playback component
│   ├── 📁 services/
│   │   └── 📄 api.js                 # Backend API integration
│   ├── 📄 App.js                     # Main React application
│   ├── 📄 index.js                   # React entry point
│   └── 📄 index.css                  # Global styles
├── 📁 public/
│   └── 📄 index.html                 # HTML template
├── 📁 backend/                       # Flask Backend
│   ├── 📄 app.py                     # Main Flask application
│   ├── 📄 mixtex_core.py             # OCR processing module
│   ├── 📄 requirements.txt           # Python dependencies
│   ├── 📄 .env.example              # Environment template
│   ├── 📁 onnx/                     # OCR model files (not in git)
│   ├── 📁 videos/                   # Generated videos (not in git)
│   └── 📁 __pycache__/              # Python cache (not in git)
├── 📄 package.json                   # Node.js dependencies
├── 📄 package-lock.json             # Dependency lock file
├── 📄 tailwind.config.js            # Tailwind CSS configuration
├── 📄 postcss.config.js             # PostCSS configuration
├── 📄 .gitignore                    # Git ignore rules
└── 📄 README.md                     # Project documentation
```

## Key Components

### Frontend (`src/`)
- **PdfViewer.jsx**: Main OCR interface for image upload and processing
- **VideoPlayer.jsx**: Embedded video player for generated animations
- **LoadingModal.jsx**: Real-time progress tracking with status updates
- **FloatingButton.jsx**: Interactive UI elements for user actions
- **api.js**: Centralized API communication layer

### Backend (`backend/`)
- **app.py**: Unified Flask server with OCR and Manim endpoints
- **mixtex_core.py**: MixTeX OCR engine integration
- **onnx/**: Pre-trained OCR model files (download separately)
- **videos/**: Generated Manim animations (runtime directory)

## Data Flow

```
Image Upload → OCR Processing → LaTeX Extraction → AI Analysis → Manim Generation → Video Output
     ↓              ↓              ↓              ↓              ↓              ↓
Frontend → Backend/OCR → MixTeX → AI Prompt → Manim Engine → Video File
```

## Configuration Files

- **tailwind.config.js**: Frontend styling configuration
- **package.json**: Node.js dependencies and scripts
- **requirements.txt**: Python dependencies
- **.env.example**: Environment variables template
- **.gitignore**: Files excluded from version control