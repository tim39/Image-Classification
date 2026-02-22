# CLAUDE.md - Image-Classification Codebase Guide

## Project Overview

This is an educational Java project from the Artificial Intelligence course at Rutgers University. It implements Naive Bayes classifiers from scratch (no external ML libraries) for two tasks:

1. **Face detection** (`Project2.java`) - binary classification: face vs. not-face
2. **Digit recognition** (`Project2Digits.java`) - multi-class classification: handwritten digits 0-9

## Repository Structure

```
Image-Classification/
├── CLAUDE.md                          # This file
├── README.md                          # Brief project description
└── src/
    ├── Project2.java                  # Face classifier (binary)
    ├── Project2Digits.java            # Digit classifier (10-class)
    │
    ├── facedatatrain                  # Face training images (451 imgs, 60x70 px)
    ├── facedatatrainlabels.txt        # Training labels: one int per line (0 or 1)
    ├── facedatavalidation             # Face validation images (301 imgs)
    ├── facedatavalidationlabels.txt   # Validation labels
    ├── facedatatest                   # Face test images (150 imgs)
    ├── facedatatestlabels.txt         # Test labels
    │
    ├── digitdatatrainingimages        # Digit training images (5000 imgs, 28x28 px)
    ├── digitdatatraininglabels        # Training labels: one int per line (0-9)
    ├── digitdatavalidationimages      # Digit validation images (1000 imgs)
    ├── digitdatavalidationlabels      # Validation labels
    ├── digitdatatestimages            # Digit test images (1000 imgs)
    └── digitdatatestlabels            # Test labels
```

## Build and Run

There is no build system (no Maven, Gradle, or Ant). Compile and run manually from the `src/` directory.

### Compile

```bash
cd src/
javac Project2.java
javac Project2Digits.java
```

### Run

```bash
# Face classifier
java Project2

# Digit classifier
java Project2Digits
```

Both programs prompt interactively for a training percentage (integer 1-100). They then randomly sample that percentage of the training set, train the model, and report accuracy on the fixed test set.

**Critical:** The file paths in both `.java` files are hardcoded to Windows paths (`C:\Users\Tim\workspace\Project2\src\...`). **Before running, these paths must be updated** to match the actual data file locations on your system. Every `new File(...)` call in `main()` needs to be changed.

## Data File Formats

### Image files (`facedatatrain`, `digitdatatrainingimages`, etc.)
Plain text files where each line is one row of an image. Characters represent pixels:
- Space (`' '`) = background/off pixel
- Any other character (`#`, `+`, etc.) = foreground/on pixel

Images are stored sequentially with no separator between images:
- Face images: 70 lines × 60 characters each → 70 lines per image
- Digit images: 28 lines × 28 characters each → 28 lines per image

### Label files (`facedatatrainlabels.txt`, `digitdatatraininglabels`, etc.)
Plain text, one integer per line:
- Face labels: `0` (not-face) or `1` (face)
- Digit labels: `0` through `9`

## Algorithm: Naive Bayes Classifier

Both classifiers follow the same structure:

### Training (`train()`)
1. Randomly select `n` images from the training set (where `n = total * percentage / 100`).
2. For each selected image, read each pixel.
3. For every non-space pixel at position `(row, col)`, increment the per-class pixel usage counter at index `width*row + col`.
4. Also increment a class-agnostic `imagepixelusage` counter for every non-space pixel.

### Prior probability (`calculatePY()`)
Count how many selected training examples belong to each class. Returns a raw count, not a probability — the division by total happens during classification.

### Classification (`calculateFace()` / `calculateDigit()`)
For each test image:
1. Extract pixel presence as a binary array (`pixelstats[]`).
2. For each class, multiply conditional probabilities across all pixels:
   - Pixel present: `P(pixel=1 | class) = classPixelUsage[i] / classCount`
   - Pixel absent: `P(pixel=0 | class) = (classCount - classPixelUsage[i]) / classCount`
3. Multiply by the class prior.
4. Select the class with the highest resulting score (argmax).

**Zero-probability handling (face classifier only):** When floating-point underflow causes a product to reach exactly `0.0`, the loop index where this happened is recorded as the "failstate". If one class reaches zero and another does not, the non-zero class wins. If both reach zero, whichever survived longer (higher failstate index) wins. The digit classifier does not implement this fallback.

### Evaluation (`test()`)
Compare predicted labels against ground-truth labels and print:
```
Test Matches: X/N
You got Y% correct!
```

## Key Data Structures

### Image storage (transposed layout)
Images are stored in a **column-major / transposed** 2D array:

```java
char[width][totalRows]   // NOT char[height][width]
```

- Face: `char[60][totalLines]` where `totalLines = numImages * 70`
- Digit: `char[28][totalLines]` where `totalLines = numImages * 28`

To access pixel `(row, col)` of image `imageIndex`:
```java
image[col][row + imageIndex * imageHeight]
```

### Pixel feature indexing
Pixels are flattened into a 1D array using row-major order:
```java
index = width * row + col
// Face:  index = 60 * row + col  (0..4199)
// Digit: index = 28 * row + col  (0..783)
```

### Random training subset selection
The selection array stores `n` unique random indices drawn without replacement using a rejection-sampling loop. This is O(n²) in the worst case and can be slow at high percentages with large datasets.

## Known Issues and Limitations

1. **Hardcoded Windows file paths** — All `new File(...)` calls use absolute Windows paths that must be changed before the code will run on any other system.

2. **Bug in `Project2Digits.java` line 173** — The `onepixelusage` array is initialized by accidentally writing to `zeropixelusage` a second time:
   ```java
   // Bug: should be onepixelusage[b] = 0, not zeropixelusage[b] = 0
   for (int b = 0; b<784; b++) {
       zeropixelusage[b] = 0;  // line 173 — wrong array
   }
   ```
   This means `onepixelusage` is never explicitly zeroed (though Java default-initializes `int[]` to 0, so in practice it does not cause a runtime error).

3. **Same bug pattern on line 209** — `imagepixelusage` initialization also writes to `ninepixelusage` again instead.

4. **Floating-point underflow** — Multiplying hundreds or thousands of small probabilities together causes underflow to `0.0`. The face classifier has a "failstate" workaround; the digit classifier does not and silently defaults to class `0` in degenerate cases (since `chance` starts at `0.0` and `zerochance * py0` may also be `0`).

5. **No Laplace smoothing** — Zero-count pixels produce `0/classCount = 0` probability, which zeroes out the entire product. Standard Naive Bayes implementations add a smoothing constant (e.g., add 1 to numerator and 2 to denominator) to avoid this.

6. **Validation set unused** — `validate()` is called but commented out in both classifiers' `main()`. The digit `validate()` is also a stub that does not perform actual classification.

7. **No logarithmic probability space** — Computing products of many small floats is numerically unstable. The standard fix is to sum log-probabilities instead of multiplying raw probabilities.

8. **Inefficient subset lookup** — Training checks membership in `selection[]` with a linear scan for every image (`O(n)` per image), making the overall complexity `O(numImages * n)`.

## Conventions

- **No external dependencies** — Only `java.io` and `java.util` from the Java standard library.
- **Static methods only** — No instance state; all methods are `public static`.
- **Interactive input** — Training percentage is read from `stdin` via `Scanner`. Programs cannot run non-interactively without modifying `main()`.
- **Output format** — Results are printed to `stdout` with the format `"Test Matches: X/N"` and `"You got Y% correct!"`.
- **Commented-out code** — Many debugging `System.out.println` statements, timing blocks, and validation calls are preserved as block comments throughout the code.
- **No build scripts** — Compile manually with `javac`.

## Dataset Details

| Dataset | Images | Dimensions | Classes | Split |
|---------|--------|------------|---------|-------|
| Face    | 451 train / 301 val / 150 test | 60×70 px | 2 (face=1, not-face=0) | Fixed |
| Digits  | 5000 train / 1000 val / 1000 test | 28×28 px | 10 (0-9) | Fixed |

## What AI Assistants Should Know

- **Do not suggest adding external libraries** — this is a from-scratch educational implementation.
- **File path fixes are required** before any run attempt on non-Windows systems.
- **The pixel array layout is transposed** (`char[col][row]`) — be careful when reasoning about image indexing.
- **Validation is intentionally disabled** — the `validate()` calls are commented out in `main()`; this is not a bug to fix unless explicitly requested.
- **The `Stack` import is unused** in both files (imported but never referenced).
