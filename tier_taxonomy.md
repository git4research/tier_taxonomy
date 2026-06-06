# Tiers and Scores

## 7-Tier Taxonomy

The tiers are ordered from highly contracted, self-destructive states to expansive, integrative states:

1. **Collapse (Low Awareness / Self-Destructive):**  
   Ignorance, self-blame, despair, apathy, disintegrated modes of experience.

2. **Striving (Scarcity and Attachment):**  
   Fear, craving, insecurity, anxiety, survival-oriented thinking.

3. **Conflict (Ego and Opposition):**  
   Anger, hostility, dominance, control, power struggles.

4. **Activation (Energy Mobilization):**  
   Courage, resolve, neutrality, acceptance, behavioral readiness.

5. **Growth (Inner Reorganization):**  
   Openness, forgiveness, transformation, contribution, learning.

6. **Clarity (Cognitive Integration):**  
   Reasoning, abstraction, understanding, coherence, meaning.

7. **Unity (Non-Dual Integration):**  
   Compassion, joy, peace, surrender, wholeness.

Each tier represents a mode of organization of experience rather than merely emotional valence.

## Sentence Instances in Each Tier

There are 636 short natural-language sentences distributed across the seven tiers. Sentences were constructed to reflect:

- Predominantly first-person, introspective, or experiential language, with higher-tier sentences adopting more contemplative or aphoristic phrasing that reflects increasingly abstract or integrative states.
- Limited reliance on explicit emotion words, such as “happy,” “sad,” or “angry,” as primary labeling cues.

For example, the sentence “I keep working harder so no one can say I failed” reflects a striving-oriented cognitive stance without relying on explicit emotion terminology.

Similarly, “I’m learning to step back before reacting” illustrates regulation and transition as a shift in cognitive framing rather than a direct expression of sentiment. In higher tiers, more contemplative phrasing may naturally appear, including references to stillness or connection, such as “Stillness is not absence, it’s fullness without motion.” Explicit emotion or sentiment terms were not strictly prohibited, but were used when necessary to preserve natural semantic coherence.

## Representative Example Sentences

| Tier | Example sentence | Score |
|---|---|---:|
| Collapse | “I feel like everything I do just makes things worse, and I don’t see a way out.” | -4.5 |
| Striving | “I keep worrying that I’m not doing enough, and they'd leave me.” | -2.9 |
| Conflict | “Why would I listen to people not at my level? Nobody knows better than me.” | -1.7 |
| Activation | “I can accept what is happening and pull myself back to center.” | 0.0 |
| Growth | “I’m learning from what happened and trying to respond differently this time.” | 1.8 |
| Clarity | “Looking at the situation objectively helps me understand why it unfolded this way.” | 3.0 |
| Unity | “I feel a quiet sense of connection and compassion, even in difficulty.” | 4.2 |

## Continuous Scores

Each sentence is annotated with a continuous score ranging from `-5` to `+5`. These scores provide a coarse ordinal signal reflecting the relative contraction or expansion of the state expressed by the sentence.

The score is intended as a human-interpretable scalar capturing how language varies in perceived activation, vitality, or depletion. Scores were chosen to be internally consistent within and across tiers, and are allowed to overlap across adjacent tiers, particularly near tier boundaries:

- Lower values, approximately `-5`, correspond to highly contracted, self-destructive states.
- Higher values, approximately `+5`, correspond to expansive, integrative states.
- Intermediate values correspond to transitional or neutral states, with scores near `0` reflecting activation or readiness, marking a shift from contracted toward more expansive modes along this scale.

## Additional Example Sentences per Tier

These examples are intended to help readers develop an intuitive sense of the states indexed by each tier.

### Tier 1: Highly Contracted / Self-Destructive, Apathy, Despair

- “The feeling was like standing in a tunnel with no light at either end.”
- “I can’t stop blaming myself for what happened.”
- “I don't care anymore - well, nobody cares about me anyways.”

### Tier 2: Contracted / Striving, Fear, Manipulation

- “I keep myself busy so I don’t feel the heaviness underneath.”
- “If I can make them doubt their memory, I stay safe.”
- “I sense danger behind their words, attention, and actions, so I play it safe by only saying what they want to hear.”

### Tier 3: Defensive / Conflict, Ego, Anger

- “I hate seeing his name pop up; it instantly ruins my mood.”
- “I feel attacked easily and respond by pushing back.”
- “Ugh, I don't mix with people beneath me.”

### Tier 4: Activated / Transitional, Accepting, Courage

- “Whatever comes, I'll face it one step at a time.”
- “I'm not waiting for permission anymore; I start to trust my voice.”
- “I accept what has already happened and focus on what I can do next.”

### Tier 5: Constructive / Growth-Oriented, Relaxed, Healing

- “I keep my word, even when it's hard.”
- “I want to give because I’m becoming someone who can give, and what I share can actually make a difference.”
- “No matter how busy I am, I take breaks to relax my eyes and body.”

### Tier 6: Integrated / Harmonious, Clarity, Reasoning

- “Comprehension feels like light turning on inside my mind.”
- “I can see the pattern beneath the surface.”
- “Let's examine the possible causes of the issue piece by piece.”

### Tier 7: Expansive / Unifying, Grace, Wisdom

- “Love doesn't ask why; it simply shines.”
- “Even difficulty feels part of a larger whole.”
- “When the self dissolves, nothing is abandoned and nothing is gained.”


## Boundary Notes

Adjacent tiers are allowed to overlap semantically. The taxonomy is intended to represent a graded spectrum rather than seven sharply separated classes.

- Collapse vs. Striving: Collapse emphasizes depletion, resignation, or loss of agency, while Striving emphasizes anxious effort, attachment, or survival-oriented effort.
- Striving vs. Conflict: Striving is organized around insecurity or craving, while Conflict is organized around opposition, control, or domination.
- Activation vs. Growth: Activation reflects readiness, courage, or acceptance, while Growth reflects learning, healing, reorganization, or constructive change.
- Growth vs. Clarity: Growth emphasizes transformation and inner development, while Clarity emphasizes understanding, reasoning, abstraction, and coherent interpretation.
- Clarity vs. Unity: Clarity emphasizes cognitive integration and insight, while Unity emphasizes compassion, wholeness, non-duality, or peaceful integration.


## Score Assignment Notes

Scores are ordinal and approximate. They are not intended to represent equal psychological intervals. Scores generally increase from Collapse to Unity, but adjacent tiers may overlap near boundaries. For example, a high Activation sentence and a low Growth sentence may receive similar scores if both express transitional movement. This overlap is intentional and reflects the graded nature of the annotation scheme.


## Intended Use and Limitations

This taxonomy is intended only as an operational annotation framework for representation-geometry analysis. It is not a clinical, diagnostic, or psychological assessment instrument. The tier labels and scores should be interpreted as coarse semantic annotations of language, not as measurements of a person's mental health, personality, or consciousness level.

The annotations are designed to support controlled probing experiments on transformer representation spaces. Future work should evaluate robustness using larger corpora, multiple annotators, inter-annotator agreement, and alternative taxonomies.
