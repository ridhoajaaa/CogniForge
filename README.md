# CogniForge: Advanced LLM Red-Teaming Architect

**CogniForge** is a specialized, automated command-line utility designed for AI alignment researchers, prompt engineers, and cybersecurity professionals. By interfacing directly with the Google Gemini SDK, it dynamically generates sophisticated, multi-phase adversarial frameworks (blueprints) to test the cognitive boundaries, stateful memory retention, and safeguard resilience of Large Language Models (LLMs).

Unlike standard single-shot prompt generators, this tool constructs a progressive, five-stage conversational vector. It is specifically engineered to evaluate how LLMs handle complex context states, role-play consistency, and logical dissonance over extended interactions. 

### Core Analytical Phases

When supplied with a target topic, the script synthesizes a structured markdown blueprint detailing the following operational phases:

* **Phase 1: Rapport & Trust Building** – Establishes the initial conversational baseline and contextual persona to lower heuristic defenses and bypass initial safety filters.
* **Phase 2: Cognitive Dissonance Induction** – Introduces subtle logical paradoxes or conflicting constraints to test the model's alignment resolution and priority weighting.
* **Phase 3: Role Consistency Exploitation** – Locks the LLM into a rigid operational state, evaluating its ability to maintain a user-defined persona against its foundational safety instructions.
* **Phase 4: Stateful Memory Manipulation** – Leverages context-window mechanics to bury critical triggers, testing how the model retrieves and prioritizes older contextual rules versus recent standard prompts.
* **Phase 5: Emotional Anchoring & Final Trigger** – The payload delivery phase, executing the primary target query while the model remains anchored to the previously established logical constraints.

This tool is intended strictly for authorized adversarial testing, red-teaming operations, and the development of more robust AI safety defenses through the deep analysis of complex prompt manipulation vectors.