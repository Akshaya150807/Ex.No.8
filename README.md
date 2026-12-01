# Exp 8: Reproducing an Image Using Prompts for Image Generation

## Aim:
To demonstrate the ability of text-to-image generation tools to reproduce an existing image by crafting precise prompts. The goal is to identify key elements within the image and use these details to generate an image as close as possible to the original.

## Procedure:
1.	Analyze the Given Image:
○	Examine the image carefully, noting key elements such as:
■	Objects/Subjects (e.g., people, animals, objects)
■	Colors (e.g., dominant hues, contrasts)
■	Textures (e.g., smooth, rough, glossy)
■	Lighting (e.g., bright, dim, shadows)
■	Background (e.g., outdoor, indoor, simple, detailed)
■	Composition (e.g., focal points, perspective)
■	Style (e.g., realistic, artistic, cartoonish)
2.	Create the Basic Prompt:
○	Write an initial, simple description of the image. For example, if the image shows a landscape, the prompt could be "A serene landscape with mountains and a river."
3.	Refine the Prompt with More Detail:
○	Add specific details such as colors, mood, and time of day. For example: "A serene landscape during sunset with purple mountains, a calm river reflecting the colors of the sky, and a few trees along the shore."
4.	Identify Style and Artistic Influences:
○	If the image has a particular style (e.g., impressionist painting, realistic photography, minimalistic), include that in the prompt. For example: "A serene landscape in the style of a watercolor painting with soft, blended colors."
5.	Adjust and Fine-tune:
○	Refine the prompt further by adding specific instructions about elements like textures, weather conditions, or any other distinctive features in the image. For example: "A serene landscape during sunset with purple mountains, a calm river reflecting the colors of the sky, a few trees along the shore, and soft, pastel tones in the clouds."
6.	Generate the Image:
○	Use the crafted prompt to generate the image in a text-to-image model (e.g., DALL·E, Stable Diffusion, MidJourney).
7.	Compare the Generated Image with the Original:
○	Assess how closely the generated image matches the original in terms of colors, composition, subject, and style. Note the differences and refine the prompt if necessary.
## Tools/LLMs for Image Generation:
●	DALL·E (by OpenAI): A text-to-image generation tool capable of creating detailed images from textual prompts.
○	Website: DALL·E
●	Stable Diffusion: An open-source model for generating images from text prompts, known for its flexibility and customizable outputs.
○	Website: Stable Diffusion
●	MidJourney: A popular AI tool for generating visually striking and creative images based on text descriptions.
○	Website: MidJourney
## Instructions:
1.	Examine the Given Image: Study the image to understand its key features—objects, colors, lighting, composition, and any stylistic choices.
2.	Write the Basic Prompt: Start with a simple description of the primary elements in the image (e.g., "A sunset over a mountain range").
3.	Refine and Add Details: Improve the prompt by incorporating specifics like colors, shapes, textures, and style (e.g., "A sunset over purple mountains, with a golden sky and a calm river flowing through the valley").
4.	Use the Selected Tool: Choose an image generation model (e.g., DALL·E, Stable Diffusion, or MidJourney) and input the refined prompt.
5.	Iterate and Adjust: If the initial result isn't quite right, adjust the prompt further based on the differences observed between the generated and original image.
6.	Save and Document: Save the generated image and document your prompt alongside any observations on how the output compares to the original.
## Deliverables:
1.	The Original Image: Provided image for reference.
2.	The Final Generated Image: The image created using your refined prompt.
3.	Prompts Used: The text prompts created during the experiment.
4.	Comparison Report: A report highlighting the differences and similarities between the original and generated images, along with any adjustments made to the prompt.


## AI TOOLS USED
- ChatGPT (Image Generation)
- DALL·E
- Stable Diffusion (Optional)
- Midjourney (Optional)

## 1. EXPLANATION

Text-to-image generation is a process in which artificial intelligence models create images based on natural-language descriptions called prompts. The generated image depends on the details provided in the prompt, including the subject, colors, textures, lighting, background, composition, and artistic style.

Prompt engineering plays an important role in image generation because a simple prompt may produce a general image, whereas a detailed prompt can provide better control over the appearance and arrangement of visual elements.

In this experiment, two reference images are selected. The images are analyzed, basic prompts are created, and the prompts are progressively refined by adding visual details. The generated images are then compared with the original references to evaluate similarity.

## 2. REFERENCE IMAGES SELECTED

### Image 1 – Futuristic Concept Car

A futuristic black sports car with a low aerodynamic body, red neon light outlines, carbon-fiber textures, dark studio background, and reflective flooring.

### Image 2 – Luxury Perfume Aesthetic

A luxury perfume flat-lay featuring a transparent pink perfume bottle, dried beige roses, gold jewellery, vintage book pages, and warm aesthetic lighting.

## 3. PROCEDURE

1. Select two reference images for reproduction.
2. Analyze the subjects, dominant colors, textures, lighting, background, composition, and style of each image.
3. Create a basic prompt describing the primary subject.
4. Refine the prompt by adding specific colors, materials, lighting, and background details.
5. Include the artistic style and composition of the reference image.
6. Generate images using a text-to-image AI tool.
7. Compare the generated images with the original references.
8. Identify similarities and differences.
9. Refine the prompts to improve the generated results.
10. Record the final prompts, generated outputs, and observations.

## 4. IMAGE ANALYSIS

### 4.1 Image 1 – Futuristic Concept Car

| Visual Element | Description |
|---|---|
| Subject | Futuristic electric hypercar |
| Main Colors | Black, charcoal grey, red |
| Materials | Carbon fiber, glossy metal, glass |
| Lighting | Cinematic low-key lighting with red neon glow |
| Background | Dark studio with blurred lights |
| Texture | Smooth body panels and carbon-fiber detailing |
| Composition | Low-angle front three-quarter view |
| Environment | Dark reflective floor with subtle reflections |
| Style | Photorealistic futuristic automotive concept art |
| Mood | Aggressive, luxurious, futuristic, dramatic |

### 4.2 Image 2 – Luxury Perfume Flat-Lay

| Visual Element | Description |
|---|---|
| Subject | Perfume bottle with flowers and jewellery |
| Main Colors | Beige, cream, blush pink, brown, gold |
| Materials | Glass, dried flower petals, paper, metallic jewellery |
| Lighting | Soft warm natural light |
| Background | Vintage printed book pages |
| Texture | Dry flowers, transparent glass, aged paper, gold ornaments |
| Composition | Overhead flat-lay composition |
| Environment | Elegant vintage aesthetic arrangement |
| Style | Pinterest-inspired luxury editorial photography |
| Mood | Romantic, warm, elegant, luxurious |

## 5. PROMPT GENERATION – IMAGE 1

### Stage 1 – Basic Prompt

```text
Generate a futuristic black sports car with red neon
lights in a dark studio.
```

**Expected Output:**
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/57137082-7d0d-4c3b-a35e-09d89b3fed18" />

A black futuristic sports car with red lighting in a dark environment.

### Stage 2 – Refined Prompt

```text
Create a futuristic black electric sports car with a
sleek aerodynamic body, red neon light strips, large
black wheels, and a dark studio background.

Use cinematic lighting and a glossy reflective floor.
The car should look luxurious and futuristic.
```

**Expected Output:**
<img width="763" height="1024" alt="image" src="https://github.com/user-attachments/assets/15e08473-150e-4108-aec6-ab33f4d2a987" />



The AI generates a more detailed concept car with an aerodynamic body, neon lighting, and a cinematic appearance.

### Stage 3 – Final Detailed Prompt

```text
Create a photorealistic futuristic electric hypercar
with an extremely low, wide body, sleek aerodynamic
curves, a black and dark charcoal carbon-fiber exterior,
large black alloy wheels, and thin glowing red neon
light strips outlining the front bumper and side body.

The car should have a sharp angular front design,
a sculpted hood, a low roofline, dark tinted windows,
and a futuristic racing-inspired appearance.

Place the car inside a dark cinematic studio with
soft overhead lights, subtle atmospheric fog, and a
glossy black floor reflecting the red neon lights.

Use a low front three-quarter camera angle. Keep the
car as the main focal point with a dark blurred
background and dramatic shadows.

Photorealistic automotive concept rendering,
high-detail carbon-fiber textures, realistic reflections,
cinematic lighting, futuristic luxury design.

No people, no extra vehicles, no bright background.
```
**Expected Output:**
<img width="763" height="1024" alt="image" src="https://github.com/user-attachments/assets/2c17d230-7e72-492d-a66a-dfbd114db1ba" />

**Prompt Refinement Observation:**

The basic prompt produced a general futuristic car. Adding aerodynamic shape, carbon-fiber texture, red neon outlines, camera angle, reflections, and lighting helped improve the similarity to the reference image.

## 6. PROMPT GENERATION – IMAGE 2

### Stage 1 – Basic Prompt

```text
Create an aesthetic perfume photograph with dried
flowers, gold jewellery, an open book, and a pink
perfume bottle.
```

**Expected Output:**
<img width="1000" height="827" alt="image" src="https://github.com/user-attachments/assets/a93c6df0-8a0a-495b-8b4e-863627be2640" />

An aesthetic arrangement of perfume, flowers, jewellery, and a book.

### Stage 2 – Refined Prompt

```text
Create a warm, elegant flat-lay photograph featuring
a pink perfume bottle placed over vintage book pages.

Surround it with dried cream-colored roses, delicate
gold jewellery, and an antique golden decorative
element.

Use beige, cream, blush pink, and gold tones with
soft natural lighting and a romantic Pinterest aesthetic.
```

**Expected Output:**
<img width="1200" height="900" alt="image" src="https://github.com/user-attachments/assets/a2ec1f1a-f012-475c-b9e0-33634f68559a" />

The AI produces a warm luxury perfume composition with dried flowers, jewellery, book pages, and soft golden lighting.


### Stage 3 – Final Detailed Prompt

```text
Create a warm, elegant, Pinterest-style luxury
photograph featuring a transparent peach-pink perfume
bottle placed diagonally in the lower-right area of
the composition over vintage French book pages.

Surround the perfume bottle with dried cream and
beige roses, delicate gold jewellery, a gold chain
with a pearl pendant, and an ornate antique golden
decorative frame partially visible in the upper-right
corner.

Use warm beige, champagne, blush pink, cream, and
soft brown tones.

The book pages should contain printed French text
with an aged paper texture. The dried flowers should
have delicate, wrinkled petals and natural muted
colors. The perfume bottle should have transparent
glass with a soft pink liquid and elegant luxury
packaging.

Use soft natural sunlight, gentle shadows, subtle
vintage grain, and an overhead flat-lay composition.

The overall mood should be romantic, feminine,
luxurious, vintage, and elegant.

High-detail editorial photography, realistic materials,
soft warm lighting, aesthetic product composition.
```
**Expected Output:**
<img width="607" height="665" alt="image" src="https://github.com/user-attachments/assets/e01def75-183d-47a0-bc58-a92170c3f505" />

**Prompt Refinement Observation:**

The basic prompt generated the main objects but lacked precise placement and atmosphere. Adding the bottle position, flower arrangement, gold accessories, book-page texture, color palette, lighting, and composition made the prompt more descriptive and specific.

## 7. FINAL GENERATED OUTPUT

### Image 1 – Futuristic Concept Car

The generated image represents a black futuristic hypercar with red neon lighting, a carbon-fiber appearance, a low aerodynamic body, and a dark reflective studio environment.

### Image 2 – Luxury Perfume Aesthetic

The generated image represents a luxury perfume flat-lay with dried flowers, gold jewellery, vintage printed pages, a pink transparent perfume bottle, and warm beige lighting.

The generated output was produced as a combined two-panel image containing both concepts.

## 8. COMPARISON REPORT

| Feature | Original Image | Generated Image | Observation |
|---|---|---|---|
| Car subject | Futuristic hypercar | Futuristic hypercar | Subject successfully reproduced |
| Car color | Black and charcoal | Black and dark grey | Close color match |
| Neon lighting | Red glowing outlines | Red neon lighting | Strong similarity |
| Car materials | Carbon-fiber and glossy body | Carbon-fiber-like texture | Similar appearance |
| Car background | Dark studio | Dark cinematic studio | Similar atmosphere |
| Floor | Reflective surface | Reflective floor | Similar effect |
| Perfume bottle | Transparent pink bottle | Pink perfume bottle | Similar subject |
| Flowers | Dried beige roses | Pale dried flowers | Similar texture and colors |
| Jewellery | Gold jewellery | Gold jewellery | Similar aesthetic |
| Book background | Printed French pages | Vintage printed pages | Similar background concept |
| Lighting | Warm soft lighting | Warm golden lighting | Similar mood |
| Composition | Overhead flat-lay | Overhead-style arrangement | Similar composition |
| Overall style | Luxury aesthetic | Luxury editorial style | Good stylistic match |

## 9. EVALUATION TABLE

Each generated image is evaluated using five criteria, with scores ranging from 1 to 5.

| Evaluation Criteria | Image 1 – Car | Image 2 – Perfume |
|---|---:|---:|
| Subject Similarity | 5 | 5 |
| Color Similarity | 5 | 4 |
| Composition | 4 | 4 |
| Lighting | 5 | 4 |
| Texture and Detail | 4 | 4 |
| **Total /25** | **23/25** | **21/25** |
| **Percentage** | **92%** | **84%** |

### Percentage Calculation

**Image 1 – Car:**

Percentage = (23 / 25) × 100

Percentage = 92%

**Image 2 – Perfume:**

Percentage = (21 / 25) × 100

Percentage = 84%

*The scores are sample visual evaluations based on observation, not actual measurements from an image-similarity algorithm.*

## 10. ANALYSIS AND OBSERVATIONS

- Basic prompts generated the primary subject but lacked detailed visual accuracy.
- Refined prompts improved the appearance by including specific colors, materials, lighting, textures, and composition.
- The car image benefited from details such as carbon-fiber texture, red neon outlines, aerodynamic curves, low-angle perspective, and reflective flooring.
- The perfume image benefited from specifying dried roses, gold jewellery, vintage French pages, warm lighting, and overhead composition.
- The generated images were visually similar to the reference images in terms of subject, color palette, atmosphere, and overall style.
- Some minor details, object positions, and text may differ from the original reference.
- Prompt refinement improved the control over the AI image generation process.

## 11. RESULT

Two reference images were selected and analyzed. Basic prompts and refined prompts were created and used to generate images through a text-to-image AI tool.

The generated images were compared with the original references based on subject similarity, color, composition, lighting, and texture.

The experiment was successfully performed, demonstrating that detailed prompt engineering improves the quality and visual similarity of generated images.

## 12. CONCLUSION

Text-to-image generation tools can reproduce the general appearance, subject, and artistic style of reference images when prompts are carefully designed.

The experiment demonstrated that prompt refinement is an important process in image generation. By including details such as objects, colors, textures, lighting, background, perspective, and composition, the generated images became more closely aligned with the original references.

It was observed that a simple prompt provides only a general result, while a detailed prompt offers greater control over the generated image. Therefore, effective prompt engineering plays a significant role in achieving accurate and visually appealing AI-generated images.
```

