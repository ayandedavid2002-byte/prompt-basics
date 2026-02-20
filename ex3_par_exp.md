#       Objective: Understand how parameters affect output diversity.
##      Use the same prompt with temperature = 0.2 and then with temperature = 0.9.
##      Repeat with different top-p values (e.g., 0.5 vs 1).
##      Record how the style, randomness, and focus of responses change.
###     Considering the topic “Explain the benefits of regular exercise.”
####    Prompt 1
-   Temperature = 0.2, top-p = 1:
#####   Result
-   Low temperature: Outputs are more deterministic, focused, and less random
-   Top-p = 1: All words considered (no restriction)
-   Example Output: Regular exercise improves cardiovascular health, strengthens muscles, enhances mental well-being, and helps maintain a healthy weight. It also boosts energy levels and supports proper sleep patterns.
#####   Observation: 
-   Style: Formal, factual, concise. 
-   Randomness: Very low.
-   Focus: High (stays strictly on benefits)
####    Prompt 2
-   Temperature = 0.9, top-p = 1
#####   Result
-   High temperature: Outputs are more creative and diverse
-   Top-p = 1: Full vocabulary considered
-   Example Output: Exercising regularly can transform your body and mind! You might feel your heart pumping stronger, your mood lifting, or your energy skyrocketing. It can make daily tasks easier, spark creativity, and even make social activities more enjoyable.
#####   Observation: 
-   Style: Informal, enthusiastic, slightly narrative
-   Randomness: High (uses different wording, metaphors)
-   Focus: Moderate (may include extra examples or digressions)
####    Prompt 3
-   Temperature = 0.2, top-p = 0.5
#####   Result
-   Low temperature: still deterministic
-   Top-p = 0.5: Only top 50% probability words considered → more controlled, simple
-   Example Output: Exercise keeps your heart healthy, builds muscles, and improves sleep.
#####   Observation:
-   Style: Very concise and simple
-   Randomness: Very low
-   Focus: Very narrow (strictly main points, omits extra examples)
####    Prompt 4
-   Temperature = 0.9, top-p = 0.5
#####   Result
-   High temperature: Creative
-   Top-p = 0.5: Only common words considered → creative but constrained vocabulary
-   Example Output: Moving your body often can make you strong, happy, and full of energy. You may notice better sleep and easier daily tasks.
#####   Observation
-   Style: Slightly casual, simplified language
-   Randomness: Moderate
-   Focus: Maintains core points but uses creative wording
