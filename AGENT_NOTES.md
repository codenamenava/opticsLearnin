# Optics Learning App - Agent Notes

This document describes the user's preferences for this project. Read this before making changes.

## User Background
- Math PhD (number theory) - comfortable with proofs, abstract algebra, formal definitions
- Signal processing undergrad - Fourier transforms, convolution, linear systems are native
- Knows Maxwell's equations and wave equation
- NO quantum mechanics background - needs QM built from scratch
- Limited optics: knows diffraction equation at high level, needs physical intuition

## Goal
Understand AR/VR display architectures:
- Holographic optical elements (HOEs)
- Waveguide combiners
- Display projectors and microdisplays
- Light field displays
- General optical systems with multiple components

## Content Preferences

### Tone & Style
- **No metaphors** - be direct, state things plainly
- **No fluff** - compress to what's important
- **Assume mathematical sophistication** - don't over-explain math
- **Serious and no-nonsense** - no jokes, no emoji, just information
- **Math-driven** - derive things, show the equations, explain why they have that form
- **Definition-driven** - precise definitions before using terms
- **Logic is valued** - explain *why* things work, not just what they are

### Structure
- **Define every term before using it** - never use jargon without prior explanation
- **Build dependencies correctly** - if concept B requires concept A, A comes first
- **Include diagrams** - SVG diagrams inline where they aid understanding
- **Show the math** - equations are welcome, but explain what each term means

### Card Types
- `foundations` - basic physics/math concepts (green)
- `definition` - term definitions (blue)
- `concept` - explanatory cards (purple)
- `key-insight` - the most important conceptual points (red)
- `question` - self-assessment and quiz questions (yellow)
- `diagram` - visual explanations (pink)
- `philosophy` - ~8% of cards, philosophers of science/perception (orange)
- `literature` - ~8% of cards, poetry from all times and places (cyan)
- `quantum` - quantum mechanics concepts (teal)

### Questions
- Test understanding, not just recall
- Include answer reveals
- Should reinforce the "why"

### Philosophy & Poetry Cards
- Philosophy: focus on perception, epistemology, philosophy of physics
- Poetry: famous poems from any time and place (Rumi, Basho, Shakespeare, Li Bai, Dickinson, Neruda, etc.)
- These serve as "palate cleansers" between dense physics content
- Connect thematically where possible (light, vision, perception, illusion)

## Source Materials (Free/Open Access)

### Foundational Optics
1. **Goodman - Introduction to Fourier Optics** (PDF available)
   - Scalar diffraction theory, transfer functions, holography
2. **Malacara - Handbook of Optical Design** (PDF available)
   - Ray tracing, aberration theory, optical systems
3. **Mahajan - Aberration Theory Made Simple** (PDF available)
   - Seidel aberrations, wavefront errors
4. **Nicholas George - Fourier Optics** (U Rochester PDF)
5. **Eric Aristidi - Fourier Optics Course** (PDF with exercises)
6. **U Arizona - Wavefront Aberration notes** (PDF)

### AR/VR Specific
7. **Kress & Chatterjee - Waveguide combiners for MR headsets** (Nanophotonics 2021, Open Access)
   - Comprehensive review of waveguide combiner architectures
8. **eLight - Waveguide-based AR displays review** (Springer 2024)
9. **IntechOpen - Understanding Diffraction in Volume Gratings** (Open Access)

### Light Field
10. **Martínez-Corral & Javidi - Fundamentals of 3D Imaging and Displays** (Adv. Optics & Photonics 2018)
    - Plenoptic function, light field theory, integral imaging

## Content Path

### Part I: Ray Optics Foundations
- Fermat's principle
- Snell's law from first principles
- ABCD matrix formalism
- Cardinal points (principal planes, focal points, nodal points)
- Stops, pupils, and vignetting
- Basic optical systems (telescopes, microscopes)

### Part II: Wave Optics Core
- Huygens-Fresnel principle
- Fresnel and Fraunhofer diffraction regimes
- Fresnel zones and zone plates
- Diffraction from apertures (single slit, circular)
- Thin film interference

### Part III: Refractive Index from First Principles
- Dielectric polarization
- Lorentz oscillator model
- Dispersion and absorption
- Complex refractive index

### Part IV: Fourier Optics
- Angular spectrum representation
- Free-space propagation as convolution
- Thin lens as quadratic phase
- 4f system and spatial filtering
- Optical transfer function (OTF/MTF)
- Coherent vs incoherent imaging

### Part V: Quantum Foundations (Minimal)
- Photons and energy quantization
- Wavefunctions (just enough)
- Coherence (temporal and spatial)
- Stimulated vs spontaneous emission
- Light sources: LED, laser, OLED physics

### Part VI: Holography
- Interference and recording
- Reconstruction principle
- Thin vs thick (volume) holograms
- Bragg diffraction and angular selectivity
- Computer-generated holograms

### Part VII: AR/VR Display Architectures
- Waveguide combiners (geometric and diffractive)
- Total internal reflection
- In-couplers and out-couplers
- Surface relief gratings vs volume holograms
- Exit pupil expansion
- HOE design principles
- Microdisplays (LCoS, OLED, microLED)
- Vergence-accommodation conflict

### Part VIII: Light Field Displays
- Plenoptic function (7D → 4D)
- Light field parameterization
- Integral imaging
- Multilayer/tensor displays
- Near-eye light field displays

## Technical Preferences

### App Features
- Mobile-first design (phone usage)
- Dark mode UI
- Double-tap to dismiss cards
- Single tap marks as seen
- Progress tracking in localStorage
- "Ask AI" button copies card content + prompt to clipboard

### Deployment
- Single HTML file with embedded CSS/JS
- Netlify-ready

## What NOT to Do
- Don't use terms before defining them
- Don't add emoji
- Don't use metaphors or analogies
- Don't pad content with filler
- Don't hand-wave the math - show it or skip it, don't approximate
- Don't make cards too long - keep them scannable
