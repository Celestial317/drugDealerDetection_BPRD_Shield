# NarcoLink AI - Drug Slang Detection System
## Created by: Soumya Sourav Das, Sudhanshu Shekhar, and Devyanshi Bansal for Shield1.0 Hackathon organised by CDTI, Jaipur under BPRD, Govt of India

## 🚀 Quick Start Guide

### Prerequisites
```bash
pip install torch transformers nltk
```

### Step 1: Generate Training Data
```bash
python data_loader.py
```
**Output:** Creates `train_data.txt` (5552 samples) and `test_data.txt` (1388 samples)

---

### Step 2: Train the Model
```bash
python train_properties.py
```
**What it does:** Trains word-property and drug-property heads using vector alchemy  
**Output:** Saves model to `model/property_model.pt`  
**Time:** ~2 hours on CPU (20-30 mins/epoch for 3 epochs)

⚠️ **Note:** Training is VERY slow on CPU. For faster results, reduce samples in `data_loader.py` line 27:
```python
num_samples_per_pair=1  # Change from 2 to 1 for 50% fewer samples
```

---

### Step 3: Test Detection
```bash
# Test on a sentence
python detective_vector.py "I need some snow for tonight"

# Expected output:
# ⚠️ Drug slang detected:
#   - 'snow' → Cocaine (transform: 0.XXX, context: 0.XXX)
```

---

## 📁 File Structure

```
CDTI_Shield/
├── Drug_Slang_Data/
│   └── drugNames.json         # 1735 slang terms for 26 drugs
├── data_loader.py             # Generate training/test data
├── train_properties.py        # Train vector alchemy model
├── detective_vector.py        # Detect drug slang in text
├── cleanup_codebase.py        # Remove old files
└── model/
    └── property_model.pt      # Trained model (created after training)
```

---

## 🧪 How It Works

**Vector Alchemy Formula:**
```
V_word - V_word_property + V_drug_property ≈ V_drug
```

1. **Word Property**: Learns innocent semantics (e.g., "snow" = weather)
2. **Drug Property**: Learns criminal intent (e.g., "Cocaine" = drug)
3. **Transform**: Applies formula to detect if word is drug slang in context

---

## 🐛 Troubleshooting

### Training stuck/too slow?
1. **Cancel training:** Press Ctrl+C in terminal
2. **Reduce dataset size:** Edit `data_loader.py` line 107:
   ```python
   all_samples = generate_training_samples(drug_map, num_samples_per_pair=1)
   ```
3. **Re-run:** `python data_loader.py` → `python train_properties.py`

### Model not found error?
- Make sure training completed successfully
- Check if `model/property_model.pt` exists

### No slang detected?
- Model may need more training epochs
- Threshold may be too high (adjust in `detective_vector.py` line 43)

---

## 📊 Dataset Info

- **26 drug types** (Cocaine, Heroin, Marijuana, Methamphetamine, etc.)
- **1735 unique slang terms**
- **~7000 training samples** (with hard negatives)
- **No hardcoded watchlists** - all terms loaded dynamically

---

## 🧹 Cleanup Old Files

```bash
python cleanup_codebase.py
```
Removes obsolete files from previous implementations.

