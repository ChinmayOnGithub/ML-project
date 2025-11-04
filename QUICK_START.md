# Quick Start Guide - Run This Project in 5 Steps

## ⚠️ IMPORTANT: You Need the Dataset First!

The notebooks reference dataset files that are NOT in this repository. You need to either:

### Option 1: Get the OASIS Dataset (Recommended)
1. Go to: https://www.oasis-brains.org/
2. Register for free access
3. Download the cross-sectional dataset
4. You'll get:
   - CSV file with clinical data
   - MRI brain scan images

### Option 2: Use Your Own Dataset
Modify the notebooks to use your own Alzheimer's dataset with similar structure.

---

## Step-by-Step Instructions

### Step 1: Create Python Virtual Environment (Recommended)

Creating a virtual environment keeps your project dependencies isolated and prevents conflicts.

#### On Windows:
```bash
# Navigate to project folder
cd path/to/MLproject

# Create virtual environment
python -m venv alzheimer_env

# Activate it
alzheimer_env\Scripts\activate
```

#### On Mac/Linux:
```bash
# Navigate to project folder
cd path/to/MLproject

# Create virtual environment
python3 -m venv alzheimer_env

# Activate it
source alzheimer_env/bin/activate
```

**You'll see `(alzheimer_env)` in your terminal when activated.**

---

### Step 2: Install Python Packages

With the virtual environment activated, run:

```bash
pip install -r requirements.txt
```

Wait for installation to complete (2-5 minutes).

**Note:** If you get errors, try:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

### Step 3: Download & Place Dataset

Create this folder structure:
```
MLproject/
├── Dataset/
│   ├── oasis_cross-sectional.csv
│   └── FINAL.xlsx
├── Split Dataset/
│   ├── train/
│   │   ├── Mild Dementia/
│   │   ├── Moderate Dementia/
│   │   ├── No Dementia/
│   │   └── Severe Dementia/
│   └── test/
│       ├── Mild Dementia/
│       ├── Moderate Dementia/
│       ├── No Dementia/
│       └── Severe Dementia/
```

---

### Step 4: Update File Paths in Notebooks

**You MUST update these paths to match your system:**

#### In `Data_Preprocessing.ipynb`:
Find this line:
```python
df = pd.read_csv('oasis_cross-sectional.csv')
```
Change to:
```python
df = pd.read_csv('Dataset/oasis_cross-sectional.csv')  # Your actual path
```

#### In `Fusion_Final.ipynb` and `Numerical/Algorithms.ipynb`:
Find this line:
```python
df = pd.read_excel('/Users/sukanya/Documents/Alziemers Multi Modal/Dataset/FINAL.xlsx')
```
Change to:
```python
df = pd.read_excel('Dataset/FINAL.xlsx')  # Your actual path
```

#### In all `MRI Images/*.ipynb` files:
Find these lines:
```python
train_dir = '/Users/sukanya/Documents/Alziemers Multi Modal/Split Dataset/train'
test_dir = '/Users/sukanya/Documents/Alziemers Multi Modal/Split Dataset/test'
```
Change to:
```python
train_dir = 'Split Dataset/train'  # Your actual path
test_dir = 'Split Dataset/test'    # Your actual path
```

---

### Step 5: Start Jupyter Notebook

In terminal, run:
```bash
jupyter notebook
```

Your browser will open with the project files.

---

### Step 6: Run Notebooks in This Order

#### 6.1 First: Preprocess Data
1. Open `Data_Preprocessing.ipynb`
2. Click **Cell → Run All**
3. Wait for completion (2-5 minutes)
4. This creates the processed dataset

#### 6.2 Second: Train Clinical Model
1. Open `Numerical/Algorithms.ipynb`
2. Click **Cell → Run All**
3. Wait for completion (5-10 minutes)
4. You'll see accuracy results for different models

#### 6.3 Third: Train MRI Model (Optional - takes longer)
1. Open `MRI Images/Xception.ipynb`
2. Click **Cell → Run All**
3. Wait for completion (30-60 minutes with GPU, 2-4 hours without)
4. You'll see training progress and accuracy

#### 6.4 Fourth: Multimodal Fusion
1. Open `Fusion_Final.ipynb`
2. Click **Cell → Run All**
3. Wait for completion (5-10 minutes)
4. You'll see final combined model results

---

## What You'll See

### After Data_Preprocessing.ipynb:
- Dataset info (436 rows, 12 columns)
- Missing values handled
- Encoded categorical variables
- Ready-to-use dataset

### After Numerical/Algorithms.ipynb:
- Model comparison table
- Confusion matrices
- **Random Forest: 99.5% accuracy** ✓
- Performance metrics

### After MRI Images/Xception.ipynb:
- Training/validation accuracy plots
- **Xception: 99.51% accuracy** ✓
- Confusion matrix for image classification

### After Fusion_Final.ipynb:
- Combined model results
- Final predictions
- Multimodal performance

---

## Minimal Run (For Quick Demo)

If you just want to see it work quickly:

1. **Create & activate virtual environment:**
   ```bash
   python -m venv alzheimer_env
   # Windows: alzheimer_env\Scripts\activate
   # Mac/Linux: source alzheimer_env/bin/activate
   ```

2. **Install minimal packages:**
   ```bash
   pip install pandas numpy scikit-learn xgboost openpyxl jupyter matplotlib seaborn
   ```

3. **Update paths** in `Numerical/Algorithms.ipynb`

4. **Run only:**
   - `Numerical/Algorithms.ipynb` (clinical features only)
   
5. **See results** in 10 minutes!

---

## Common Issues & Solutions

### ❌ "FileNotFoundError: No such file or directory"
**Fix:** Update the file path in the notebook to match where your dataset is located.

### ❌ "ModuleNotFoundError: No module named 'tensorflow'"
**Fix:** Make sure virtual environment is activated, then run `pip install tensorflow`

### ❌ "ModuleNotFoundError: No module named 'xgboost'"
**Fix:** Make sure virtual environment is activated, then run `pip install xgboost`

### ❌ Jupyter won't start
**Fix:** Run `pip install jupyter` then `jupyter notebook`

### ❌ Virtual environment not activating
**Fix (Windows):** Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` in PowerShell, then try again

### ❌ "python: command not found" (Mac/Linux)
**Fix:** Use `python3` instead of `python`

### ❌ Want to deactivate virtual environment?
**Fix:** Just type `deactivate` in terminal

### ❌ Out of memory error
**Fix:** Reduce batch size in the notebook:
```python
batch_size=16  # Change from 32 to 16
```

### ❌ Training is very slow
**Fix:** This is normal without GPU. Consider:
- Running only clinical models (faster)
- Using Google Colab (free GPU)
- Reducing image size to 128x128

---

## For Your Presentation

### What to Run Before Presenting:
1. `Data_Preprocessing.ipynb` - Show data cleaning
2. `Numerical/Algorithms.ipynb` - Show model comparison
3. `Fusion_Final.ipynb` - Show final results

### What to Show:
- Dataset overview (436 patients, 4 dementia categories)
- Model comparison (Random Forest: 99.5%)
- Confusion matrices
- Performance metrics table
- Multimodal fusion concept

### Key Points to Mention:
- ✓ Multimodal approach (clinical + MRI)
- ✓ 99.5% accuracy achieved
- ✓ 4-class classification
- ✓ OASIS dataset (Washington University)
- ✓ Transfer learning with Xception

---

## Need the Dataset?

**OASIS Dataset:**
- Website: https://www.oasis-brains.org/
- Free for research
- Requires registration
- Contains 436 subjects
- Includes MRI scans + clinical data

**Alternative:**
- Use Kaggle Alzheimer's datasets
- Search: "Alzheimer MRI dataset"
- Adapt the code to your dataset structure

---

## Time Required

| Task | Time |
|------|------|
| Install packages | 5 min |
| Download dataset | 10-30 min |
| Update file paths | 5 min |
| Run preprocessing | 5 min |
| Run clinical models | 10 min |
| Run MRI models | 1-4 hours |
| Run fusion | 10 min |
| **Total (without MRI)** | **35 min** |
| **Total (with MRI)** | **2-5 hours** |

---

## Why Use Virtual Environment?

✅ **Isolation**: Keeps project dependencies separate from system Python  
✅ **No conflicts**: Different projects can use different package versions  
✅ **Clean**: Easy to delete and recreate if something goes wrong  
✅ **Reproducible**: Others can recreate your exact environment  

**To delete virtual environment:** Just delete the `alzheimer_env` folder

---

## Still Stuck?

1. Check that Python 3.8+ is installed: `python --version` or `python3 --version`
2. Check that pip works: `pip --version`
3. Make sure virtual environment is activated (you should see `(alzheimer_env)` in terminal)
4. Make sure you're in the project folder
5. Verify dataset files exist in the paths you specified
6. Try running one cell at a time instead of "Run All"

---

## Quick Reference Commands

```bash
# Create virtual environment
python -m venv alzheimer_env

# Activate (Windows)
alzheimer_env\Scripts\activate

# Activate (Mac/Linux)
source alzheimer_env/bin/activate

# Install packages
pip install -r requirements.txt

# Start Jupyter
jupyter notebook

# Deactivate when done
deactivate
```

Good luck with your project! 🚀
