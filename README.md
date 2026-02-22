# Real-Time Sudoku Solver (OpenCV + Keras)

## Description
A real-time Sudoku puzzle solver that uses your webcam to detect a Sudoku grid, reads the digits using a trained Keras CNN model, solves the puzzle with a backtracking algorithm, and overlays the solution directly onto the live video feed.

## How It Works
1. Captures webcam frames and applies Gaussian blur + adaptive thresholding
2. Detects the largest quadrilateral contour (the Sudoku grid)
3. Applies a perspective warp to extract and flatten the grid
4. Splits the grid into 81 cells and classifies each digit using a Keras CNN (`digit_model.h5`)
5. Solves the puzzle using a backtracking algorithm (`SudokuSolver.py`)
6. Overlays the solution back onto the original video frame using inverse perspective transform

## Files
| File | Description |
|------|-------------|
| `Sudoku.py` | Main application — webcam capture, grid detection, digit classification, solution overlay |
| `SudokuSolver.py` | Standalone backtracking Sudoku solver — works independently of OpenCV |

## Installation
```bash
git clone https://github.com/bucks-hub/realtime-sudoku-solver-opencv
cd realtime-sudoku-solver-opencv
pip install -r requirements.txt
```

## Usage
```bash
python Sudoku.py
```
Point your webcam at a printed Sudoku puzzle. The solver will detect the grid, solve it, and display the solution overlaid on the live feed. Press `q` to quit.

### Using the Solver Independently
```python
import SudokuSolver as sol

grid = [
    "530070000",
    "600195000",
    "098000060",
    "800060003",
    "400803001",
    "700020006",
    "060000280",
    "000419005",
    "000080079"
]
result = sol.sudoku(grid)
print(result)
```

## Requirements
- Python 3.7+
- OpenCV (`cv2`)
- NumPy
- TensorFlow / Keras
- A trained digit classifier model: **`digit_model.h5`** *(not included — see note below)*

## ⚠️ Important: Model Dependency
This project requires a trained Keras model `digit_model.h5` capable of classifying 28×28 grayscale digit images (0–9). You must either:
- Train your own model on a digit dataset (e.g., MNIST or a custom Sudoku digit dataset)
- Or source a compatible pre-trained model

Place the `digit_model.h5` file in the same directory as `Sudoku.py` before running.

## ⚠️ Keras API Note
This code uses the deprecated `predict_classes()` method (removed in TensorFlow 2.6+). If you encounter an `AttributeError`, replace:
```python
prediction = classifier.predict_classes(x)
```
with:
```python
import numpy as np
prediction = np.argmax(classifier.predict(x), axis=-1)
```

## License
MIT License

## Notes
- `SudokuSolver.py` is a standalone, reusable backtracking solver — no CV dependencies required
- Works best with clearly printed Sudoku grids under good lighting
- Grid must fill a significant portion of the camera frame for reliable detection
