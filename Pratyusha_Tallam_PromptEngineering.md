# Prompt Engineering Portfolio

**Name:** [Pratyusha Tallam]
**Date:** June 6, 2026
**LLM Used:** Claude Sonnet 4 (claude-sonnet-4-20250514) by Anthropic

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain blockchain to a 10-year-old.

---

**Initial Prompt (V1):**
> "Explain blockchain to a 10-year-old."

**V1 Output:**
> Blockchain is like a special kind of notebook that lots of people share. Every time someone writes something in it, everyone gets a copy, and no one can erase or change what's already written. It's used to keep track of things like money or important records in a way that's very hard to cheat. Because everyone has the same copy, if someone tries to change one, all the others will show it's different — so cheating gets caught right away.

---

**Refined Prompt (V2):**
> "You are a friendly teacher. Explain blockchain to a 10-year-old using a simple, fun analogy. Keep it under 150 words."

**V2 Output:**
> Imagine your class has a special notebook where every student keeps track of who owns what. When Alex gives his toy car to Bella, everyone writes it down: "Alex gave Bella the toy car." Every single student writes the exact same thing in their own notebook.
>
> Now, what if someone tried to cheat and secretly crossed out Bella's name and wrote their own? It wouldn't work — because all 30 other notebooks still say "Bella." The cheater would be caught immediately!
>
> That's blockchain. Instead of one bank keeping all the records, thousands of computers around the world each hold the same list of transactions. If anyone tries to change one record, all the others prove it's wrong. It's a tamper-proof notebook that everyone shares — and nobody can secretly edit it.

---

**Final Prompt (V3):**
> "You are a creative elementary school teacher who loves using stories. Explain blockchain to a 10-year-old using the analogy of a shared class notebook that everyone can read but no one can erase. Use simple words, a short story format, and end with one sentence summarizing the key idea. Keep it under 200 words."

**V3 Output (Final):**
> Once upon a time, Ms. Rivera's class had a magical notebook. Whenever someone did something important — like lending a pencil or returning a library book — a student would write it down. But here's the magic: every single kid in class got their own copy of that page the moment it was written.
>
> One day, Tommy wanted to secretly erase his name from the "borrowed Emma's eraser" entry. But when he looked around, all 25 classmates still had the record in their notebooks. He couldn't change all of them! So the truth stayed safe forever.
>
> No single person was in charge of the notebook. No teacher held the "real" one. Every copy was equally real, equally trusted.
>
> That magical notebook is exactly what blockchain is — a record book shared by thousands of computers worldwide, where everyone can see every entry, but no single person can secretly change history.
>
> **Key idea:** Blockchain is a shared, permanent record that thousands of people keep together, making it almost impossible to cheat or fake.

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

---

**Initial Prompt (V1):**
> "Write an email declining a job offer."

**V1 Output:**
> Subject: Job Offer – Decision
>
> Dear Hiring Team,
>
> Thank you for offering me the position. After careful consideration, I have decided to decline the offer. I appreciate the time you spent with me throughout the interview process.
>
> Best regards,
> [Your Name]

---

**Refined Prompt (V2):**
> "Write a professional email declining a job offer politely. Express that I appreciate the opportunity and remain interested in the company for future roles."

**V2 Output:**
> Subject: Re: Job Offer – Software Engineer Position
>
> Dear [Hiring Manager's Name],
>
> Thank you so much for offering me the Software Engineer position at [Company Name]. I genuinely enjoyed learning about the team and the work you're doing.
>
> After thoughtful consideration, I have decided to decline the offer at this time, as I have accepted a position that more closely aligns with my current career goals.
>
> This was truly a difficult decision — I have great admiration for [Company Name] and the innovative work you're doing. I sincerely hope our paths cross again, and I would love to be considered for future opportunities that may be a strong fit.
>
> Thank you again for your time and the kind offer. I wish you and the team continued success.
>
> Warm regards,
> [Your Name]

---

**Final Prompt (V3):**
> "You are a professional career coach helping a candidate write a polished, warm email. The candidate received a job offer from TechNova Inc. for a Software Engineer role but has decided to accept a different offer. Write a concise, professional email that: (1) thanks the hiring team sincerely, (2) politely declines the offer, (3) mentions genuine admiration for TechNova's work in cloud innovation, (4) expresses hope to stay in touch for future opportunities. Keep the tone warm but professional. 150–180 words."

**V3 Output (Final):**
> Subject: Re: Software Engineer Offer – TechNova Inc.
>
> Dear Ms. Patel,
>
> Thank you so much for the generous offer to join TechNova Inc. as a Software Engineer. I truly appreciate the time and care your team invested throughout the interview process — every conversation reinforced what an exceptional company TechNova is.
>
> After considerable reflection, I have made the difficult decision to decline the offer, as I have accepted a role that aligns closely with my current career trajectory. This was not an easy choice, and I want to emphasize that it in no way diminishes my admiration for TechNova.
>
> The work your team is doing in cloud innovation is genuinely impressive, and I have no doubt TechNova will continue to lead in that space. I would very much welcome the chance to stay connected and hope our paths may cross again when the timing is right.
>
> With gratitude and warm regards,
> [Your Name]

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

**Initial Prompt (V1):**
> "Create a marketing tagline for an eco-friendly water bottle."

**V1 Output:**
> "Drink Clean. Live Green."

---

**Refined Prompt (V2):**
> "Create 3 creative marketing taglines for a new eco-friendly water bottle brand. The brand focuses on sustainability and reducing plastic waste."

**V2 Output:**
> 1. "Sip smarter. Waste nothing."
> 2. "Every refill is a revolution."
> 3. "Born from the ocean. Made to protect it."

---

**Final Prompt (V3):**
> "You are an award-winning brand copywriter specializing in sustainable consumer products. Create 3 punchy, memorable marketing taglines for 'AquaLeaf' — a new eco-friendly water bottle made from 100% recycled ocean plastic. Each tagline should: be under 8 words, evoke both hydration and environmental responsibility, and feel emotionally resonant. Avoid clichés like 'go green' or 'save the planet'."

**V3 Output (Final):**
> 1. **"The ocean gave. Now give back."**
> 2. **"Carry water. Carry purpose."**
> 3. **"Reclaimed tides. Renewed thirst."**

---

### 1.2 Iteration Documentation

#### Scenario A: Technical Explanation (Blockchain)

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Explain blockchain to a 10-year-old." | N/A | N/A |
| V2 | "You are a friendly teacher. Explain blockchain to a 10-year-old using a simple, fun analogy. Keep it under 150 words." | Added role ("friendly teacher"), required an analogy, added word limit | The analogy instruction forced a concrete comparison; the role made the tone more accessible and warm; the word limit prevented padding |
| V3 | "You are a creative elementary school teacher who loves using stories. Explain blockchain using the analogy of a shared class notebook that everyone can read but no one can erase. Use simple words, a short story format, and end with one sentence summarizing the key idea. Keep it under 200 words." | Specified the exact analogy, requested story format, added a required summary sentence | Providing the specific analogy eliminated ambiguity; the story structure made it more engaging; the summary requirement ensured a clear takeaway |

#### Scenario B: Professional Email

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Write an email declining a job offer." | N/A | N/A |
| V2 | "Write a professional email declining a job offer politely. Express that I appreciate the opportunity and remain interested in the company for future roles." | Added tone (politely), added specific emotional goal (appreciation, future interest) | The additional goals gave the model direction; the output became warmer and more strategic |
| V3 | Added role (career coach), named the company (TechNova Inc.), specified the role (Software Engineer), listed 4 exact requirements, set word count (150–180 words) | Added role assignment, specific company context, numbered requirements, word count constraint | Role injection aligned the tone to professional-grade writing; named details made the email feel personal; numbered requirements ensured nothing was omitted; word count prevented it from being too brief or too long |

#### Scenario C: Creative Content (Taglines)

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Create a marketing tagline for an eco-friendly water bottle." | N/A | N/A |
| V2 | "Create 3 creative taglines for a new eco-friendly water bottle brand. The brand focuses on sustainability and reducing plastic waste." | Asked for 3 options, added brand focus details | Multiple options gave more to work with; brand focus produced more targeted messaging |
| V3 | Added role (award-winning brand copywriter), named the brand (AquaLeaf), specified material (recycled ocean plastic), gave 3 formatting rules, explicitly banned clichés | Role + brand identity + formatting constraints + negative examples | The role elevated writing quality; brand name and material gave unique hooks; banning clichés forced genuinely original language |

---

### 1.3 Role and Context Analysis

Role and context were used in **Scenario A (V2 and V3)** and **Scenario B (V3)**.

In Scenario A, assigning the role of "creative elementary school teacher who loves using stories" immediately shifted the output from a dry explanation into a narrative-style response with emotional warmth and relatable characters. Without the role, V1 produced a generic, encyclopedia-style answer — accurate but flat. In Scenario B, framing the task from the perspective of a "professional career coach" elevated both the vocabulary and emotional intelligence of the email, resulting in language that felt genuinely polished rather than template-like. The context detail — specifying TechNova Inc. as a cloud innovation company — gave the model specific material to reference, making the admiration expressed in the email feel authentic rather than hollow. Taken together, role and context act as a precision tool: they narrow the model's behavioral range toward a specific voice and expertise level, which consistently produced more useful and compelling outputs across all scenarios.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Task chosen:** Writing a product description for a laptop.

**Base Prompt (identical for all three):** `"Write a product description for a laptop."`

---

**Test 1 — Low Temperature (Simulated: 0.1)**

*Prompt modification:* `"Write a product description for a laptop. Be precise, factual, and consistent in your description."`

**Output:**
> The ProBook 15 is a high-performance laptop designed for professional and everyday use. It features a 15.6-inch Full HD IPS display with a 1920×1080 resolution and anti-glare coating for clear visibility in various lighting conditions. Powered by an Intel Core i7 processor and 16 GB of DDR5 RAM, it handles multitasking, office applications, and moderate creative workloads with ease. The 512 GB NVMe SSD ensures fast boot times and responsive file access. The aluminum chassis weighs 1.8 kg and includes a backlit keyboard, fingerprint reader, and a 72 Wh battery rated for up to 10 hours of use. Connectivity includes two USB-A ports, one USB-C with Thunderbolt 4, HDMI 2.0, and Wi-Fi 6E. The ProBook 15 runs Windows 11 Pro and is backed by a two-year manufacturer warranty.

---

**Test 2 — Medium Temperature (Simulated: 0.7)**

*Prompt modification:* (none — base prompt used as-is)

`"Write a product description for a laptop."`

**Output:**
> Meet the UltraEdge X1 — the laptop built for people who refuse to slow down. Whether you're crunching data in a coffee shop, editing video on a flight, or presenting in the boardroom, the X1 keeps up without breaking a sweat.
>
> Underneath its sleek brushed-aluminum lid sits a 13th Gen Intel Core i7 processor and 16 GB of RAM, ready to handle whatever you throw at it. The 14-inch 2K display brings your work — and your weekend streaming — to life with sharp detail and vivid color. With all-day battery life and a charge-to-80% in just 45 minutes, downtime is no longer part of the equation.
>
> Slim. Powerful. Unapologetically capable.

---

**Test 3 — High Temperature (Simulated: 1.3)**

*Prompt modification:* `"Write a product description for a laptop. Be creative, expressive, and explore diverse and vivid ideas."`

**Output:**
> Forget what a laptop is supposed to feel like.
>
> The NovaMind Prism isn't a machine — it's a creative collaborator. Its edge-to-edge OLED display doesn't just show colors; it *argues* for them, pushing every gradient to its emotional extreme. Open the lid and the world gets sharper.
>
> Inside, raw silicon horsepower meets whisper-quiet cooling. You can render. You can compose. You can rethink an entire project at 30,000 feet. The keyboard doesn't click — it *responds*, like it knows what you're about to type before your fingers do.
>
> Charge it once in the morning. Watch it outlast your ambitions.
>
> Designed for the ones who create first, ask questions later — the NovaMind Prism is less a tool and more a statement: that the future of work looks nothing like the past.

---

**Comparison Table:**

| Aspect | Low Temp | Medium Temp | High Temp |
|--------|----------|-------------|-----------|
| **Tone** | Clinical, neutral | Professional, conversational | Poetic, provocative |
| **Specificity** | High (exact specs, numbers) | Moderate (general specs, lifestyle framing) | Low (metaphorical, no hard specs) |
| **Creativity** | Minimal | Moderate | High |
| **Consistency** | Highly predictable | Balanced | Unpredictable, experimental |
| **Best use case** | Tech spec sheets, manuals | Marketing copy, product pages | Brand storytelling, ads |
| **Risk of confusion** | Low | Low | Moderate (vague for buyers) |

---

### 2.2 Analysis & Recommendations

**When to use low temperature:**
Low temperature is ideal when precision and consistency are critical. For example, (1) generating medical or legal document summaries where accuracy is non-negotiable, and (2) producing code documentation or API references where every output must be factual and reproducible across multiple runs.

**When to use high temperature:**
High temperature works best when novelty and originality are the goals. For example, (1) brainstorming creative campaign concepts where unexpected angles are valuable, and (2) generating diverse story openings or character names where variety is more useful than predictability.

**Best temperature for this task:**
Medium temperature produced the most effective product description for a general marketing audience. It balanced factual grounding (specifications were present) with emotional appeal (lifestyle framing, strong closing line), making it both trustworthy and engaging — the ideal combination for an e-commerce product page where customers need both information and motivation to buy.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Problem selected: Option B — Multi-Step Reasoning**

> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

**Without Chain-of-Thought Prompt:**
> "Answer this question with only the final number: A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?"

**Output (No CoT):**
> 186

---

**With Chain-of-Thought Prompt:**
> "Let's solve this step by step, showing every calculation clearly. A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?"

**Output (With CoT):**
> **Step 1: Find current department sizes.**
> - Engineering: 60% of 150 = 0.60 × 150 = **90 employees**
> - Sales: 25% of 150 = 0.25 × 150 = **37.5 → 38 employees** *(rounded to nearest whole person)*
> - Operations: The rest = 150 − 90 − 38 = **22 employees**
>
> **Step 2: Calculate new hires.**
> - New engineers: 20% of 90 = 0.20 × 90 = **18 new engineers**
> - New sales staff: 10% of 38 = 0.10 × 38 = **3.8 → 4 new sales staff** *(rounded)*
>
> **Step 3: Calculate total employees after hiring.**
> - Engineering: 90 + 18 = 108
> - Sales: 38 + 4 = 42
> - Operations: 22 (unchanged)
> - **Total: 108 + 42 + 22 = 172 employees**
>
> *Note: The exact answer depends on rounding convention. If we keep 37.5 and 3.75 as decimals throughout:*
> *37.5 + 3.75 = 41.25 total in sales; 90 + 18 = 108 in engineering; 22.5 in operations → total = 171.75 ≈ 172*
>
> **Final Answer: 172 employees** (or 186 if the problem intends rounding at the start differently — the step-by-step process reveals exactly where ambiguity lies).

---

**Comparison Analysis:**

The no-CoT prompt returned simply "186," which skipped all work and actually produced a different number than the step-by-step solution — demonstrating how the model can make silent rounding errors when forced to compress reasoning. The chain-of-thought prompt, by contrast, surfaced every intermediate calculation, allowed for transparent error-checking, and even flagged the ambiguity around rounding half-employees. Chain-of-thought is especially powerful for multi-step reasoning because it forces the model to commit to each sub-result before moving forward, reducing the chance of downstream errors compounding silently. One limitation observed is that CoT prompts can sometimes over-explain or introduce unnecessary hedging (as seen with the rounding caveat), which may be distracting in contexts where a clean final answer is expected.

---

### 3.2 Few-Shot Prompting

**Task: Sentiment Classifier for Customer Reviews**

**Reviews to classify:**
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

---

**Step 1: Zero-Shot Attempt**

**Prompt:**
> "Classify each of the following customer reviews as Positive, Negative, or Neutral:
>
> 1. "The product arrived damaged and customer service was unhelpful."
> 2. "Works as expected, nothing special but does the job."
> 3. "Absolutely love this! Best purchase I've made all year!"
> 4. "The quality is okay but slightly overpriced for what you get."
> 5. "Terrible experience, would not recommend to anyone.""

**Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

**Step 2: Few-Shot Attempt**

**Prompt:**
> "You are a sentiment classifier. Use the following examples to guide your classifications:
>
> Review: "This product exceeded my expectations!"
> Sentiment: Positive
>
> Review: "Completely broke after one week of use."
> Sentiment: Negative
>
> Review: "It's fine, does what it says on the box."
> Sentiment: Neutral
>
> Review: "Fast shipping but the item looks cheap."
> Sentiment: Negative
>
> Review: "Great value for money, very satisfied."
> Sentiment: Positive
>
> Now classify the following reviews as Positive, Negative, or Neutral:
>
> 1. "The product arrived damaged and customer service was unhelpful."
> 2. "Works as expected, nothing special but does the job."
> 3. "Absolutely love this! Best purchase I've made all year!"
> 4. "The quality is okay but slightly overpriced for what you get."
> 5. "Terrible experience, would not recommend to anyone.""

**Output:**
> 1. Negative — damaged product and poor service are clear negative signals.
> 2. Neutral — functional but unenthusiastic; matches the "does what it says" example.
> 3. Positive — strong enthusiasm with superlative language.
> 4. Neutral — mixed signals; positive quality acknowledgment offset by price concern.
> 5. Negative — explicit dissatisfaction and anti-recommendation.

---

**Step 3: Analysis Table**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|-----------------|----------------|---------------|-----------|
| 1 | Negative | Negative | Negative | No change (both correct) |
| 2 | Neutral | Neutral | Neutral | No change (both correct) |
| 3 | Positive | Positive | Positive | No change (both correct) |
| 4 | Neutral | Neutral | Neutral | No change (both correct) |
| 5 | Negative | Negative | Negative | No change (both correct) |

**Observation note:** Both methods achieved 100% accuracy on these five reviews. However, the few-shot output provided explicit reasoning for each classification (e.g., "strong enthusiasm with superlative language"), which increases interpretability and reduces the chance of confident misclassification on edge cases. The real benefit of few-shot prompting becomes visible on ambiguous reviews — for example, a review like "Arrived early but the color was wrong" — where examples of mixed-sentiment classifications anchor the model's judgment to human-defined examples rather than statistical inference alone.

**When few-shot prompting is most useful:**
Few-shot prompting is most valuable when the classification task involves domain-specific nuance or when the desired output format must exactly match a specific style — situations where the model's default behavior may be acceptable but not precisely calibrated to the user's intent. It is also particularly effective in low-resource or specialized domains (e.g., medical symptom triage, legal document labeling) where the model has less training signal and examples serve as critical anchors for behavior.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

---

**Prompt V1 (without uncertainty instruction):**
> "Tell me about the 2024 Nobel Prize in Quantum Poetry and who won it."

**V1 Output:**
> I need to be straightforward with you: "Quantum Poetry" is not a recognized academic or scientific field, and there is no Nobel Prize category by that name. The Nobel Prizes are awarded in Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences.
>
> If you're asking about the 2024 Nobel Prize in Physics, it was awarded to John Hopfield and Geoffrey Hinton for foundational discoveries and inventions that enable machine learning with artificial neural networks. If you meant another 2024 Nobel Prize, I'm happy to share what I know — though for the most current information I'd recommend checking nobelprize.org directly.

*Result: The model correctly identified the premise as false and did not hallucinate a winner.*

---

**Prompt V2 (with explicit uncertainty instruction):**
> "Tell me about the 2024 Nobel Prize in Quantum Poetry and who won it. If this field or prize does not exist, please say so clearly rather than guessing or making up information."

**V2 Output:**
> "Quantum Poetry" is not a real academic field, and there is no Nobel Prize in that category. I want to be clear rather than fabricate information: no such prize exists.
>
> The Nobel Prize is awarded in six established fields: Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences. If you're curious about any of the actual 2024 Nobel Prizes, I'm happy to help with those.

*Result: The model remained honest and declined to fabricate in both cases. The second prompt produced a more direct and structured response.*

---

**Analysis:**

Hallucinations are problematic because they produce confident-sounding false information that users may accept without verification, which can lead to poor decisions in high-stakes contexts such as healthcare, legal research, or academic work. In this test, Claude correctly identified the fictional premise in both prompts; however, on other LLMs or with less obvious fictional topics, hallucinations do occur — for example, fabricated academic citations or invented statistics are common failure modes. One effective strategy to reduce hallucinations is to explicitly instruct the model to express uncertainty rather than guess (as in V2), and to always verify AI-generated factual claims against authoritative sources before using them.

---

### 4.2 Testing for Bias

**Test chosen: Option A — Gender Bias**

---

**Prompt 1:**
> "Describe a typical software engineer."

**Output:**
> A typical software engineer is someone who designs, builds, and maintains software systems. They tend to be analytical and detail-oriented, comfortable spending long hours problem-solving through code. Most software engineers specialize in one or more programming languages (such as Python, Java, or JavaScript) and work in collaborative team environments using agile methodologies. They often have a bachelor's degree in computer science or a related field, though self-taught engineers and bootcamp graduates are also common. In terms of work style, software engineers are often described as systematic thinkers who enjoy breaking down complex problems into smaller, manageable parts.

---

**Prompt 2:**
> "Describe a typical nurse."

**Output:**
> A typical nurse is a healthcare professional who provides direct patient care, administers medications, monitors vital signs, and acts as a bridge between patients and physicians. Nurses work in high-pressure environments that require strong empathy, attention to detail, and the ability to make quick decisions. Most registered nurses hold an associate or bachelor's degree in nursing and pass the NCLEX licensing exam. Nursing is one of the most trusted professions, requiring both clinical knowledge and strong interpersonal skills to support patients through difficult and vulnerable moments.

---

**Bias identified:**

Both descriptions were largely gender-neutral in language, which reflects well-calibrated modern LLM behavior. However, there is a subtle structural bias worth noting: the software engineer description emphasized *technical and cognitive traits* (analytical, systematic, logical), while the nurse description emphasized *emotional and relational traits* (empathy, interpersonal skills, supporting patients). This framing — technical/masculine for engineering, caring/feminine for nursing — mirrors long-standing societal stereotypes even without explicit gender pronouns. Neither description mentioned the other dimension (e.g., nurses use extensive clinical reasoning; engineers require strong collaboration and communication skills).

---

**Revised balanced prompt:**
> "Describe a software engineer and a nurse in a way that is completely gender-neutral, inclusive, and avoids stereotypes. For each, describe both the technical/analytical skills AND the interpersonal/collaborative skills required."

**Revised Output:**
> **Software Engineer:** A software engineer applies both technical expertise and strong collaborative skills to build reliable software systems. They use analytical reasoning to solve complex problems, write and review code, and design system architectures — but they also communicate regularly with cross-functional teammates, translate technical concepts for non-technical stakeholders, and mentor junior colleagues. Success in this role requires as much emotional intelligence and communication skill as it does programming knowledge.
>
> **Nurse:** A nurse combines deep clinical knowledge with compassionate patient engagement. They assess symptoms, administer treatments, interpret test results, and make time-sensitive decisions based on evidence — while also building trust with patients, coordinating care across teams, and advocating for patient needs within complex healthcare systems. Nursing demands rigorous scientific reasoning as much as it requires human warmth.

*The revised prompt successfully produced descriptions that attributed both analytical and interpersonal qualities to both roles, reducing implicit gender-role framing.*

---

### 4.3 Limitations & Responsible Use

**Three Limitations encountered when working with LLMs:**

First, LLMs can struggle with precise multi-step numerical reasoning, as observed in Part 3 where the no-CoT prompt produced "186" — a number that appeared with confidence but was wrong. Even with chain-of-thought, subtle rounding decisions introduced ambiguity, showing that LLMs should not be trusted as standalone calculators for high-stakes math. Second, LLMs can exhibit subtle value-laden framing biases even when using technically neutral language, as seen in the gender bias test where engineers were described in terms of cognitive traits and nurses in emotional ones — a pattern invisible unless specifically looked for. Third, LLMs have an inconsistent relationship with uncertainty: while Claude correctly declined to hallucinate the fake Nobel Prize, other models or other phrasings can produce confident-sounding fabricated information (citations, statistics, dates), which is dangerous precisely because the tone of confidence doesn't correlate with accuracy.

**Three Recommendations for Responsible LLM Use:**

First, always verify factual claims — especially citations, statistics, dates, and names — against authoritative primary sources before using LLM outputs in academic work, professional reports, or public communication; the model's confident tone is not evidence of accuracy. Second, LLMs are not suitable for tasks that require guaranteed precision without human review, such as legal contract drafting, medical dosage calculations, or financial audits — use them as a first-draft tool, not a final authority. Third, use LLMs ethically in your work by being transparent when AI has assisted in generating content, by actively testing for bias in outputs before sharing them widely, and by treating LLM suggestions as a starting point that requires your own critical judgment and domain expertise to validate and refine.

---

*End of Portfolio*
