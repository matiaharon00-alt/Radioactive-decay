# Radioactive Decay Simulator

An interactive browser simulation covering the four types of radioactive decay, stochastic half-life behaviour, and complete natural decay chains. Built for high-school and introductory university physics.

## How to Open

Open `index.html` in any modern browser. No installation required.

---

## Physics Covered

| Concept | Formula | Description |
|---|---|---|
| Exponential decay law | N(t) = N₀ · e^(−λt) | Number of undecayed nuclei over time |
| Half-life | T½ = ln2 / λ | Time for half the nuclei to decay |
| Decay constant | λ = ln2 / T½ | Probability of decay per unit time |
| Activity | A = λN | Decays per second (Becquerel) |
| Alpha decay | ΔZ = −2, ΔA = −4 | He-4 nucleus emitted |
| Beta-minus decay | ΔZ = +1, ΔA = 0 | n → p + e⁻ + antineutrino |
| Beta-plus decay | ΔZ = −1, ΔA = 0 | p → n + e⁺ + neutrino |
| Gamma decay | ΔZ = 0, ΔA = 0 | Energy emitted as photon, no transmutation |

---

## Three Simulation Modes

### 1. Decay Types
Visualise the nucleus and animate each type of nuclear decay.

- Select decay type: **α**, **β⁻**, **β⁺**, or **γ**
- Choose a real isotope from the dropdown (e.g. Ra-226, C-14, Na-22, Tc-99m)
- Press **☢ Trigger Decay** to watch:
  - The nucleus shake and emit the decay product
  - The daughter nucleus form with updated Z and A
- Press again to decay the daughter (chain effect)
- Shows Q-value (energy released), half-life, and the nuclear equation

**Isotopes included:**
| Mode | Examples |
|---|---|
| α | Ra-226, U-238, Po-210, Am-241, Rn-222 |
| β⁻ | C-14, Cs-137, Sr-90, I-131, H-3 (tritium) |
| β⁺ | Na-22, F-18 (PET scan), C-11, O-15, N-13 |
| γ | Tc-99m (medical imaging), Co-60, Ba-137m, Ir-192, I-125 |

---

### 2. Half-Life Simulator
Stochastic real-time simulation of N₀ atoms decaying independently.

**What you see:**
- **Dot field** (upper): each dot = one atom; blue = undecayed, grey = decayed, orange flash = decay event
- **N(t) graph** (lower): blue line = simulated decay curve; green = theoretical N₀·e^(−λt)
- Vertical dashed lines mark each T½ interval

**Controls:**
- **N₀** slider: 50 – 2000 initial atoms (up to 600 shown as dots)
- **T½** slider: 1 s – 1000 s (log scale)
- **Speed**: ¼× ½× 1× 4×

**What to observe:**
- With small N₀, the curve is noisy (quantum randomness is visible)
- With large N₀, the curve smoothly matches the theoretical exponential
- After each half-life, exactly ~50% of remaining atoms have decayed

**Physics note:** Each atom decays with probability P = 1 − e^(−λ·Δt) per time step. This is the correct quantum mechanical model — not a deterministic formula.

---

### 3. Decay Chain
Step through a complete natural radioactive decay series on a Z vs N chart (similar to a Segrè chart).

**Available chains:**
| Series | Start | End | Steps |
|---|---|---|---|
| Uranium-238 | U-238 | Pb-206 | 14 |
| Uranium-235 | U-235 | Pb-207 | 11 |
| Thorium-232 | Th-232 | Pb-208 | 10 |
| Radium-226 | Ra-226 | Pb-206 | 7 |

**Chart reading:**
- Each box shows isotope symbol, Z, A, decay mode, and half-life
- **α decay** → diagonal arrow (−2 in Z, −4 in A = moves left and down)
- **β⁻ decay** → right arrow (+1 in Z, A unchanged)
- **β⁺ decay** → left arrow (−1 in Z, A unchanged)

**Controls:**
- **⏭ Step** — advance one decay at a time
- **▶ Auto** — auto-advance with adjustable delay (0.3 – 4 s per step)
- Click any box in the panel list to jump to that isotope
- **Arrow Right** key — step forward

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Play/Pause (Half-Life), Auto/Stop (Chain), Trigger Decay (Decay Types) |
| `R` | Reset current mode |
| `1` | Switch to Decay Types |
| `2` | Switch to Half-Life |
| `3` | Switch to Decay Chain |
| `→` | Step forward (Chain mode) |

---

## Physics Notes

### Why does half-life stay constant?
Each nucleus decays independently with a fixed probability per unit time λ. The probability of surviving to time t is e^(−λt). This gives the exponential law — not because nuclei "remember" how long they've existed, but because each moment the probability is the same.

### Quantum tunnelling (α decay)
The α particle exists inside the nucleus but is classically forbidden from escaping (the Coulomb barrier is higher than the particle's energy). Quantum mechanically, it has a small probability of tunnelling through the barrier per unit time — this determines λ and hence T½.

### Beta decay and the neutrino
In β decay, three particles are produced (daughter + lepton + neutrino). The energy is shared randomly between them, producing a continuous electron energy spectrum — this is what led Pauli to predict the neutrino in 1930.

### Activity units
1 Becquerel (Bq) = 1 decay per second. 1 Curie (Ci) = 3.7×10¹⁰ Bq (activity of 1 g of Ra-226).

---

## File Structure

```
radioactive-decay/
├── index.html    ← complete self-contained simulation
└── README.md
```
