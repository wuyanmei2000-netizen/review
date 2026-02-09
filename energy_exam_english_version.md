# Energy Engineering Exam Question Bank - Simplified Edition

**Total Questions: 15 | Format: Bullet Points + Brief Explanations | English Version**

---

## Question 1: Concentrated Solar Power (CSP) System

**Complete Question:**
Draw and explain the workflow of a Concentrated Solar Power (CSP) system.

**Answer:**

**System Components and Workflow:**

1. **Parabolic Trough Mirrors**
   - Focus sunlight onto receiver pipes
   - Concentration ratio: 30-100×

2. **Thermal Fluid Circulation**
   - Heat transfer oil or molten salt circulates in pipes
   - Absorbs concentrated solar heat (400-600°C)

3. **Heat Exchanger**
   - Thermal fluid transfers heat to water
   - Generates high-pressure steam

4. **Steam Turbine**
   - High-pressure steam drives turbine rotation
   - Converts thermal energy → mechanical energy

5. **Generator**
   - Turbine drives generator rotation
   - Produces electrical power output

6. **Cooling Tower**
   - Cools used steam
   - Condensed water recirculates

**Energy Conversion Chain:**
```
Electromagnetic radiation → Thermal → Kinetic → Electricity

Overall efficiency ≈ 15% (product of each stage)
```

**Drawing Requirements:**
- Include sun, parabolic trough, pipes, heat exchanger, turbine, generator, cooling tower
- Mark energy/material flow directions with arrows
- Label 15% efficiency and energy conversion chain

---

## Question 2: N-type vs P-type Silicon

**Complete Question:**
Explain the structural differences between N-type and P-type silicon, and draw diagrams.

**Answer:**

**N-type Silicon:**

1. **Dopant Element:** 5-valent atoms (e.g., Phosphorus P)
   - P has 5 valence electrons, Si only needs 4 for covalent bonds

2. **Excess Carrier:** Free electrons (negative charge)
   - Each P atom donates 1 free electron

3. **Called:** Electron Donor
   - Provides mobile electrons

4. **Carrier Concentration:** 10¹⁸ ~ 10¹⁹ /cm³

**P-type Silicon:**

1. **Dopant Element:** 3-valent atoms (e.g., Boron B)
   - B has only 3 valence electrons, lacks 1 for complete bonds

2. **Excess Carrier:** Holes (positive charge)
   - Missing electron positions form "holes"

3. **Hole Movement:** Adjacent electrons jump into holes
   - Equivalent to holes moving in opposite direction

4. **Carrier Concentration:** 10¹⁴ ~ 10¹⁹ /cm³

**Photogeneration Effect:**
- Photon excites electron → generates electron-hole pairs
- P atom loses electron → becomes fixed positive ion P⁺

**Drawing Requirements:**
- Left: P atom at center surrounded by 4 Si atoms, mark extra electron
- Right: B atom at center surrounded by 4 Si atoms, mark hole position
- Label carrier types and concentrations

---

## Question 3: Solar Water Heater Selection

**Complete Question:**
Choose between Premium Model and Standard Model solar water heaters for Hong Kong and Xi'an.

**Given Data:**
- Premium: Ac=3.0m², UL=3.5 W/(m²·°C), τα=0.85
- Standard: Ac=2.5m², UL=5.0 W/(m²·°C), τα=0.78
- Hong Kong: GT=950W/m², Ta=30°C, Tpm=75°C
- Xi'an: GT=600W/m², Ta=15°C, Tpm=65°C

**Answer:**

**Calculation Formula:**
```
Qu = Ac × [GT × τα - UL × (Tpm - Ta)]
η = Qu / (Ac × GT)
```

**Hong Kong Calculations:**

**Premium Model:**
1. Solar absorption: S = 950 × 0.85 = 807.5 W/m²
2. Heat loss: UL(Tpm-Ta) = 3.5 × 45 = 157.5 W/m²
3. Useful heat gain: Qu = 3.0 × (807.5 - 157.5) = **1950 W**
4. Efficiency: η = 1950/(3.0×950) = **68.4%**

**Standard Model:**
1. Solar absorption: S = 950 × 0.78 = 741 W/m²
2. Heat loss: 5.0 × 45 = 225 W/m²
3. Useful heat gain: Qu = 2.5 × (741 - 225) = **1290 W**
4. Efficiency: η = **54.3%**

**Hong Kong Conclusion: Premium 51% higher than Standard** ✓

**Xi'an Calculations:**

**Premium Model:**
1. S = 600 × 0.85 = 510 W/m²
2. Heat loss: 3.5 × 50 = 175 W/m²
3. Qu = 3.0 × (510 - 175) = **1005 W**
4. η = **56%**

**Standard Model:**
1. S = 600 × 0.78 = 468 W/m²
2. Heat loss: 5.0 × 50 = 250 W/m²
3. Qu = 2.5 × (468 - 250) = **545 W**
4. η = **36%**

**Xi'an Conclusion: Premium 84% higher than Standard** ✓

**Final Recommendation:**
- **Both locations: Choose Premium Model**
- Reasons: Higher optical efficiency (0.85 vs 0.78) + Lower heat loss coefficient (3.5 vs 5.0)
- Advantage more significant in low temperature/radiation environment (Xi'an)

---

## Question 4: Hong Kong Home Solar Panel Selection

**Complete Question:**
Hong Kong south-facing balcony 1.5m×1m, comparing two "100W" solar panels.

**Measured Data (at 680 W/m²):**
- Panel A: Isc=5.8A, Voc=21.5V, Imp=5.1A, Vmp=17.2V, 1.0×0.6m, $850
- Panel B: Isc=6.2A, Voc=19.8V, Imp=4.8A, Vmp=15.5V, 1.0×0.55m, $650

**HK Data:** 3.5h sunlight, 100 clear + 265 cloudy days, cloudy days ×0.6, electricity $1.5/kWh

**Answer:**

**1. Fill Factor**
```
FF = (Imp × Vmp) / (Isc × Voc)
```
- Panel A: (5.1×17.2)/(5.8×21.5) = **0.704** ✓ Better quality
- Panel B: (4.8×15.5)/(6.2×19.8) = **0.606**

**2. Actual Power**
```
Pmax = Imp × Vmp
```
- Panel A: 5.1 × 17.2 = **87.7 W** ✓
- Panel B: 4.8 × 15.5 = **74.4 W**

**3. Conversion Efficiency**
```
η = Pmax / (Irradiance × Area) × 100%
```
- Panel A: 87.7/(680×0.6) = **21.5%** ✓
- Panel B: 74.4/(680×0.55) = **19.9%**

**4. Annual Energy Generation**

**Panel A:**
- Clear days: 87.7 × 3.5 × 100 = 30.7 kWh
- Cloudy days: 87.7 × 0.6 × 3.5 × 265 = 48.8 kWh
- **Total: 79.5 kWh/year** ✓

**Panel B:**
- Clear days: 74.4 × 3.5 × 100 = 26.0 kWh
- Cloudy days: 74.4 × 0.6 × 3.5 × 265 = 41.4 kWh
- **Total: 67.4 kWh/year**

**5. Economic Analysis**

| Metric | Panel A | Panel B | Winner |
|--------|---------|---------|--------|
| Annual Savings | $119.3 | $101.1 | A |
| Payback Period | 7.1 years | 6.4 years ✓ | B |
| 10-Year Savings | $1,193 | $1,011 | A |
| Space Efficiency | 146 W/m² | 135 W/m² | A |

**Recommendation:**
- **Short-term (< 7 years):** Panel B (faster payback)
- **Long-term (> 7 years):** Panel A (higher total return)
- **Space-limited:** Panel A (higher power per area)

---

## Question 5: Energy Debate

**Complete Question:**
Debate topic: Can renewable energy replace fossil fuels? Prepare arguments for both sides.

**Answer:**

**PRO Arguments (Can Replace):**

1. **Technology Maturity**
   - Solar and wind technologies are commercialized
   - Energy storage costs dropped 90% (past decade)

2. **Economic Competitiveness**
   - PV/wind costs already lower than fossil fuels (some regions)
   - LCOE has competitive advantage

3. **Environmental Necessity**
   - Zero carbon emissions, combat climate change
   - Reduce air pollution-related diseases

4. **Energy Security**
   - Local renewable resources, reduce import dependence
   - Distributed generation improves system resilience

**CON Arguments (Difficult to Fully Replace):**

1. **Intermittency Issue**
   - Weather-dependent, requires massive storage
   - Cross-seasonal storage extremely expensive

2. **Infrastructure Requirements**
   - Massive grid upgrades needed (huge investment)
   - Large land area occupation

3. **Application Limitations**
   - Low energy density, difficult for aviation/heavy industry
   - Battery weight limits certain applications

4. **Transition Challenges**
   - Full transition takes decades
   - Employment and economic structure adjustment impacts

**Debate Preparation Tips:**
- Prepare specific data (e.g., Denmark 70% renewable)
- Prepare rebuttals to opponent's questions
- Acknowledge both sides have valid points

---

## Question 6: Wind Energy Formula

**Complete Question:**
Derive the wind power density formula and explain the relationship between wind energy and wind speed.

**Answer:**

**Derivation Steps:**

**Step 1: Mass Flow Rate**
```
ṁ = ρ × A × v
```
- ρ = air density ≈ 1.225 kg/m³ (sea level)
- A = cross-sectional area (m²)
- v = wind speed (m/s)
- **Physical meaning:** Air mass passing through area A per second

**Step 2: Kinetic Energy Power**
```
Kinetic Energy = (1/2) × m × v²
Power = Energy per unit time
P = (1/2) × ṁ × v²
  = (1/2) × (ρ × A × v) × v²
  = (1/2) × ρ × A × v³
```

**Step 3: Wind Power Density**
```
Power per unit area = P / A = (1/2) × ρ × v³
```
- Unit: W/m² (watts per square meter)

**Key Conclusion: Power ∝ v³** ⚠️

**Practical Significance:**
- Wind speed doubles → Power increases 8× (2³ = 8)
- Example: 5 m/s → 10 m/s, power ×8
- **This is why high wind speed locations are so important!**

---

## Question 7: Wind Turbine Actual Power

**Complete Question:**
Lamma Island: wind speed 6.5 m/s, air density 1.2 kg/m³, 50m diameter turbine (η=0.45), rated capacity 800kW.
Calculate actual output and explain why it's lower than rated capacity.

**Answer:**

**Calculation Steps:**

**1. Swept Area**
```
A = π × r² = π × 25² = 1,963.5 m²
```

**2. Theoretical Wind Power**
```
P = (1/2) × ρ × A × v³
  = (1/2) × 1.2 × 1963.5 × 6.5³
  = 0.6 × 1963.5 × 274.625
  ≈ 323.4 kW
```

**3. Betz Limit (Theoretical Maximum)**
```
Pmax = 0.593 × 323.4 = 191.8 kW
```
- Betz's Law: Maximum 59.3% of wind energy can be extracted

**4. Actual Output**
```
Pactual = η × Ptheoretical
        = 0.45 × 323.4
        = 145.5 kW
```

**Why Much Lower Than 800kW Rated Capacity?**

1. **Rated Capacity Based on High Wind Speed**
   - Usually based on 12-15 m/s wind speed
   - Current speed only 6.5 m/s

2. **v³ Relationship Impact**
   - If rated wind speed is 13 m/s
   - (13/6.5)³ = 8× difference
   - 145.5 × 8 ≈ 1,164 kW (close to rated)

3. **Normal Capacity Factor**
   - 145.5/800 = 18.2%
   - Typical wind farms: 25-40%
   - **This is normal, not a malfunction!**

**Conclusion:** Rated capacity ≠ average output; wind speed variation is key

---

## Question 8: I-V Characteristic Curve

**Complete Question:**
Draw solar cell I-V curve, mark Isc, Voc, MPP, explain fill factor and load resistance effects.

**Answer:**

**Key Parameters:**

**1. Short Circuit Current Isc**
- Definition: Current when V=0
- Depends on: Light intensity and cell area
- Location: Upper left corner of curve (0, Isc)

**2. Open Circuit Voltage Voc**
- Definition: Voltage when I=0
- Depends on: Material bandgap
- Location: Lower right corner (Voc, 0)

**3. Maximum Power Point (MPP)**
- Coordinates: (Vmp, Imp)
- Power: Pmax = Imp × Vmp
- Location: "Knee" of the curve

**4. Fill Factor**
```
FF = (Imp × Vmp) / (Isc × Voc)
   = Pmax / (Isc × Voc)
```
- Geometric meaning: Maximum power rectangle / Ideal rectangle
- Good quality cell: FF = 0.7-0.8
- Poor quality: FF < 0.6

**Load Resistance Effects:**

- **R small (near short circuit):** 
  - Operating point → (0, Isc)
  - High current, low voltage
  - P = I × V is small

- **R large (near open circuit):**
  - Operating point → (Voc, 0)
  - High voltage, low current
  - P = I × V is small

- **R optimal:**
  - Operating point = MPP
  - P = Pmax (maximum)
  - **Practical application: MPPT technology dynamically adjusts**

**Drawing Requirements:**
- Draw curve from (0,Isc) to (Voc,0)
- Mark MPP point and rectangle area
- Label FF definition

---

## Question 9: Solar Cell Physical Design

**Complete Question:**
Explain N-Si/P-Si layer thickness design and grid electrode trade-offs.

**Answer:**

**Layer Thickness Design:**

**N-type Silicon Layer (Top): < 1 μm**
- **Reason 1:** Allow light to penetrate to P-N junction
  - Avoid surface recombination losses
- **Reason 2:** Reduce light absorption loss
  - N-layer is not the main absorption layer

**P-type Silicon Layer (Bottom): 100-500 μm**
- **Reason 1:** Provide sufficient absorption depth
  - Generate more electron-hole pairs
- **Reason 2:** Mechanical support
  - Ensure cell strength

**Grid Electrode Design Trade-offs:**

**Thin Wire Design:**
- ✓ Advantage: Small shading area, more light absorption
- ✗ Disadvantage: High resistance, transmission loss (I²R loss)

**Thick Wire Design:**
- ✓ Advantage: Low resistance, high transmission efficiency
- ✗ Disadvantage: Large shading area, less light absorption

**Optimal Design (Modern Approach):**
1. **Fine Finger Lines**
   - Densely distributed (few mm spacing)
   - Short-distance current collection
   
2. **Thick Busbar**
   - 2-5 thick lines
   - Long-distance transmission of high current
   
3. **Bulb-shaped Collection Points**
   - Reduce contact resistance
   - Optimize current collection

**Conclusion:** Computer optimization balances shading and resistance

---

## Question 10: Why Not Metals and Insulators?

**Complete Question:**
Explain material selection from bandgap theory, discuss visible light energy and material bandgap matching.

**Answer:**

**Visible Light Photon Energy:**
- Wavelength: 400-700 nm
- Energy: 1.6-3.2 eV
- Solar spectrum peak: ~1.5 eV

**Three Material Comparison:**

**1. Metal - ✗ Not Usable**
- **Bandgap:** None (conduction and valence bands overlap)
- **Problem:**
  - Reflects 70-95% of light
  - Absorbs 5-30% → all converts to heat
  - Cannot generate electron-hole pair separation
- **Conclusion:** Cannot convert light to electricity

**2. Insulator - ✗ Not Usable**
- **Bandgap:** Too large (> 5-10 eV)
- **Problem:**
  - Visible light energy insufficient to excite electrons
  - Photons either transmit or convert to heat
  - Cannot generate current
- **Conclusion:** Photon energy insufficient

**3. Semiconductor - ✓ Best Choice**
- **Bandgap:** Moderate (Silicon Eg = 1.1 eV)
- **Advantages:**
  - Matches visible light energy range
  - Efficiently excites electron-hole pairs
  - P-N junction provides built-in field to separate charges
- **Conclusion:** Perfect match

**Key Principle:**
```
Photon energy ≥ Bandgap → Can absorb and generate current
Photon energy < Bandgap → Transmits, cannot utilize
```

**Why Silicon Bandgap 1.1eV is Optimal:**
- Too small (<0.5eV): Severe thermal excitation, high dark current
- Too large (>2.0eV): Narrow absorption spectrum, high losses
- 1.1eV: Best compromise, absorbs most visible light

---

## Question 11: Wind Energy Capture Theory

**Complete Question:**
Explain upstream/downstream wind speed relationship, why v₂=(v₁+v₃)/2 and v₃<v₁.

**Answer:**

**Wind Speed Distribution:**

**Upstream:**
- Wind speed: v₁
- State: Free flow, unaffected by turbine

**At Turbine Disk:**
- Wind speed: v₂ = (v₁ + v₃) / 2
- Reason: Derived from momentum conservation
- Assumption: Turbine disk as infinitely thin actuator disk

**Downstream:**
- Wind speed: v₃ < v₁ (must hold)
- Reason: See below

**Why v₃ < v₁? (Energy Conservation)**

1. **Turbine Extracted Energy**
   - Wind kinetic energy ∝ v²
   - If energy extracted → downstream kinetic energy decreases
   - Therefore v₃ must be less than v₁

2. **What if v₃ = v₁?**
   - Means no energy extracted
   - Turbine does no work
   - Contradiction!

3. **v₃ Also Cannot Be 0**
   - Otherwise airflow blocked
   - Subsequent air cannot pass through
   - Physically impossible

**Betz's Law:**
- Optimal case: v₃ = v₁/3
- Then: v₂ = (v₁ + v₁/3)/2 = (2/3)v₁
- Maximum extraction efficiency: 59.3%
- **Actual turbines: 40-50%**

**Practical Significance:**
- Wind farm layout: Consider wake effects
- Turbine spacing: 5-10× blade diameter
- Avoid front row affecting rear row generation

---

## Question 12: 10-Year Economic Analysis

**Complete Question:**
10-year economic comparison of Panel A and Panel B.

**Answer:**

**Performance Comparison Summary:**

| Metric | Panel A | Panel B | Winner |
|--------|---------|---------|--------|
| **Technical Metrics** |
| Fill Factor | 0.704 | 0.606 | A ✓ |
| Actual Power | 87.7W | 74.4W | A ✓ |
| Conversion Eff | 21.5% | 19.9% | A ✓ |
| Space Efficiency | 146 W/m² | 135 W/m² | A ✓ |
| **Economic Metrics** |
| Initial Cost | $850 | $650 | B ✓ |
| Annual Generation | 79.5 kWh | 67.4 kWh | A ✓ |
| Annual Savings | $119.3 | $101.1 | A ✓ |
| Payback Period | 7.1 years | 6.4 years | B ✓ |
| **10-Year Analysis** |
| Total Generation | 795 kWh | 674 kWh | A ✓ |
| Total Savings | $1,193 | $1,011 | A ✓ |
| Extra Generation | +121 kWh | - | A ✓ |
| Extra Savings | +$182 | - | A ✓ |

**Recommendation Decision Matrix:**

**Choose Panel B if:**
- ✓ Budget constrained (save $200 initial)
- ✓ Short-term investment (< 7 years)
- ✓ Seeking fast payback

**Choose Panel A if:**
- ✓ Long-term investment (> 7 years)
- ✓ Pursuing total return
- ✓ Space-limited (small balcony)
- ✓ Value quality and stability

**Overall Recommendation:**
- Most cases: Panel A
- Though 8 months slower payback, earns $182 more in 10 years
- Better quality, more stable performance

---

## Question 13: Solar Cell Working Principle ⭐ Pre-Class Test Focus

**Complete Question:**
Describe in your own words how solar cells convert light energy to electrical energy.

**Answer:**

**Five-Step Working Process:**

**Step 1: Light Absorption**
- Photons hit silicon surface
- Photons with sufficient energy absorbed (E ≥ Eg)
- Some light reflected (need anti-reflection coating)

**Step 2: Electron-Hole Pair Generation**
- Photon energy excites valence band electron → jumps to conduction band
- Leaves "hole" in valence band (equivalent to positive charge)
- Generates a pair of mobile carriers

**Step 3: Charge Separation ⭐ Key Step**
- **P-N Junction Role:**
  - Forms built-in electric field (N→P direction)
  - Field separates electrons and holes
- **Separation Process:**
  - Electrons pushed toward N-type region (negative pole)
  - Holes pushed toward P-type region (positive pole)
- **Prevents Recombination:** Field prevents electron-hole recombination

**Step 4: Current Generation**
- N-type region accumulates electrons, P-type accumulates holes
- Forms potential difference (voltage)
- Connect external circuit → electrons flow
- Current direction: N region → Load → P region
- Load does work (light bulbs, charging, etc.)

**Step 5: Continuous Cycle**
- Sunlight continues → continuously generates electron-hole pairs
- P-N junction continuously separates → maintains current
- Light stops → current stops

**Analogy: "Light-Powered Water Pump"**
- Photons = Driving energy
- Electrons = Pumped water
- P-N junction field = One-way valve (allows only one direction)
- External circuit = Water wheel (does work)
- As long as "sunlight drives," system works continuously

**Key Elements Summary:**
1. Semiconductor material (moderate bandgap, absorbs visible light)
2. P-N junction (provides built-in field, separates charges) ← Core!
3. External circuit (allows electrons to flow and do work)

---

## Question 14: Third-Gen Cells Breaking S-Q Limit ⭐ Pre-Class Test Focus

**Complete Question:**
Explain why third-generation solar cells can break the 33.7% S-Q limit.

**Answer:**

**Part I: Fundamental Problem of S-Q Limit**

**Single Junction = One Fixed Bandgap (e.g., Silicon Eg=1.1eV)**

**Three Unavoidable Losses:**

1. **Transmission Loss (E < Eg)**
   - Red light, infrared energy insufficient
   - Cannot excite electrons
   - Direct transmission → **~20% energy loss**

2. **Ideal Absorption (E ≈ Eg)**
   - Photon energy ≈ bandgap
   - Efficient conversion
   - But very few photons in solar spectrum at this range

3. **Thermalization Loss (E > Eg)**
   - Blue, violet light energy too high
   - Excess energy (E-Eg) → heat
   - Example: 3.0eV photon wastes 1.9eV → **~30% energy loss**

**Result:** Single junction maximum only 33.7%

---

**Part II: Third-Gen Cell Breakthrough Strategies**

**Core Method: Multi-Junction (Tandem) Cells**

**Design Principle: Multiple Bandgaps, Layered Spectrum Absorption**

```
Sunlight (Full Spectrum)
    ↓
┌──────────────┐
│ Top Layer    │ Eg₁ = 1.9 eV (GaInP)
│ Absorbs:     │ Blue/violet light
│ Blue/Violet  │ → Reduces thermalization
└──────────────┘
    ↓ (Remaining photons)
┌──────────────┐
│ Middle Layer │ Eg₂ = 1.4 eV (GaAs)
│ Absorbs:     │ Green/yellow light
│ Green/Yellow │ → Matches mid-energy photons
└──────────────┘
    ↓ (Remaining photons)
┌──────────────┐
│ Bottom Layer │ Eg₃ = 0.7 eV (Ge)
│ Absorbs:     │ Red/IR light
│ Red/Infrared │ → Reduces transmission loss
└──────────────┘
```

**Why Can It Break S-Q Limit?**

1. **Reduces Thermalization Loss**
   - High-energy photons absorbed by high-bandgap material
   - Photon energy ≈ that layer's bandgap
   - Less excess energy → less heat loss

2. **Reduces Transmission Loss**
   - Low-energy photons absorbed by bottom layer
   - Photons that would transmit in single junction now utilized
   - Almost no photons "escape"

3. **Covers Broader Spectrum**
   - Each layer handles one spectrum segment
   - Overall covers UV to near-IR
   - Spectrum utilization dramatically improved

**Analogy: "Multi-Layer Fishing Nets"**
- Top large mesh → catches big fish (high-energy photons)
- Middle medium mesh → catches medium fish (mid-energy photons)
- Bottom small mesh → catches small fish (low-energy photons)
- **Not a single one escapes!**

---

**Part III: Efficiency Improvement Data**

| Cell Type | Theoretical Limit | Actual Best |
|-----------|-------------------|-------------|
| Single Junction | 33.7% | ~26% |
| Double Junction | ~42% | ~32% |
| Triple Junction | ~49% | ~39% |
| Quad Junction | ~53% | ~46% |
| Infinite Junctions | ~86% | - |

**Key Breakthrough:** Each additional junction adds 5-10% efficiency

---

**Part IV: Other Third-Gen Technologies**

1. **Quantum Dot Cells**
   - Creates "intermediate band" levels
   - Low-energy photons two-step absorption
   - Theoretical efficiency: 63%

2. **Hot Carrier Cells**
   - Quickly collect "hot electrons"
   - Avoid energy loss to heat
   - Theoretical efficiency: 66%

3. **Photon Conversion**
   - Up-conversion: Multiple low → one high energy
   - Down-conversion: One high → multiple medium energy
   - Optimizes photon energy distribution

---

**Part V: Root Cause Summary**

**Single Junction Limitation:**
- ❌ Only one bandgap
- ❌ Cannot optimize all photon energies (high energy wastes or low energy not absorbed)
- ❌ Large thermalization + transmission losses

**Multi-Junction Breakthrough:**
- ✓ Multiple bandgaps, each optimized
- ✓ Each layer optimizes its own spectrum segment
- ✓ Minimizes thermalization and transmission losses

**Analogy:**
- Single junction = One key for all locks (many locks won't open)
- Multi-junction = Dedicated key for each lock (almost all open)

---

**Part VI: Practical Applications**

**Current Applications:**
- Satellite solar panels (cost not an issue)
- Concentrator PV (CPV) (uses lenses to concentrate light, reduces cell area)

**Future Trends:**
- Perovskite/silicon tandem (lower cost)
- Lab record 33%, theoretical up to 43%
- Promising for large-scale commercialization

**Challenges:**
- High manufacturing cost (multi-layer materials)
- Material lattice matching required
- Current matching technology demanding

---

## Important Formulas Quick Reference

### Solar Water Heater
```
Qu = Ac × [GT × τα - UL × (Tpm - Ta)]
η = Qu / (Ac × GT)
```

### Solar PV
```
FF = (Imp × Vmp) / (Isc × Voc)
η = Pmax / (Irradiance × Area) × 100%
Pmax = Imp × Vmp
```

### Wind Energy (Remember v³ relationship)
```
P = (1/2) × ρ × A × v³  ← Power ∝ v³!
Wind power density = (1/2) × ρ × v³
Betz limit = 0.593 × P
v₂ = (v₁ + v₃) / 2
```

### Bandgap Theory
```
Visible light: 1.6-3.2 eV
Silicon bandgap: 1.1 eV
S-Q limit: 33.7% (single junction)
```

---

## Exam Answering Tips

### Calculation Questions
1. **List known values** (with units)
2. **Write formula**
3. **Calculate step-by-step** (keep intermediate values)
4. **Check units**
5. **State conclusion**

### Explanation Questions
1. **Define concepts**
2. **Point-by-point explanation** (2-5 points)
3. **Use examples** (if appropriate)
4. **Draw diagrams** (if needed)
5. **Summarize**

### Drawing Questions
1. **Clear labels**
2. **Correct arrow directions**
3. **Mark all key parameters**
4. **Make diagram large enough**

### Comparison Questions
1. **Use tables** (clear comparison)
2. **Pros and cons side-by-side**
3. **Give clear recommendation**

---

## Pre-Exam Must-Know Checklist

### 5 Key Diagrams ✓
- [ ] CSP system flow
- [ ] N/P-type silicon structure
- [ ] I-V characteristic curve
- [ ] Solar cell working principle (5 steps)
- [ ] Triple-junction cell structure

### 5 Key Formulas ✓
- [ ] Fill Factor = (Imp×Vmp)/(Isc×Voc)
- [ ] Wind power P ∝ v³
- [ ] Qu = Ac[GTτα - UL(Tpm-Ta)]
- [ ] Betz limit = 0.593
- [ ] Efficiency η = Pmax/(Irr×Area)

### 5 Key Concepts ✓
- [ ] P-N junction role (built-in field separates charges)
- [ ] Why S-Q limit is 33.7%
- [ ] Why not use metals/insulators
- [ ] How multi-junction breaks S-Q limit
- [ ] v³ relationship practical significance

---

**Pre-Exam Advice:**
- Questions 13 & 14 are pre-class test questions, **must be able to explain in your own words**
- Remember physical meaning of formulas, don't just memorize
- For calculations, show steps even if calculation is wrong, partial credit given
- Drawings should be large and clear

**Good Luck on Your Exam! 💪**
