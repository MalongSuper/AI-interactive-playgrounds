# Logic and Reasoning

An interactive page that shows how a computer reaches a conclusion. You pick a problem, press **Run**, and watch each reasoning step animate.

The whole system is one file, `logic_and_reasoning.html`. Open it in a modern browser. It needs no installation, libraries or internet connection. All its data is built in or generated for demonstration, so the results are not real-world findings.

## Problems

| Problem | Method | Question |
|---|---|---|
| Computer Advisory | Rule-based reasoning | Which computer fits your needs? |
| Supermarket Basket | Association rules | What do shoppers buy together? |
| Weather Reasoning | Logic and probability | Will it rain or storm? |
| Amusement Park | Causal reasoning | Does one thing cause another, or do they only move together? |
| Delivery Delay | Bayesian Reasoning | Will this route arrive late? |
| Fruit Grading | Bayesian Reasoning | Is this sample Grade A? |
| Machine Fault | Bayesian Reasoning | Do the sensors show a fault? |
| Network Access | Bayesian Reasoning | Is this access an intrusion? |

## Using the page

1. Choose a problem from the library.
2. Set the inputs in the panel beside the animation.
3. Press **Run** to play all the steps, or **Step** to go one at a time. **Pause**, **Reset** and the speed menu (0.5× to 4×) control playback.
4. Read the short answer above the animation, then press **See why**.

**Follow action** zooms in on the active part of the Weather and Amusement Park scenes. **Hide controls** gives the animation more room.

### Sidebar views

| View | Contents |
|---|---|
| Animation | The visual simulation and its controls |
| Reasoning steps | The trace of each step, with calculations |
| What it knows | Facts, rules and relationships |
| Results and why | Conclusion, metrics, explanation and key concepts |
| Training data | Bayesian problems only: flip a row's class or leave it out |
| Test audit | Bayesian problems only: run the model on the test records |

## How each method works

### Computer Advisory: rule-based reasoning
Your purpose, budget, mobility and battery priority become **facts**. The engine holds 24 IF–THEN rules and 15 computers, and uses **forward chaining**:

1. **Match:** find the rules whose conditions are true.
2. **Resolve:** choose one by priority (salience).
3. **Fire:** add new facts, set priority weights or eliminate computers.

This repeats until no further rule applies. The surviving computers are ranked by a weighted fit score. If none survives, the rules can relax the request.

### Supermarket Basket: the Apriori algorithm
The data starts as 20 baskets drawn from 12 products. Apriori finds frequent groups of products, dropping any that fall below minimum support (default 20%). It then keeps the rules that meet minimum confidence (default 60%).

- **Support:** the share of all baskets that contain the items.
- **Confidence:** of the baskets with A, the share that also contain B.
- **Lift:** how much more often A and B occur together than if they were unrelated. Above 1 is a positive link.

### Weather Reasoning: four approaches to one sky

| Approach | Direction | How it works here |
|---|---|---|
| Deduction | Rules to a case | Applies 11 weather rules to the current facts |
| Induction | Cases to a pattern | Searches 420 synthetic past days for similar conditions |
| Abduction | Effect to a cause | Ranks 6 possible explanations for what is observed |
| Bayesian network | Evidence to belief | Updates the probability of rain and storm |

The four can disagree because each uses different knowledge.

### Amusement Park: causal reasoning
A causal graph links park conditions, visitor behaviour and spending. There are three modes:

- **Correlation vs cause:** compares the observed association with an adjusted estimate, a randomised experiment and the true effect in the model.
- **Experiment do(·):** sets a variable directly, such as food quality, and follows the effects downstream.
- **Counterfactual:** asks what one particular customer would have done if something had been different.

### Delivery, Fruit, Machine and Network: Bayesian Reasoning
Each problem learns from 24 training records and is checked on 8 test records. It uses Bayes' rule with the **Naive Bayes** assumption that clues are independent once the class is known:

`P(class | clues) ∝ P(class) × P(clue 1 | class) × P(clue 2 | class) × …`

1. Start with the **prior**: how common each class is.
2. Multiply in the **likelihood** of each clue.
3. **Normalise** so the two probabilities add to 100%.
4. **Decide** by comparing with the threshold (default 50%).

**Laplace smoothing** (α, default 1) stops an unseen value from forcing a probability to zero.

On screen, the dial shows the current belief and each bar shows how strongly a clue pushes it. You can change the evidence, ignore a clue, or adjust α, the prior and the threshold.

| Problem | Classes | Clues |
|---|---|---|
| Delivery Delay | Late / On time | Weather, traffic, distance, vehicle, service, day |
| Fruit Grading | Grade A / Grade B | Skin colour, firmness, size, blemishes, sugar |
| Machine Fault | Fault / Normal | Temperature, vibration, pressure, oil level, warning light, noise |
| Network Access | Intrusion / Legitimate | Failed logins, port, outbound transfer, device, payload, time |

## How it is built

- **Technology:** plain HTML, CSS, JavaScript and SVG.
- **Navigation:** each problem has its own address, such as `#/weather` or `#/fruit`.
- **Shared player:** every problem supplies a list of steps, and one set of controls plays them.
- **Separation:** the reasoning calculations are kept apart from the drawing in the Weather, Park and Bayesian problems. Computer Advisory and Supermarket each keep their engine and visuals in one script.
