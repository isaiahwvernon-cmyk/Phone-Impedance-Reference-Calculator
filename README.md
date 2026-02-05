# Phone-Impedance-Reference-Calculator
Impedance Reference Calculator

**For 25 V / 70 V / 100 V Constant Voltage (Distributed Audio) Systems**

---

## 1. Overview

The **Impedance Reference Calculator** is a single‑file HTML tool designed for audio technicians, installers, and field service staff working with **constant‑voltage speaker systems** (25 V, 70 V, and 100 V).

Its primary purpose is to **translate between watts and impedance** in a way that matches what an **impedance meter actually displays in the field**, and to help technicians quickly sanity‑check speaker line loads without pulling out formulas or guessing.

This tool is especially useful when:
- Measuring a speaker line with an impedance meter (e.g., TOA ZM‑104A)
- Verifying total load before connecting an amplifier
- Explaining meter readings to techs who don’t live in the math every day
- Estimating **per‑speaker tap values** from a known total load

Everything runs **locally in the browser**.  
No internet, no install, no dependencies.

---

## 2. Why This Tool Is Useful in the Field

Many technicians struggle with impedance meters because:
- Meters display **ohms**, but system design is done in **watts**
- Constant‑voltage math is rarely intuitive
- The same line behaves very differently at 25 V vs 70 V vs 100 V
- A reading like *81.7 Ω* doesn’t immediately “mean” anything to most people

This calculator solves that by:
- Showing the **expected impedance reading** for a given wattage
- Showing the **expected wattage** for a measured impedance
- Clearly labeling the **formula being used**
- Explaining what the meter *should* read under ideal conditions
- Providing **per‑speaker tap guidance**, which most meters never explain

In short:  
👉 *It bridges the gap between textbook math and real‑world meters.*

---

## 3. How to Use the Calculator (Technicians)

### Step 1 – Select Mode
- **Watts → Ohms**  
  Use this when you know the **total connected speaker load in watts** and want to know what impedance your meter should read.
- **Ohms → Watts**  
  Use this when you **measured impedance** and want to know the equivalent load in watts.

### Step 2 – Select System Voltage
Choose:
- 25 V
- 70 V (most common)
- 100 V

⚠️ Voltage matters — the same wattage produces very different impedance values.

### Step 3 – Enter Value
- In **Watts → Ohms**, enter **total speaker load (W)**
- In **Ohms → Watts**, enter **measured impedance (Ω)**

### Step 4 – Press CALCULATE
The display shows:
- The calculated result
- The formula used
- An “Expected Reading” explanation written in plain language

### Step 5 – Optional: Speakers Section
If you enter a **speaker quantity**, the calculator will:
- Estimate **per‑speaker tap wattage**
- Suggest the **nearest common transformer tap**

This is guidance only — real speakers vary — but it’s extremely useful for quick checks.

---

## 4. Understanding the Math (Concepts Explained)

### Constant‑Voltage Audio Basics
In distributed audio systems:
- Speakers are tapped in **watts**, not ohms
- The amplifier output voltage is fixed (25 V / 70 V / 100 V)
- Impedance changes automatically based on total load

### Core Formulas Used

**Impedance from Power**
```
Z = V² / P
```
Where:
- Z = impedance (ohms)
- V = system voltage
- P = total power (watts)

**Power from Impedance**
```
P = V² / Z
```

The calculator applies these formulas exactly as meters and amplifiers expect.

---

## 5. Interpreting Meter Readings Correctly

Important assumptions (also shown in the UI):
- No voltage present during measurement
- Speakers connected correctly
- Transformers set correctly
- Small variance is normal due to:
  - Line loss
  - Transformer tolerances
  - Meter accuracy

This tool gives **expected values**, not absolute guarantees — which is exactly how real‑world measurements behave.

---

## 6. File Structure (Developer Overview)

This is a **single‑file application**:
```
impedance_calculator.html
apple-touch-icon.png
```

Everything is embedded:
- HTML structure
- CSS styling
- JavaScript logic

No build system required.

---

## 7. Developer Guide – Where Things Are

### HTML (Structure)
- `.calculator` – main container
- `.display` – primary result readout
- `.toggle-mode` – Watts ↔ Ohms buttons
- `.voltage-select` – voltage buttons
- `.input-wrap` – input, calculate button, speakers block
- `.speaker-block` – per‑speaker helper
- `.sense` – “Expected Reading” explanation

### CSS (Styling)
Located in the `<style>` section:
- Uses **Barlow** font
- TOA‑inspired orange (`#FF8200`) for primary actions
- Neutral styling for secondary information
- Mobile‑first layout with safe‑area handling for iOS

### JavaScript (Logic)
Key variables:
```js
let selectedVoltage = 70;
let mode = 'watts';
let lastTotalWatts = NaN;
```

Key functions:
- `calculate()`  
  Core calculation logic
- `formatValue()`  
  Handles Ω / W formatting
- `nearestTap()`  
  Suggests common transformer taps
- `updatePerSpeakerUI()`  
  Updates per‑speaker display

Event handling:
- Uses `tap()` helper for reliable mobile touch response
- Automatically recalculates on voltage or mode changes

---

## 8. Customization Ideas for Developers

You can easily:
- Add additional voltages
- Change tap lists (for specific speaker models)
- Hide the speaker section unless Calculate is pressed
- Log results for documentation
- Brand it for a specific manufacturer or installer

Because it’s pure HTML/JS, changes are immediate.

---

## 9. Deployment Tips

- Works offline
- Can be emailed, shared, or stored on a phone
- iOS users can **Add to Home Screen**
- Icon support included via `apple-touch-icon.png`

---

## 10. Final Notes

This calculator is not meant to replace system design software.  
It is meant to **empower field technicians**, reduce guesswork, and improve confidence when interpreting impedance readings.

When techs understand *why* the meter shows what it shows, troubleshooting becomes much faster — and mistakes become far less likely.

---

**Made by IV**
