# Python-Contrast-Increase-using-Morphological-Operators

Contrast enhancement of a colour satellite image with grey-scale morphology written from scratch in Python. The script implements dilation, erosion, opening and closing by hand, applies a contrast equation to each RGB channel of the Suez Canal image, and compares the effect of the structuring-element size and the two weights a and b. Written as Assignment 2 (`Assignment2.py`).

## The equation

Use the Equation to increase the contrast:

```
ImageNew = ImageOld + ConstantA * ( ImageOld - Opening(ImageOld,ConstantB) ) - ConstantB * (Closing(ImageOld,ConstantB) - ImageOld)
```

In the code this is `I + a * (I - Opening(I, B)) - b * (Closing(I, B) - I)`, where `B` is the square structuring element and `a`, `b` are the two weights. `I - Opening(I, B)` is the white top-hat (bright details), and `Closing(I, B) - I` is the black top-hat (dark details).

## Method

1. Read `Suez Canal.png` with OpenCV and split it into its blue, green and red channels (as 64-bit integers).
2. **Dilation** and **erosion** slide the structuring element over the channel and take the local maximum or minimum.
3. **Opening** = erosion then dilation; **closing** = dilation then erosion.
4. Apply the equation to each channel with the chosen `B`, `a` and `b`.
5. Merge the three channels back and save the result as `NewRBGContrast <size> a=<a> b=<b>.jpg`.

The structuring element and the weights are set at the top of the script (`B = np.ones((3,3))`, `a = 5`, `b = 1` in the committed version).

## Tech stack

- Python 3
- NumPy, OpenCV (`cv2`), SciPy, Matplotlib, pandas, scikit-learn (all imported by the script)

## Repository structure

```
.
├── Assignment2.py                     # morphology operators and the contrast equation
├── Reasons.txt                        # written answers to the comment questions
├── Suez Canal.png                     # input image
├── NewRBGContrast 3x3 a=1 b=1.jpg
├── NewRBGContrast 9x9 a=1 b=1.jpg
├── NewRBGContrast 3x3 a=5 b=1.jpg
├── NewRBGContrast 3x3 a=1 b=5.jpg
└── README.md
```

## How to run

```bash
pip install numpy opencv-python scipy matplotlib pandas scikit-learn
python Assignment2.py
```

Run it from the repository folder. To reproduce another result, change `B`, `a` and `b` at the top of the script and the output file name in the `cv2.imwrite` call.

## Results

The output image with a square structuring element of size 3 x 3 when a = 1 and b = 1:

![3x3, a=1, b=1](NewRBGContrast%203x3%20a=1%20b=1.jpg)

The output image with a square structuring element of size 9 x 9 when a = 1 and b = 1:

![9x9, a=1, b=1](NewRBGContrast%209x9%20a=1%20b=1.jpg)

The output image with a square structuring element of size 3 x 3 when a = 5 and b = 1:

![3x3, a=5, b=1](NewRBGContrast%203x3%20a=5%20b=1.jpg)

The output image with a square structuring element of size 3 x 3 when a = 1 and b = 5:

![3x3, a=1, b=5](NewRBGContrast%203x3%20a=1%20b=5.jpg)

Input image for comparison: ![Suez Canal input](Suez%20Canal.png)

## Comments (from `Reasons.txt`)

**Why the equation increases contrast.** Opening in the expression extracts the bright embeddings/features (high-valued pixels), and closing extracts the dark ones. Adding the bright and subtracting the dark increases the contrast and brightens the image, tuned by a and b.

**Effect of increasing the structuring-element size.** A larger structuring element lets more pixels take part in the opening and closing. The dilation part of the closing grows in the same way, but the two terms do not cancel each other because they are not the complement of each other.

**Effect of increasing or decreasing a and b.** Increasing a increased the contrast and brightened the image while keeping the main effect of the enhancement, with more edges detected clearly. Increasing b only increased the edge detection.

**Suggestion that could decrease the contrast using morphological operators.** Lowering the value of a could decrease the contrast, or the signs of the expression could be changed so that it focuses more on the dark embeddings, which decreases the contrast.

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
