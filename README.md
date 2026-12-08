# EX. NO. 8: REPRODUCING AN IMAGE USING PROMPTS FOR IMAGE GENERATION

## REG NO: 212224060156

---

# AIM
To demonstrate the ability of text-to-image generation tools to reproduce an existing image by crafting precise, iterative prompts. The goal is to systematically analyze key visual elements within a reference image—subjects, colors, textures, lighting, background, composition, and artistic style—and refine natural language prompts to generate a reproduction as close as possible to the original.

---

# AI TOOLS REQUIRED

| Tool / Model | Developer | Key Capabilities | Role in Experiment |
| :--- | :--- | :--- | :--- |
| **Google Gemini (Imagen)** | Google | High-fidelity photorealistic and artistic text-to-image generation with strong prompt adherence | **Primary AI tool used** for all prompt iterations and image generation |
| **DALL·E 3** | OpenAI | Detailed text-to-image synthesis integrated with natural language prompt expansion | Alternative text-to-image reference tool |
| **Stable Diffusion** | Stability AI | Open-source diffusion model offering fine-grained control over weights, styles, and seeds | Alternative text-to-image reference tool |
| **MidJourney** | MidJourney Inc. | Creative, stylized, and cinematic image generation | Alternative text-to-image reference tool |

---

# EXPLANATION
Text-to-image generation models convert natural language descriptions into visual compositions through diffusion processes conditioned on textual semantic tokens. Reproducing an existing image requires reverse-engineering its visual attributes into precise descriptive text:

1. **Semantic Hierarchy:** Identifying primary subjects (train, viaduct, storefront) versus secondary supporting elements (steam clouds, background hills, wet cobblestones, signage).
2. **Environmental Lighting:** Determining the light source (sun position, golden-hour angle, artificial streetlamps), color temperature, and surface reflections.
3. **Texture & Medium Specifications:** Defining materials (weathered stone, iron, wet cobblestone, billowing steam, rain-streaked glass) and photographic parameters (depth of field, lens perspective) to prevent generic or painterly artifacts.
4. **Iterative Prompt Refinement:** Starting from a simple zero-shot description and progressively incorporating spatial orientation, contrast, mood, and micro-details based on visual discrepancies.

---

# PROCEDURE
1. **Analyze the Target Images:** Break down visual attributes across:
   - **Objects / Subjects:** Focal items (steam locomotive, stone viaduct, passenger cars / vintage storefront, streetlamp, tables, bicycle).
   - **Colors:** Dominant palettes, atmospheric color grading, shadows, and reflections.
   - **Textures:** Billowing steam, weathered stone masonry, wet cobblestone, rain-streaked glass.
   - **Lighting:** Golden-hour natural sunlight vs. warm nighttime incandescent/neon illumination.
   - **Composition:** Angle, viewpoint, aspect ratio (16:9), structural lines, and background depth.
   - **Style:** Authentic landscape and cinematic street photography.
2. **Draft Basic Prompts (Stage 1):** Create simple descriptions focused solely on primary subjects.
3. **Incorporate Environmental & Mood Context (Stage 2):** Add time of day, weather, terrain, and color temperatures.
4. **Define Artistic Style & Photographic Framing (Stage 3):** Specify camera perspectives, lens properties, and authentic photographic medium.
5. **Adjust and Fine-Tune Micro-Details (Stage 4):** Add subtle elements like steam plumes, lighting reflections on wet surfaces, and specific material textures.
6. **Generate & Compare:** Input each prompt stage into **Google Gemini**, save the stage-by-stage outputs, and compare the final reproduction against the reference image.

---

# PROMPT ITERATION AND REFINEMENT PROCESS

## Example 1: Vintage Steam Train Crossing a Stone Viaduct

### Reference Image
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/928bd766-19bb-4482-95b6-8d848feb33aa" />


---

### Stage 1: Basic Prompt
**Prompt:**
> *"A train crossing a bridge over a mountain valley."*

**Stage 1 Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/96ec534c-56e0-4eb5-b4d5-fbf56b79e368" />

*Observation:* Produces a generic train and bridge without vintage styling, stone arch details, or golden-hour lighting.

---

### Stage 2: Detailed Expansion
**Prompt:**
> *"A vintage steam train crossing a high stone arch viaduct bridge in a mountain valley during sunset, with smoke coming out and trees below."*

**Stage 2 Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/d26d12a2-c97c-4033-bf4d-87baaa68dc00" />


*Observation:* Introduces the steam locomotive, stone viaduct, and sunset mood, though lighting and perspective remain somewhat generic.

---

### Stage 3: Style & Environmental Specification
**Prompt:**
> *"A realistic landscape photograph of a vintage steam locomotive train with passenger carriages crossing a historic stone arch railway viaduct over a deep forested mountain valley during golden hour. Billowing white steam rising from the engine, rugged mountains in the background, warm evening sunlight."*

**Stage 3 Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/0488bc74-8653-4928-b022-ea2600fd3b03" />


*Observation:* Achieves strong photographic realism, natural alpine foliage, and warm golden-hour lighting.

---

### Stage 4: Final Refined Prompt
**Prompt:**
> *"A realistic landscape photograph taken during golden hour of a vintage steam locomotive train chugging across a majestic, historic curved stone arch railway viaduct spanning a deep mountain valley. The dark vintage steam train, with black iron body and glowing headlamp, is traveling along the top of the weathered multi-arched stone viaduct bridge. Thick, voluminous white and gray steam and smoke billow dramatically from its smokestack, catching the warm, low golden sunlight as it trails along the string of classic dark maroon passenger carriages following behind. Below the soaring viaduct, a lush forested mountain gorge features dense evergreen pine trees, rolling alpine meadows, and a small, sparkling winding river running through the valley floor. In the background, rugged, layered mountain ranges with distant rocky peaks and patches of forest are bathed in the warm, golden-orange and amber glow of the setting sun. Soft, warm golden-hour evening sun casting long shadows across the valley, highlighting the detailed texture of the stone arches, tree foliage, and the billowing cloud of steam. Photographed from an elevated vantage point on a hillside across the valley, capturing the full sweeping curve of the viaduct and the train in crisp, natural photographic detail. Realistic landscape photography, deep field of focus, 16:9 aspect ratio."*

**Stage 4 Final Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/a1d0a493-ec21-4d01-beaa-b6c0efdb53e3" />


*Observation:* Closely matches the reference scene in framing, stone masonry texture, steam plume dynamics, and warm golden-hour depth.

---

## Example 2: Cozy Vintage Coffee Shop on a Rainy Night

### Reference Image
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/bdb0fa46-d57f-4ea3-acef-b9c022fed294" />


---

### Stage 1: Basic Prompt
**Prompt:**
> *"A coffee shop on a street at night in the rain."*

**Stage 1 Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/031321f5-bea1-464a-906e-24cf81ba0632" />


*Observation:* Generates a basic modern café with minimal atmospheric texture or vintage character.

---

### Stage 2: Detailed Expansion
**Prompt:**
> *"A cozy vintage coffee shop exterior on a rainy night with warm glowing lights inside the windows and a wet cobblestone street outside."*

**Stage 2 Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/51af24bf-89db-4196-aef7-1c48a421578a" />


*Observation:* Captures the vintage aesthetic and wet cobblestones, but lacks finer architectural details and cinematic lighting contrast.

---

### Stage 3: Style & Environmental Specification
**Prompt:**
> *"A cozy vintage coffee shop exterior on a rainy night, warm glowing amber light shining through multi-paned glass windows, wet cobblestone street reflecting streetlights, wooden signage, cinematic realistic night photography."*

**Stage 3 Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/bb6c6ae4-ee73-4014-9b62-8a74555dc7af" />


*Observation:* Strong warm-to-cool color contrast, realistic wet-surface reflections, and authentic night photography framing.

---

### Stage 4: Final Refined Prompt
**Prompt:**
> *"A cozy vintage coffee shop exterior on a rainy night, warm glowing amber light shining through rain-streaked glass windows, wet cobblestone street reflecting neon and warm streetlights, wooden signage reading 'THE VINTAGE COFFEE HOUSE', historic brick building facade with dark green awning dripping with rain, outdoor cafe tables tucked under the awning, a vintage bicycle leaning against a lamppost, warm interior visible with patrons and hanging Edison bulbs, cinematic realistic photography, authentic nocturnal atmospheric lighting, 16:9 aspect ratio."*

**Stage 4 Final Output:**
> <img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/c0358b46-3243-42ca-879e-75884ff09f92" />


*Observation:* Accurately reproduces the storefront architecture, rain-streaked windows, cobblestone reflections, and cozy nocturnal atmosphere.

---

# COMPARISON REPORT

## Example 1: Vintage Steam Train on Stone Viaduct

| Visual Feature | Reference Image Target | Final Generated Output (Google Gemini) | Evaluation |
| :--- | :--- | :--- | :--- |
| **Primary Subject** | Vintage steam train on curved viaduct | Authentic steam locomotive, multi-arch stone viaduct, passenger carriages | **High Match:** Classic locomotive detailing, rolling smoke, and masonry arches |
| **Colors & Lighting** | Golden-hour warm sunlight, mountain shadows | Rich golden-amber sunset light, long valley shadows, sunlit steam plume | **High Fidelity:** Natural sunlight interacting with steam and stone |
| **Environment / Depth** | Mountain gorge, pine forest, winding river | Deep alpine valley with layered peaks, river below, dense forest | **High Fidelity:** Strong depth of field and realistic mountainous scale |
| **Textures** | Billowing steam, weathered masonry, foliage | Voluminous smoke texture, detailed stone masonry, evergreen needles | **Accurate:** Steam and stone surfaces appear physically convincing |
| **Composition & Style** | Elevated wide-angle, sweeping landscape | Elevated 3/4 perspective, curved viaduct, natural landscape photography | **High Match:** Realistic documentary-style landscape framing |

---

## Example 2: Cozy Vintage Coffee Shop on a Rainy Night

| Visual Feature | Reference Image Target | Final Generated Output (Google Gemini) | Evaluation |
| :--- | :--- | :--- | :--- |
| **Primary Subject** | Historic coffee shop exterior, wet street | Detailed brick/wood facade, multi-paned glowing windows, wooden sign, bicycle, streetlamp | **High Match:** Storefront details and street props align closely |
| **Colors & Lighting** | Warm amber interior vs. cool wet night street | Warm incandescent glow inside; amber/orange reflections on wet stone | **High Fidelity:** Balanced warm-to-cool nocturnal contrast |
| **Textures** | Rain-streaked glass, glossy wet cobblestones, brick | Condensation on windows, realistic rain sheen, puddle reflections | **High Fidelity:** Wet stone and glass textures reflect rain conditions naturally |
| **Composition & Style** | Eye-level street-view, angled storefront | Eye-level 3/4 view capturing facade, street, and receding depth | **High Match:** Cinematic, atmospheric night photograph |

---

# DELIVERABLES CHECKLIST
- [x] **Original Reference Images:** Placeholder sections included for both Example 1 and Example 2.
- [x] **Stage-by-Stage Generated Outputs:** Dedicated image spaces included for Stages 1 through 4 of each example.
- [x] **Prompts Used:** Complete 4-stage iterative prompt progression documented for both scenes.
- [x] **Comparison Report:** Detailed attribute-by-attribute evaluation tables comparing reference targets with Google Gemini outputs.

---

# CONCLUSION
The experiment demonstrated that text-to-image models such as Google Gemini can closely reproduce complex visual scenes when guided by structured, iterative prompt engineering. Moving from a brief zero-shot description to a detailed prompt—explicitly defining subjects, material textures, lighting conditions, atmospheric depth, and photographic style—significantly improves visual fidelity. This iterative workflow provides practical control over generative AI tools for creative design and visual reconstruction tasks.
