# Test Examples for Personality Prediction Model

This document contains example texts with expected outputs to test all 5 personality traits.

**Format:** `[EXT, NEU, AGR, CON, OPN]` where:
- `1` = High trait
- `0` = Low trait

---

## Test Case 1: High Extraversion (EXT=1)

**Text:**
```
I absolutely love going to parties and meeting new people! 
There's nothing more exciting than being around a crowd of friends and 
having great conversations. I feel energized when I'm socializing and 
I'm always the first one to suggest group activities. Meeting strangers 
is thrilling for me and I make friends easily wherever I go.
```

**Expected Output:** `[1, ?, ?, ?, ?]` (EXT should be 1)

**Why:** Contains words like "love parties", "meeting new people", "energized", "socializing", "group activities" - all indicators of extraversion.

---

## Test Case 2: Low Extraversion (EXT=0)

**Text:**
```
I prefer spending time alone with my thoughts. Large gatherings 
drain my energy and I need quiet time to recharge. I enjoy deep one-on-one 
conversations much more than parties. Social events can be overwhelming for me, 
and I often need to step away to find peace and solitude.
```

**Expected Output:** `[0, ?, ?, ?, ?]` (EXT should be 0)

**Why:** Contains words like "alone", "drain my energy", "quiet time", "overwhelming", "solitude" - all indicators of introversion.

---

## Test Case 3: High Neuroticism (NEU=1)

**Text:**
```
I worry constantly about everything that could go wrong. 
I feel anxious and stressed most of the time, and small problems seem 
overwhelming. I'm always nervous about making mistakes and I can't stop 
thinking about worst-case scenarios. My emotions are intense and I often 
feel overwhelmed by stress and anxiety.
```

**Expected Output:** `[?, 1, ?, ?, ?]` (NEU should be 1)

**Why:** Contains words like "worry constantly", "anxious", "stressed", "nervous", "overwhelmed", "anxiety" - all indicators of high neuroticism.

---

## Test Case 4: Low Neuroticism (NEU=0)

**Text:**
```
I stay calm and composed even in difficult situations. 
Stress doesn't really bother me and I handle pressure well. I'm confident 
in my abilities and I don't worry about things I can't control. I maintain 
emotional stability and rarely get overwhelmed by my feelings.
```

**Expected Output:** `[?, 0, ?, ?, ?]` (NEU should be 0)

**Why:** Contains words like "calm", "composed", "confident", "don't worry", "stability" - all indicators of low neuroticism (emotional stability).

---

## Test Case 5: High Agreeableness (AGR=1)

**Text:**
```
I always try to help others and be kind to everyone I meet. 
I believe in cooperation and working together harmoniously. I avoid conflict 
and prefer to find peaceful solutions. I'm compassionate and care deeply 
about other people's feelings. I trust others and believe most people are 
good at heart.
```

**Expected Output:** `[?, ?, 1, ?, ?]` (AGR should be 1)

**Why:** Contains words like "help others", "kind", "cooperation", "harmoniously", "avoid conflict", "compassionate", "trust" - all indicators of high agreeableness.

---

## Test Case 6: Low Agreeableness (AGR=0)

**Text:**
```
I'm competitive and I don't mind challenging others when I 
disagree. I speak my mind directly and I'm not afraid of conflict. 
I'm skeptical of people's motives and I prefer to be independent rather 
than cooperative. I value honesty over harmony and I'll argue my point 
when I think I'm right.
```

**Expected Output:** `[?, ?, 0, ?, ?]` (AGR should be 0)

**Why:** Contains words like "competitive", "challenging", "conflict", "skeptical", "independent", "argue" - all indicators of low agreeableness.

---

## Test Case 7: High Conscientiousness (CON=1)

**Text:**
```
I'm very organized and I plan everything carefully in advance. 
I make detailed to-do lists and I always follow through on my commitments. 
I'm disciplined and I work systematically to achieve my goals. I pay 
attention to details and I'm always prepared. I value order and structure 
in my life.
```

**Expected Output:** `[?, ?, ?, 1, ?]` (CON should be 1)

**Why:** Contains words like "organized", "plan carefully", "to-do lists", "follow through", "disciplined", "systematically", "details", "prepared", "order", "structure" - all indicators of high conscientiousness.

---

## Test Case 8: Low Conscientiousness (CON=0)

**Text:**
```
I prefer to go with the flow and I don't like strict schedules. 
I'm flexible and spontaneous, and I often make decisions on the fly. 
I don't worry too much about details and I'm comfortable with a bit of 
chaos. I'm easy-going and I don't stress about being perfectly organized.
```

**Expected Output:** `[?, ?, ?, 0, ?]` (CON should be 0)

**Why:** Contains words like "go with the flow", "flexible", "spontaneous", "on the fly", "comfortable with chaos", "easy-going" - all indicators of low conscientiousness.

---

## Test Case 9: High Openness (OPN=1)

**Text:**
```
I love exploring new ideas and I'm always curious about 
different perspectives. I enjoy creative activities and I'm fascinated 
by art, music, and abstract concepts. I'm open to trying new experiences 
and I appreciate innovation and imagination. I think outside the box and 
I'm drawn to unconventional ideas.
```

**Expected Output:** `[?, ?, ?, ?, 1]` (OPN should be 1)

**Why:** Contains words like "exploring new ideas", "curious", "creative", "art", "abstract concepts", "new experiences", "innovation", "imagination", "unconventional" - all indicators of high openness.

---

## Test Case 10: Low Openness (OPN=0)

**Text:**
```
I prefer practical and traditional approaches that have been 
proven to work. I like routine and I'm comfortable with familiar things. 
I focus on concrete facts rather than abstract ideas. I'm cautious about 
new experiences and I prefer sticking to what I know works well.
```

**Expected Output:** `[?, ?, ?, ?, 0]` (OPN should be 0)

**Why:** Contains words like "practical", "traditional", "proven", "routine", "familiar", "concrete facts", "cautious", "sticking to what I know" - all indicators of low openness.

---

## Combined Test Cases

### Test Case 11: High Extraversion + High Openness

**Text:**
```
I'm always excited to meet new people and explore creative 
projects together! I love going to art galleries, trying new restaurants, 
and having deep conversations about innovative ideas. I'm energized by 
social interactions and I'm constantly seeking new experiences and 
adventures with friends.
```

**Expected Output:** `[1, ?, ?, ?, 1]` (EXT=1, OPN=1)

---

### Test Case 12: High Conscientiousness + Low Neuroticism

**Text:**
```
I'm very organized and I plan my work carefully. I stay calm 
under pressure and I handle deadlines systematically. I'm disciplined 
about my schedule and I don't let stress affect my performance. I'm 
confident in my ability to complete tasks efficiently and I maintain 
order in all aspects of my life.
```

**Expected Output:** `[?, 0, ?, 1, ?]` (NEU=0, CON=1)

---

### Test Case 13: High Agreeableness + Low Extraversion

**Text:**
```
I prefer quiet one-on-one conversations where I can really 
connect with someone. I'm very compassionate and I always try to help 
others, but I do it in a more private setting. I avoid large groups but 
I deeply care about the people close to me. I'm kind and cooperative, 
just in a more reserved way.
```

**Expected Output:** `[0, ?, 1, ?, ?]` (EXT=0, AGR=1)

---

## How to Use These Tests

### Option 1: Run the Test Script
```bash
python test_examples.py
```

This will automatically test all examples and show which predictions match expected outputs.

### Option 2: Test Manually in Jupyter Notebook

1. Open `predict.ipynb`
2. Replace the text in Cell 3 with one of the test texts above
3. Run the cells and compare the output with the expected result

### Option 3: Test Individual Traits

Copy any test case text into the prediction function and check if the specific trait matches the expected value.

---

## Important Notes

1. **Model Accuracy:** The model has ~70-80% accuracy, so some predictions may not match exactly. This is normal for ML models.

2. **Context Matters:** The model was trained on specific types of text (essays, forum posts), so it may work better on similar text styles.

3. **Sentence Filtering:** The model filters out sentences without emotional words, so very neutral/technical text may not work well.

4. **Neuroticism Limitation:** NEU has lower accuracy (~62%) because MBTI data doesn't include this trait, so the model had less training data for it.

5. **Multiple Traits:** When testing combined traits, focus on the specific traits mentioned in the test case, as other traits may vary.

---

## Expected Model Performance

Based on the README, the model achieves:
- **EXT (Extraversion):** ~77% accuracy
- **NEU (Neuroticism):** ~62% accuracy (lower due to limited training data)
- **AGR (Agreeableness):** ~76% accuracy
- **CON (Conscientiousness):** ~70% accuracy
- **OPN (Openness):** ~80% accuracy (best performing)

So expect about 7-8 out of 10 predictions to be correct for most traits.

