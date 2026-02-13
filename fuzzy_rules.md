# Fuzzy Logic Rule Base - Home Energy Efficiency System

## System Overview

- **Type**: Hierarchical Fuzzy Inference System (HFIS)
- **Inference Method**: Mamdani MIN Operator
- **Output**: Room Efficiency Score (0-100%)

---

## Input Variables & Fuzzy Sets

### 1. AC Temperature (16°C - 28°C)

| Fuzzy Set               | Range   | Description                    |
| ----------------------- | ------- | ------------------------------ |
| **Ineff** (Inefficient) | 16-20°C | High energy consumption (cold) |
| **Bal** (Balanced)      | 18-24°C | Moderate consumption           |
| **Eff** (Efficient)     | 22-28°C | Low energy consumption (warm)  |

### 2. Fan Speed (0-5)

| Fuzzy Set          | Range | Description                 |
| ------------------ | ----- | --------------------------- |
| **Low**            | 0-1.5 | Minimal cooling/ventilation |
| **Mod** (Moderate) | 1-3.5 | Normal operation            |
| **High**           | 3-5   | Maximum speed (wasteful)    |

### 3. Plug Power Consumption (0W - 3000W)

| Fuzzy Set        | Range      | Description                |
| ---------------- | ---------- | -------------------------- |
| **Low**          | 0-500W     | Standby/minimal devices    |
| **Act** (Active) | 400-1800W  | Normal device operation    |
| **Heavy**        | 1500-3000W | Multiple devices/high load |

### 4. Lamp Intensity (0% - 100%)

| Fuzzy Set          | Range   | Description        |
| ------------------ | ------- | ------------------ |
| **Dim**            | 0-35%   | Low lighting       |
| **Std** (Standard) | 30-75%  | Normal brightness  |
| **Bright**         | 65-100% | Maximum brightness |

---

## Output Variable

### Room Efficiency Score (0-100%)

| Fuzzy Set     | Range   | Description                 |
| ------------- | ------- | --------------------------- |
| **Poor**      | 0-40%   | Low efficiency (high waste) |
| **Average**   | 30-70%  | Moderate efficiency         |
| **Excellent** | 60-100% | High efficiency (optimized) |

---

## Fuzzy Rule Base

### POOR EFFICIENCY RULES (Output: Poor → 0-40%)

| Rule #     | Condition                                     | Logic     | Interpretation                                       |
| ---------- | --------------------------------------------- | --------- | ---------------------------------------------------- |
| **Rule 1** | AC = Ineff AND Plug = Heavy AND Lamp = Bright | AND (MIN) | Inefficient cooling with heavy load and bright light |
| **Rule 4** | AC = Ineff AND Fan = High                     | AND (MIN) | Inefficient cooling with high-speed fan (wasteful)   |
| **Rule 7** | Plug = Heavy AND Lamp = Bright                | AND (MIN) | Heavy power consumption with maximum brightness      |

**Aggregation**: Poor = MAX(Rule1, Rule4, Rule7)

---

### EXCELLENT EFFICIENCY RULES (Output: Excellent → 60-100%)

| Rule #     | Condition                              | Logic     | Interpretation                                    |
| ---------- | -------------------------------------- | --------- | ------------------------------------------------- |
| **Rule 2** | AC = Eff AND Plug = Low AND Lamp = Dim | AND (MIN) | Efficient cooling with minimal load and low light |
| **Rule 5** | AC = Eff AND Fan = Low AND Plug = Low  | AND (MIN) | Efficient cooling with low fan and low power draw |
| **Rule 8** | AC = Bal AND Plug = Low AND Lamp = Dim | AND (MIN) | Balanced cooling with minimal load and low light  |

**Aggregation**: Excellent = MAX(Rule2, Rule5, Rule8)

---

### AVERAGE EFFICIENCY RULES (Output: Average → 30-70%)

| Rule #      | Condition                                    | Logic     | Interpretation                                     |
| ----------- | -------------------------------------------- | --------- | -------------------------------------------------- |
| **Rule 3a** | Fan = Mod AND Plug = Act AND Lamp = Std      | AND (MIN) | Moderate fan with active load and standard light   |
| **Rule 3b** | Fan = Low AND Plug = Heavy AND Lamp = Bright | AND (MIN) | Low fan speed with heavy load and bright light     |
| **Rule 6**  | AC = Bal AND Fan = Mod AND Plug = Act        | AND (MIN) | Balanced cooling with moderate fan and active load |
| **Rule 9**  | Lamp = Std AND Plug = Act AND Fan = Mod      | AND (MIN) | Standard light with active load and moderate fan   |

**Aggregation**: Average = MAX(Rule3a, Rule3b, Rule6, Rule9)

---

## WHERE is Centroid Applied? A Step-by-Step Breakdown

**IMPORTANT**: Centroid is applied **ONCE at the end, combining ALL 4 inputs**, NOT separately for each input.

### The Process (Using Concrete Example):

**Your Living Room Inputs:**

```
AC Temperature = 24°C
Fan Speed = 2
Plug Power = 800W
Lamp Intensity = 50%
```

---

### Step 1: Fuzzification (Separate for each input)

This converts each crisp input into "how much does it match each fuzzy set":

```
AC Temperature = 24°C:
  ├─ Ineff (16-20°C):   Membership = 0.0  ✗ (doesn't match)
  ├─ Bal (18-24°C):     Membership = 0.5  ✓ (partially matches)
  └─ Eff (22-28°C):     Membership = 0.8  ✓ (strongly matches)

Fan Speed = 2:
  ├─ Low (0-1.5):       Membership = 0.0  ✗
  ├─ Mod (1-3.5):       Membership = 1.0  ✓ (perfect match!)
  └─ High (3-5):        Membership = 0.0  ✗

Plug Power = 800W:
  ├─ Low (0-500W):      Membership = 0.3  ✓ (somewhat matches)
  ├─ Act (400-1800W):   Membership = 1.0  ✓ (perfect match!)
  └─ Heavy (1500-3000): Membership = 0.0  ✗

Lamp Intensity = 50%:
  ├─ Dim (0-35%):       Membership = 0.0  ✗
  ├─ Std (30-75%):      Membership = 1.0  ✓ (perfect match!)
  └─ Bright (65-100%):  Membership = 0.3  ✓ (somewhat matches)
```

**NO centroid here** — just individual memberships.

---

### Step 2: Rule Evaluation (Combine all inputs using AND/MIN)

Each rule combines 2-3 inputs using MIN operator:

```
Rule 1: AC=Ineff AND Plug=Heavy AND Lamp=Bright
  Strength = MIN(0.0, 0.0, 0.3) = 0.0  ✗ (doesn't fire)

Rule 2: AC=Eff AND Plug=Low AND Lamp=Dim
  Strength = MIN(0.8, 0.3, 0.0) = 0.0  ✗ (doesn't fire)

Rule 3a: Fan=Mod AND Plug=Act AND Lamp=Std
  Strength = MIN(1.0, 1.0, 1.0) = 1.0  ✓ STRONG!

Rule 3b: Fan=Low AND Plug=Heavy AND Lamp=Bright
  Strength = MIN(0.0, 0.0, 0.3) = 0.0  ✗ (doesn't fire)

Rule 6: AC=Bal AND Fan=Mod AND Plug=Act
  Strength = MIN(0.5, 1.0, 1.0) = 0.5  ✓ (somewhat strong)

... (other rules evaluated)
```

**NO centroid yet** — just rule strengths.

---

### Step 3: Rule Aggregation (Combine rules by output type using MAX)

Group rules by their output (Poor, Average, Excellent):

```
Poor Efficiency Rules:
  Rule 1 = 0.0
  Rule 4 = 0.0
  Rule 7 = 0.2
  ─────────────────
  Poor Strength = MAX(0.0, 0.0, 0.2) = 0.2

Average Efficiency Rules:
  Rule 3a = 1.0  ← STRONG!
  Rule 3b = 0.0
  Rule 6 = 0.5
  Rule 9 = 0.8
  ─────────────────
  Average Strength = MAX(1.0, 0.0, 0.5, 0.8) = 1.0

Excellent Efficiency Rules:
  Rule 2 = 0.0
  Rule 5 = 0.0
  Rule 8 = 0.0
  ─────────────────
  Excellent Strength = MAX(0.0, 0.0, 0.0) = 0.0
```

**NOW we have 3 numbers:**

- Poor Strength = 0.2
- Average Strength = 1.0
- Excellent Strength = 0.0

**STILL no centroid** — just aggregation.

---

### Step 4: Defuzzification (CENTROID APPLIED HERE!)

**THIS is where centroid combines all the information into a SINGLE crisp score.**

The centroid calculates the "weighted average" of the output scale (0-100%) using the 3 strengths:

```
For each output point (0 to 100), calculate:

  Output = 0%:   Membership = MAX(1.0×0.2, 0.0×1.0, 0.0×0.0) = 0.2
  Output = 10%:  Membership = MAX(1.0×0.2, 0.05×1.0, 0.0×0.0) = 0.2
  Output = 20%:  Membership = MAX(1.0×0.2, 0.1×1.0, 0.0×0.0) = 0.2
  Output = 30%:  Membership = MAX(1.0×0.2, 0.2×1.0, 0.0×0.0) = 0.2
  Output = 40%:  Membership = MAX(1.0×0.2, 0.4×1.0, 0.0×0.0) = 0.4
  Output = 50%:  Membership = MAX(0.5×0.2, 1.0×1.0, 0.0×0.0) = 1.0  ← Peak!
  Output = 60%:  Membership = MAX(0.0×0.2, 1.0×1.0, 0.0×0.0) = 1.0
  Output = 70%:  Membership = MAX(0.0×0.2, 0.4×1.0, 0.0×0.0) = 0.4
  Output = 80%:  Membership = MAX(0.0×0.2, 0.0×1.0, 0.4×0.0) = 0.0
  Output = 100%: Membership = MAX(0.0×0.2, 0.0×1.0, 1.0×0.0) = 0.0

CENTROID Formula:
  Final Score = Σ(output_point × membership) / Σ(membership)
              = (0×0.2 + 10×0.2 + 20×0.2 + 30×0.2 + 40×0.4 + 50×1.0 + 60×1.0 + 70×0.4 + 80×0 + 100×0) /
                (0.2 + 0.2 + 0.2 + 0.2 + 0.4 + 1.0 + 1.0 + 0.4)
              = (0 + 2 + 4 + 6 + 16 + 50 + 60 + 28) / 3.6
              = 166 / 3.6
              = 46.1% ≈ 46% (AVERAGE-to-GOOD efficiency)
```

**Result: Living Room Score = 46%**

---

## Complete Data Flow Diagram

```
INPUTS (4 separate values):
  AC=24°C  Fan=2  Plug=800W  Lamp=50%
     ↓        ↓       ↓          ↓

FUZZIFICATION (Separate):
  AC memberships  Fan memberships  Plug memberships  Lamp memberships
     ↓               ↓                  ↓                  ↓

RULE EVALUATION (Combine with MIN):
  Rule1=0.0  Rule2=0.0  Rule3a=1.0  Rule4=0.0  ... Rule9=0.8
     ↓          ↓           ↓          ↓             ↓

RULE AGGREGATION (Group with MAX):
  Poor Strength = 0.2
  Average Strength = 1.0  ← Dominant
  Excellent Strength = 0.0
     ↓

DEFUZZIFICATION (CENTROID) ← ONLY HERE!
  Combines 3 strengths into fuzzy output shape
  Calculates "center of mass"
     ↓

FINAL CRISP SCORE:
  46% (Room Efficiency)
```

## Inference Process

### Step 1: Fuzzification

Input crisp values are converted to membership degrees (0-1) for each fuzzy set using triangular membership functions.

### Step 2: Rule Evaluation

Each rule's strength is computed using the MIN operator (AND logic):

- **Rule Strength** = MIN(membership₁, membership₂, membership₃, ...)

### Step 3: Rule Aggregation

Rules with the same output are aggregated using MAX operator (OR logic):

- **Output_Poor_Strength** = MAX(Rule1, Rule4, Rule7)
- **Output_Average_Strength** = MAX(Rule3a, Rule3b, Rule6, Rule9)
- **Output_Excellent_Strength** = MAX(Rule2, Rule5, Rule8)

### Step 4: Defuzzification (Converting Fuzzy Output to Final Score)

The final efficiency score is computed using the **Centroid Method** (Center of Area):

```
Score = Σ(i × μ(i)) / Σμ(i)  where i ∈ [0, 100]
```

#### How it Works:

1. **For each point on the output scale** (0 to 100):
   - Calculate the membership degree (μ) at that point
   - This membership is the **maximum overlap** of:
     - Poor efficiency membership × Poor rule strength
     - Average efficiency membership × Average rule strength
     - Excellent efficiency membership × Excellent rule strength

2. **Weighted average calculation**:
   - Numerator: Sum of (each point × its membership degree)
   - Denominator: Sum of all membership degrees
   - Final Score = Numerator / Denominator

#### Example Walkthrough:

- **Poor Rule Strength** = 0.3 (slightly matches poor conditions)
- **Average Rule Strength** = 0.7 (strongly matches average conditions)
- **Excellent Rule Strength** = 0.1 (barely matches excellent conditions)

**At different output points:**

| Output Value | Poor Membership | Average Membership | Excellent Membership | Combined μ                                |
| ------------ | --------------- | ------------------ | -------------------- | ----------------------------------------- |
| **0%**       | 1.0             | 0.0                | 0.0                  | MAX(1.0×0.3, 0.0×0.7, 0.0×0.1) = **0.30** |
| **20%**      | 1.0             | 0.2                | 0.0                  | MAX(1.0×0.3, 0.2×0.7, 0.0×0.1) = **0.30** |
| **50%**      | 0.0             | 1.0                | 0.0                  | MAX(0.0×0.3, 1.0×0.7, 0.0×0.1) = **0.70** |
| **70%**      | 0.0             | 0.4                | 0.4                  | MAX(0.0×0.3, 0.4×0.7, 0.4×0.1) = **0.28** |
| **100%**     | 0.0             | 0.0                | 1.0                  | MAX(0.0×0.3, 0.0×0.7, 1.0×0.1) = **0.10** |

**Centroid Calculation:**

```
Numerator = (0×0.30) + (20×0.30) + (50×0.70) + (70×0.28) + (100×0.10)
          = 0 + 6 + 35 + 19.6 + 10
          = 70.6

Denominator = 0.30 + 0.30 + 0.70 + 0.28 + 0.10
            = 1.68

Final Score = 70.6 / 1.68 = 42.02% ≈ 42% (AVERAGE efficiency)
```

#### Visual Representation:

```
Output Membership:
100% |
     |          ▁▂▃▄▅▄▃▂▁         ▁▂▃▄▅▆▇█▇▆▅▄▃▂▁
 80% |         ▂           ▂     ▂                   ▂
 60% |    ▂▃▄▅▆▇           ▇▆   ▂                     ▂
 40% |▁▂▃▄▅▆▇                 ▆▇▃                       ▂
 20% |▂▃▄▅▆▇                                              ▃▄
  0% |_____________________________________________________
     Poor       Average (Peak at 50%)    Excellent
     (0-40%)    (30-70%)               (60-100%)

     ↑ Center of mass is pulled toward the "Average" region
     because it has the highest strength (0.7)
     Result: ~42% efficiency score
```

#### Why Centroid Method?

✓ **Smooth transition**: Fuzzy output smoothly converts to crisp number
✓ **Weighted by strength**: Higher rule matches = more influence on final score
✓ **Intuitive**: Physically represents "center of gravity" of the fuzzy output
✓ **Continuous**: Small input changes → small output changes (no jumps)

---

## 2-Level Hierarchical System Architecture

Your system has **4 rooms**, so the centroid calculation is applied **TWICE**:

### Level 1: Individual Room Efficiency (Centroid Applied PER ROOM)

Each of your 4 rooms gets its **own centroid calculation**:

```
LIVING ROOM:
  Inputs: AC=24°C, Fan=2, Plug=800W, Lamp=50%
  ↓ (Fuzzification + Rules + Aggregation)
  Rule Strengths: Poor=0.1, Average=0.6, Excellent=0.3
  ↓ (CENTROID CALCULATION)
  Living Room Score = 58%

BEDROOM 1:
  Inputs: AC=22°C, Fan=1, Plug=400W, Lamp=30%
  ↓ (Fuzzification + Rules + Aggregation)
  Rule Strengths: Poor=0.0, Average=0.2, Excellent=0.8
  ↓ (CENTROID CALCULATION)
  Bedroom 1 Score = 78%

BEDROOM 2:
  Inputs: AC=18°C, Fan=4, Plug=2000W, Lamp=90%
  ↓ (Fuzzification + Rules + Aggregation)
  Rule Strengths: Poor=0.7, Average=0.3, Excellent=0.0
  ↓ (CENTROID CALCULATION)
  Bedroom 2 Score = 25%

KITCHEN:
  Inputs: AC=20°C, Fan=3, Plug=1500W, Lamp=80%
  ↓ (Fuzzification + Rules + Aggregation)
  Rule Strengths: Poor=0.4, Average=0.5, Excellent=0.1
  ↓ (CENTROID CALCULATION)
  Kitchen Score = 39%
```

### Level 2: Global Home Efficiency (Simple Average)

Once you have all 4 room scores, the **global efficiency is simply the AVERAGE**:

```
Global Efficiency = (Living Room + Bedroom 1 + Bedroom 2 + Kitchen) / 4
                  = (58 + 78 + 25 + 39) / 4
                  = 200 / 4
                  = 50% (Overall Home Efficiency)
```

**NO centroid calculation is applied at Level 2** — it's just a simple arithmetic average.

### Complete Process Flow:

```
┌─────────────────────────────────────────────────────────────┐
│ LEVEL 1: INDIVIDUAL ROOM ANALYSIS (Centroid per room)      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Room 1 Inputs → Fuzzify → Apply 9 Rules → Aggregate →    │
│                                   ↓ CENTROID METHOD         │
│                              Room 1 Score: 58%              │
│                                                              │
│  Room 2 Inputs → Fuzzify → Apply 9 Rules → Aggregate →    │
│                                   ↓ CENTROID METHOD         │
│                              Room 2 Score: 78%              │
│                                                              │
│  Room 3 Inputs → Fuzzify → Apply 9 Rules → Aggregate →    │
│                                   ↓ CENTROID METHOD         │
│                              Room 3 Score: 25%              │
│                                                              │
│  Room 4 Inputs → Fuzzify → Apply 9 Rules → Aggregate →    │
│                                   ↓ CENTROID METHOD         │
│                              Room 4 Score: 39%              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ LEVEL 2: GLOBAL HOME AGGREGATION (Simple Average)          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Global Score = (58 + 78 + 25 + 39) / 4 = 50%              │
│                                                              │
│  Final Dashboard Display: 50% ← Your home's total           │
│  efficiency percentage                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Summary Statistics

- **Total Input Variables**: 4 (AC, Fan, Plug, Lamp)
- **Total Fuzzy Sets per Variable**: 3 each
- **Total Rules**: 9
  - Poor Rules: 3
  - Average Rules: 4
  - Excellent Rules: 3
- **Inference Method**: Mamdani (MIN-MAX-Centroid)
- **System Architecture**: 2-Level Hierarchical
  - **Level 1**: Individual room calculations (Centroid applied to each room)
  - **Level 2**: Global home efficiency (Simple average of 4 rooms)

---

## Design Notes

✓ **Rule Coverage**: All reasonable combinations of inputs are covered
✓ **Overlapping Sets**: Fuzzy sets overlap to ensure smooth transitions
✓ **Linguistic Clarity**: Rules use intuitive linguistic variables (Low, Medium, High)
✓ **Energy-Focused**: Rules prioritize detecting wasteful behaviors (high consumption + inefficient settings)
