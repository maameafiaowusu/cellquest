# 🧬 CellQuest — Interactive VR Bio-Lab Simulation

**CellQuest** is an interactive, browser-based educational game designed to teach **Cell Structure, Cell Function, Cell Membranes, and Membrane Transport** through hands-on assembly rather than traditional multiple-choice quizzes. Players watch a mission briefing video, inspect components using 3D flip-cards, and drag-and-drop (or tap-to-place) organelles, membrane structures, and molecules into glowing bio-lab chambers.

---

## 🎮 Key Features

* **🎬 Introductory Briefing Video:** Launches immediately upon opening the site (`intro.mp4`), complete with an audio toggle and a **Tap to Continue** transition into the game lobby.
* **🃏 3D Flip-Card Component Deck:** Tapping any component card flips it backward in place to reveal its biological role and function without needing to scroll.
* **🖱️ Drag-and-Drop + Mobile Tap Support:** Works seamlessly on both desktop computers (drag and drop) and smartphones/tablets (tap card to flip/select, then tap the target slot).
* **❤️ 3-Lives Risk & Reward System:** Each level gives players 3 lives (`❤️❤️❤️`). Misplacing a component shakes the chamber, deducts **1 Life** and **25 Bio-Energy**, and triggers a level restart if all 3 lives are lost.

---

## 🧪 The 6 Interactive Bio-Chambers

1. **Level 1: Build the Animal Cell** — Place the *Nucleus*, *Mitochondrion*, *Rough ER*, *Golgi Apparatus*, and *Lysosome*.
2. **Level 2: Build the Plant Cell** — Assemble the *Cell Wall*, *Chloroplast*, *Central Vacuole*, and *Ribosomes*.
3. **Level 3: Assemble the Plasma Membrane** — Construct the membrane barrier using the *Phospholipid Bilayer*, *Cholesterol*, *Channel Protein*, and *Aquaporin*.
4. **Level 4: Sort Membrane Transport** — Route *Oxygen ($O_2$)*, *Glucose*, *Water ($H_2O$)*, and *Sodium Ions ($Na^+$)* into their matching transport lanes (*Simple Diffusion*, *Facilitated Diffusion*, *Osmosis*, and *Active Transport*).
5. **Level 5: Osmosis & Tonicity Challenge** — Match *Hypotonic*, *Isotonic*, and *Hypertonic* solutions to their effects on cell volume.
6. **Level 6: Master Boss — Bulk Vesicle Transport** — Lock in *Endocytosis*, *Exocytosis*, *Phagocytosis*, and *ATP Energy*.

---

## 📁 Repository Structure

Make sure both files sit in the **root (main) folder** of your GitHub repository:

```text
├── index.html      # Complete CellQuest game (HTML, CSS, SVG diagrams & JavaScript)
├── intro.mp4       # Introductory mission video played on launch
└── README.md       # Project documentation
```

---

## 🚀 Hosting on GitHub Pages

1. Upload `index.html`, `intro.mp4`, and `README.md` to the root of a public GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Open your live `https://<username>.github.io/<repository-name>/` URL on any phone or computer to play.