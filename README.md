# Rubik's Cube Solver

A React-based interactive 3D Rubik's Cube solver application. This project provides a modern web-based visualization of a Rubik's Cube with interactive controls, built with React, JavaScript, and CSS 3D transforms.

## 🎮 Features

- **3D Cube Visualization**: Interactive 3D rendering of a Rubik's Cube using CSS 3D transforms
- **React Components**: Modular, reusable React-based architecture
- **Mouse Interaction**: 
  - Drag to rotate the entire cube for different viewing angles
  - Click on cube faces to rotate individual layers
- **Animated Rotations**: Smooth animations for cube face rotations
- **Color-Coded Stickers**: Standard Rubik's Cube color scheme (Blue, Green, Yellow, White, Orange, Red)
- **Responsive Design**: Works seamlessly across different screen sizes and devices

## 📁 Project Structure

```
Rubik-s-Cube-Solver/
├── solver-asset/
│   ├── app/                    # Main React solver application
│   │   ├── index.html         # HTML entry point
│   │   ├── script.js          # JavaScript logic & React components
│   │   └── style.css          # Application styling
│   ├── cube/                   # Cube visualization demo
│   │   ├── index.html         # Demo entry point
│   │   ├── script.js          # Demo JavaScript
│   │   └── style.css          # Demo styles
│   └── color-track-test/      # Color tracking and detection utilities
├── package-lock.json          # Dependency lock file
└── README.md                  # Documentation
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager
- A modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/IshaMadeeha/Rubik-s-Cube-Solver.git
cd Rubik-s-Cube-Solver
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Start the development server:
```bash
npm start
# or
yarn start
```

4. Open your browser and navigate to:
```
http://localhost:3000
```

### Building for Production

```bash
npm run build
# or
yarn build
```

This creates an optimized production build in the `build/` directory.

## 🎯 How to Use

### Viewing & Rotating the Cube
- **Drag with Mouse**: Click and drag anywhere on the cube to rotate your view
- **Rotate Faces**: Click on a specific face of the cube to rotate that layer
- **Smooth Animations**: Watch as faces rotate smoothly with automatic sticker updates

### Cube State
The current cube state is represented internally with standard Rubik's Cube notation:
- `u` - Up face
- `d` - Down face
- `l` - Left face
- `r` - Right face
- `f` - Front face
- `b` - Back face

## 💡 Technical Details

### Architecture
- **React**: Component-based architecture for maintainability and reusability
- **CSS 3D Transforms**: Modern CSS for 3D rendering without external libraries
- **State Management**: React state hooks for managing cube position and piece data

### 3D Rendering
- Uses CSS 3D transforms (`transform`, `perspective`, `rotateX`, `rotateY`, `rotateZ`)
- 26-piece cube structure (24 stickers + center + core)
- Smooth animations using `requestAnimationFrame`

### Cube Logic
- **Piece Assembly**: Dynamic positioning of all 26 cube pieces
- **Face Rotation**: Sophisticated sticker swapping with smooth animations
- **State Management**: Current cube state tracked through React state and piece IDs

### Key Functions
- `assembleCube()`: Initializes and positions all 26 pieces
- `animateRotation()`: Animates face rotations with smooth transitions
- `swapPieces()`: Updates sticker positions after rotations
- `getPieceBy()`: Retrieves pieces by face and index

## 📦 Technology Stack

- **React.js**: UI framework and component management
- **JavaScript (ES6+)**: Core application logic
- **CSS3**: 3D transforms, animations, and styling
- **HTML5**: Semantic markup and structure
- **CSS 3D Perspective**: Advanced 3D visualization

## 📊 Language Composition

- HTML: 47.3%
- JavaScript: 36.8%
- CSS: 15.9%

## 🛠️ Development

### Project Status
This project is actively being developed. Current implementation includes:
- ✅ React-based 3D Cube visualization
- ✅ Interactive mouse controls
- ✅ Face rotation animations
- ✅ Responsive component structure
- ⏳ Cube solving algorithm integration
- ⏳ Camera-based color detection

### Future Enhancements
- [ ] Implement advanced solving algorithms (Kociemba, CFOP)
- [ ] Keyboard controls for standard move notation
- [ ] Move history with undo/redo functionality
- [ ] Real-time camera-based color detection
- [ ] Difficulty levels and scramble modes
- [ ] Solution step-by-step guide
- [ ] Performance optimizations and memoization
- [ ] Unit and integration tests

## 📝 Cube State Representation

The solver tracks the cube state using a string composed of all 54 stickers:

```javascript
cubeState = [
  frontFace,    // 9 stickers (F)
  rightFace,    // 9 stickers (R)
  upperFace,    // 9 stickers (U)
  downFace,     // 9 stickers (D)
  leftFace,     // 9 stickers (L)
  backFace      // 9 stickers (B)
].join('')       // Total: 54 characters
```

Each sticker is represented by its color code or position indicator.

## 🤝 Contributing

Contributions are welcome! Please feel free to:
- Report bugs or issues
- Suggest new features
- Submit pull requests with improvements
- Improve documentation and examples

### Development Guidelines
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 🎓 Learning Resources

- [React Documentation](https://react.dev)
- [CSS 3D Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/perspective)
- [Rubik's Cube Notation](https://ruwix.com/the-rubiks-cube/notation/)
- [Solving Methods](https://www.rubiks.com/en-us/how-to-solve-rubiks-cube)
- [Kociemba's Algorithm](https://en.wikipedia.org/wiki/Optimal_solutions_for_Rubik's_Cube#Kociemba_algorithm)

## 🐛 Troubleshooting

### Port Already in Use
If port 3000 is already in use:
```bash
npm start -- --port 3001
```

### Build Issues
Clear node_modules and reinstall:
```bash
rm -rf node_modules package-lock.json
npm install
```

### 3D Transform Not Working
Ensure your browser supports CSS 3D transforms. Most modern browsers do, but update if needed.

## 👨‍💻 Author

**IshaMadeeha**

## 📞 Support

If you have questions or need help:
- Open an issue on GitHub
- Check the existing documentation
- Review code comments for implementation details
- Refer to learning resources above

## 🎉 Acknowledgments

- React community for excellent documentation
- CSS 3D transform pioneers
- Rubik's Cube enthusiasts and algorithm researchers

---

**Happy solving! 🧩**
