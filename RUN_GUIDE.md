# Step-by-Step Guide to Run Personality Prediction Model

## Prerequisites

### Required Python Packages
Install the following packages using pip:

```bash
pip install pandas numpy scikit-learn plotly pickle5
```

Or install all at once:
```bash
pip install pandas numpy scikit-learn plotly
```

**Note:** `pickle` is part of Python's standard library, so no installation needed.

---

## 🚀 QUICK START: Using Pretrained Models (Recommended)

If you just want to make predictions with the existing trained models:

### Step 1: Install Dependencies
```bash
pip install pandas numpy scikit-learn plotly
```

### Step 2: Open and Run `predict.ipynb`
1. Open Jupyter Notebook or JupyterLab
2. Navigate to the project directory
3. Open `predict.ipynb`
4. Run all cells (Cell → Run All)

### Step 3: Modify the Text
In Cell 3, change the `text` variable to your own text:
```python
text = 'Your text here that you want to analyze for personality traits...'
```

### Step 4: View Results
- The prediction will print as: `[EXT, NEU, AGR, CON, OPN]` where:
  - `1` = High trait
  - `0` = Low trait
- A polar chart visualization will be displayed showing all 5 traits

**That's it!** You're done. The models are already trained and ready to use.

---

## 🔧 FULL TRAINING: Train Models from Scratch

If you want to train your own models or retrain with different data:

### Step 1: Install All Dependencies
```bash
pip install pandas numpy scikit-learn plotly
```

### Step 2: Prepare Data Files
Ensure you have the following files in `data/training/`:
- ✅ `essays.csv` (already present)
- ✅ `mbti_1.csv` (already present)
- ✅ `Emotion_Lexicon.csv` (already present)
- ❓ `typed_comments.csv` (optional - Reddit data, not included in repo)

### Step 3: Run Preprocessing (`preprocessing.ipynb`)

1. **Open `preprocessing.ipynb` in Jupyter**

2. **Run all cells sequentially:**
   - Cell 1: Imports libraries
   - Cell 2: Defines MBTI to Big Five conversion function
   - Cell 3: Defines sentence filtering function
   - Cell 4: Defines essay creation function
   - Cells 5-6: Loads and processes `essays.csv`
   - Cells 7-8: Loads and processes `mbti_1.csv` (Kaggle MBTI data)
   - Cells 9-11: Loads Reddit data (if available - skip if file doesn't exist)
   - Cells 12-13: Loads emotion lexicon
   - Cells 15-16: Creates dataset 1 (essays only) → saves `essays2467.p`
   - Cells 17-18: Creates dataset 2 (essays + Kaggle) → saves `essays11142.p`
   - Cells 19-20: Creates dataset 3 (essays + Kaggle + Reddit) → saves `essays89364.p`

3. **Choose which dataset to use:**
   - Comment/uncomment the appropriate lines in the cells to select your dataset size
   - The preprocessed data will be saved in `data/essays/` directory

**Note:** If you get errors about missing files, you can skip the Reddit data cells (9-11) and just use essays + Kaggle data.

### Step 4A: Train with Bag of Words (`model_bow.ipynb`)

1. **Open `model_bow.ipynb`**

2. **Select your dataset** (Cell 2):
   ```python
   # Uncomment ONE of these:
   essays = pickle.load(open("data/essays/essays2467.p", "rb"))
   # essays = pickle.load(open("data/essays/essays11142.p", "rb"))
   # essays = pickle.load(open("data/essays/essays89364.p", "rb"))
   ```

3. **Run all cells:**
   - This will:
     - Split data into train/test (80/20)
     - Create Bag of Words vectors
     - Train 5 separate classifiers (one per trait) using multiple algorithms
     - Save evaluation results

4. **Save the best models:**
   - After training, manually save the best performing models:
   ```python
   # Example: Save the best SVM model for each trait
   pickle.dump(clf_svm_cEXT, open("data/models/cEXT.p", "wb"))
   pickle.dump(clf_svm_cNEU, open("data/models/cNEU.p", "wb"))
   # ... etc for other traits
   ```

5. **Save vectorizers:**
   ```python
   pickle.dump(bow_vectorizer, open("data/models/vectorizer_31.p", "wb"))
   # You may need different vectorizers for different traits
   ```

### Step 4B: Train with GloVe Embeddings (`model_glove.ipynb`)

**Prerequisites for GloVe:**
1. Download GloVe pretrained vectors:
   - Go to: https://nlp.stanford.edu/projects/glove/
   - Download: `glove.6B.zip` (or `glove.840B.300d.zip` for larger model)
   - Extract the `.txt` file
   - Place it in `data/pretrained/` directory
   - Create the directory if it doesn't exist:
     ```bash
     mkdir data/pretrained
     ```

2. **Open `model_glove.ipynb`**

3. **Update GloVe file path** (Cell 1):
   ```python
   GLOVE_BIG = os.path.join(my_path, "data/pretrained/glove.6B.300d.txt")
   GLOVE_SMALL = os.path.join(my_path, "data/pretrained/glove.6B.50d.txt")
   ```

4. **Select your dataset** (Cell 2)

5. **Run all cells:**
   - This will:
     - Load GloVe vectors
     - Match words from essays with GloVe vectors
     - Create mean embeddings for each essay
     - Train classifiers
     - Save evaluation results

6. **Save the best models** (same as Step 4A)

### Step 5: Make Predictions (`predict.ipynb`)

1. **Open `predict.ipynb`**

2. **Update model paths** if you saved models with different names

3. **Run all cells**

4. **Change the text** in Cell 3 to your desired text

5. **View results** - predictions and visualization

### Step 6: Analyze Results (`analysis_results.ipynb`) [Optional]

1. **Open `analysis_results.ipynb`**

2. **Run all cells**

3. **View comparison** of different:
   - Dataset sizes
   - Feature extraction methods (BoW vs GloVe)
   - Classification algorithms
   - Performance scores

---

## 📋 Detailed Execution Order

### For Quick Prediction (Pretrained Models):
```
1. Install dependencies
2. Run predict.ipynb
3. Done!
```

### For Full Training:
```
1. Install dependencies
2. Run preprocessing.ipynb → Creates preprocessed data
3. Run model_bow.ipynb OR model_glove.ipynb → Trains models
4. Save best models manually
5. Run predict.ipynb → Make predictions
6. (Optional) Run analysis_results.ipynb → Compare results
```

---

## 🐛 Troubleshooting

### Issue: "FileNotFoundError" for data files
**Solution:** Make sure all CSV files are in `data/training/` directory

### Issue: "ModuleNotFoundError"
**Solution:** Install missing packages: `pip install <package_name>`

### Issue: GloVe file not found
**Solution:** 
- Download GloVe from Stanford website
- Place in `data/pretrained/` directory
- Update file paths in `model_glove.ipynb`

### Issue: Reddit data file missing
**Solution:** Skip cells 9-11 in `preprocessing.ipynb` - Reddit data is optional

### Issue: Models not saving
**Solution:** Make sure `data/models/` directory exists, or create it:
```bash
mkdir data/models
```

---

## 📊 Understanding the Output

When you run predictions, you get:
- **Array format:** `[EXT, NEU, AGR, CON, OPN]`
  - `1` = High in that trait
  - `0` = Low in that trait
- **Visualization:** Polar chart showing all 5 traits

**Trait Meanings:**
- **EXT (Extraversion):** Outgoing vs Reserved
- **NEU (Neuroticism):** Sensitive/Nervous vs Secure/Confident
- **AGR (Agreeableness):** Friendly/Compassionate vs Challenging/Detached
- **CON (Conscientiousness):** Efficient/Organized vs Easy-going/Careless
- **OPN (Openness):** Inventive/Curious vs Consistent/Cautious

---

## 💡 Tips

1. **Start with pretrained models** - They're already optimized and ready to use
2. **Use longer text** - More text generally gives better predictions
3. **Try different algorithms** - Compare SVM, Random Forest, etc. in the training notebooks
4. **Check evaluation results** - See which models perform best for each trait

---

## 📝 Notes

- The pretrained models use Bag of Words (BoW) feature extraction
- Models are trained on combined MBTI + Big Five data
- Neuroticism (NEU) has lower accuracy because MBTI doesn't include this trait
- Best results: Openness (OPN) ~80%, Extraversion (EXT) ~77%

---

## 🧪 Testing the Model

### Test Examples Available

I've created test examples to verify the model is working correctly:

1. **`test_examples.py`** - Automated test script with 15 test cases
   - Run: `python test_examples.py`
   - Tests all 5 traits individually and in combination
   - Shows pass/fail for each test

2. **`TEST_EXAMPLES.md`** - Detailed documentation
   - Contains all test texts with expected outputs
   - Explains why each text should predict certain traits
   - Includes instructions for manual testing

### Quick Test Examples

**Test High Extraversion:**
```python
text = "I absolutely love going to parties and meeting new people! There's nothing more exciting than being around a crowd of friends and having great conversations."
# Expected: EXT should be 1 (high)
```

**Test High Neuroticism:**
```python
text = "I worry constantly about everything that could go wrong. I feel anxious and stressed most of the time, and small problems seem overwhelming."
# Expected: NEU should be 1 (high)
```

**Test High Conscientiousness:**
```python
text = "I'm very organized and I plan everything carefully in advance. I make detailed to-do lists and I always follow through on my commitments."
# Expected: CON should be 1 (high)
```

See `TEST_EXAMPLES.md` for complete test suite with all 5 traits.

