# Rubik's Cube Solver

An interactive 3D Rubik's Cube solver built with vanilla HTML, CSS, and JavaScript. This project provides a web-based visualization of a Rubik's Cube with interactive controls and an implementation framework for solving algorithms.

## 🎮 Features

- **3D Cube Visualization**: Interactive 3D rendering of a Rubik's Cube using CSS 3D transforms
- **Mouse Interaction**: 
  - Drag to rotate the entire cube for different viewing angles
  - Click on cube faces to rotate individual layers
- **Animated Rotations**: Smooth animations for cube face rotations
- **Color-Coded Stickers**: Standard Rubik's Cube color scheme (Blue, Green, Yellow, White, Orange, Red)
- **Responsive Design**: Works across different screen sizes

## 📁 Project Structure

```
Rubik-s-Cube-Solver/
├── solver-asset/
│   ├── app/                    # Main solver application
│   │   ├── index.html         # HTML structure
│   │   ├── script.js          # JavaScript logic
│   │   └── style.css          # Styling
│   ├── cube/                   # Pure cube visualization demo
│   │   ├── index.html
│   │   ├── script.js
│   │   └── style.css
│   └── color-track-test/      # Color tracking utilities
├── package-lock.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No external dependencies required

### Installation & Running

1. Clone the repository:
```bash
git clone https://github.com/IshaMadeeha/Rubik-s-Cube-Solver.git
cd Rubik-s-Cube-Solver
```

2. Open the application in your browser:
   - **Solver App**: Open `solver-asset/app/index.html`
   - **Cube Demo**: Open `solver-asset/cube/index.html`

Alternatively, use a local server:
```bash
python -m http.server 8000
# or with Node.js
npx http-server
```

Then navigate to `http://localhost:8000/solver-asset/app/` or `http://localhost:8000/solver-asset/cube/`

## 🎯 How to Use

### Viewing & Rotating the Cube
- **Drag with Mouse**: Click and drag anywhere on the cube to rotate your view
- **Rotate Faces**: Click on a specific face of the cube to rotate that layer

### Cube State
The current cube state is represented internally with face notations:
- `u` - Up
- `d` - Down
- `l` - Left
- `r` - Right
- `f` - Front
- `b` - Back

## 💡 Technical Details

### 3D Rendering
- Uses CSS 3D transforms (`transform`, `perspective`, `rotateX`, `rotateY`, `rotateZ`)
- 26-piece structure (24 stickers + center + core)
- Smooth animations using `requestAnimationFrame`

### Cube Logic
- **Piece Assembly**: Dynamic positioning of 26 cube pieces
- **Face Rotation**: Swaps stickers while animating rotations
- **State Management**: Current cube state tracked through piece IDs

### Key Functions
- `assembleCube()`: Initializes and positions all 26 pieces
- `animateRotation()`: Animates face rotations smoothly
- `swapPieces()`: Updates sticker positions after rotations
- `getPieceBy()`: Retrieves pieces by face and index

## 🔄 Technology Stack

- **HTML5**: Structure and semantic markup
- **CSS3**: 3D transforms, animations, and styling
- **JavaScript (ES6+)**: Cube logic, interactions, and animations
- **CSS 3D Perspective**: For 3D visualization

## 📊 Language Composition

- HTML: 47.3%
- JavaScript: 36.8%
- CSS: 15.9%

## 🛠️ Development

### Project Status
This project is in active development. The foundation includes:
- ✅ 3D Cube visualization
- ✅ Interactive mouse controls
- ✅ Face rotation animations
- ⏳ Cube solving algorithm integration (in progress)
- ⏳ Color detection for real cube input

### Future Enhancements
- [ ] Implement cube solving algorithm (e.g., Kociemba's algorithm)
- [ ] Add keyboard controls for moves
- [ ] Add move history/undo functionality
- [ ] Integrate camera-based color detection
- [ ] Add difficulty levels and scramble options
- [ ] Performance optimizations

## 📝 Cube State Representation

The solver tracks the cube state using a single string composed of all 54 stickers:
```javascript
cubeState = [
  frontFace,    // 9 stickers
  rightFace,    // 9 stickers
  upperFace,    // 9 stickers
  downFace,     // 9 stickers
  leftFace,     // 9 stickers
  backFace      // 9 stickers
].join('')       // Total: 54 characters
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## 📄 License

This project is open source and available under the MIT License.

## 🎓 Learning Resources

- [CSS 3D Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/perspective)
- [Rubik's Cube Notation](https://ruwix.com/the-rubiks-cube/notation/)
- [Kociemba's Algorithm](https://en.wikipedia.org/wiki/Optimal_solutions_for_Rubik's_Cube#Kociemba_algorithm)

## 👨‍💻 Author

**IshaMadeeha**

## 📞 Support

If you have questions or need help, please:
- Open an issue on GitHub
- Check existing documentation
- Review the code comments

---

**Enjoy solving! 🧩**
