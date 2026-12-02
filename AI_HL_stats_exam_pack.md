# AI HL Statistics: Friday exam pack (Ch 13 & 14)

Both mocks are 56 marks in 60 min, so you get about **1 minute per mark**. Every mock question is one of
**6 question types**. If you learn those 6 well, you've covered the exam.

---

## PART 1: The 6 question types (what to recognise → what to do → where marks are lost)

### 1. Normal distribution, X ~ N(μ, σ²)
- **Spot it:** continuous measurements (weight, resistance, distance).
- **Forward (probability):** normalcdf(lower, upper, μ, σ).
- **Backward (find x):** invNorm(area to the LEFT, μ, σ).
- **Unknown μ or σ:** use z = (x − μ)/σ, with z = invNorm(area, 0, 1). *Mock 2 Q1a:* P(X<48)=0.2 → z = −0.8416 → μ = 48 + 0.8416·3 = **50.5**.
- **Sketch [2 marks]:** a bell curve with **μ labelled in the centre**, the **x-values labelled** on the axis, and the **correct region shaded**. Leave out any of these and you lose a mark.
- **TRAP:** "variance 0.5²" means σ = **0.5**. Always enter σ, never σ².
- **"Expected number" = n × p.** (80 × 0.0548 = 4.38)

### 2. Binomial, X ~ B(n, p)
- **Spot it:** fixed number of trials, each one a success or a failure, same p each time, independent.
- **The classic IB chain:** get p from a Normal or Poisson part first, then use it in a Binomial.
  *e.g. P(cat > 4.62 kg) = 0.395 → 10 cats → B(10, 0.395).*
- E(X) = np, Var(X) = np(1−p). These are in the formula booklet, so use them.
- **TRAP, "at least":** P(X ≥ k) = 1 − P(X ≤ k−1). Write this step down: it earns method marks.
- **"Least n such that…":** use a table on the GDC. Write down **both** values on either side of the boundary
  (e.g. n=19 → 0.891, n=20 → 0.907, so n = 20).

### 3. Poisson, X ~ Po(λ)
- **Spot it:** "rate", "per hour/month/shift", events happening at random.
- **SCALE λ to the interval asked about:** 7.2/hour → 1.2 per 10 min. 3.1/month → 9.3 per 3 months.
- **Independent Poissons add up:** Po(a) + Po(b) = Po(a+b). (chat + phone; Bill + n babies → λ = 3.1 + 2.1n)
- Mean = variance = λ. If a question asks "why is Poisson suitable?", say the events are random and independent, occur at a constant rate, and mean ≈ variance.
- **TRAP:** "during the first and third month ONLY" = (visits in month 1) × (0 visits in month 2) × (visits in month 3).

### 4. Conditional probability / Bayes (mixes up the distributions)
- **Spot it:** "given that", "find the probability it came from…".
- **Always draw a tree.** P(B | event) = P(B and event) / P(event).
- *Mock 1 Q1e:* P(F | >4.7) = 0.5·0.328 / (0.5·0.328 + 0.5·0.997) = **0.248**.

### 5. χ² goodness of fit
- **H₀:** "the data **can be modelled by** [named distribution with its parameters]". **H₁:** "it cannot be".
- Expected = total × probability from the model. **The expected values must add up to the total**, so check this.
- **df = (number of categories) − 1 − (number of parameters estimated from the data).**
- If any expected value is < 5, **combine** that class with its neighbour (and recalculate df).
- GDC: χ² GOF test → p-value.
- Largest contribution = the largest (O−E)²/E.

### 6. Hypothesis tests on means and on Poisson/Binomial data
**t-test (2 samples):**
- H₀: μ₁ = μ₂. H₁: μ₁ > μ₂ (one-tailed: "heavier", "faster", "improves") **or** μ₁ ≠ μ₂ (two-tailed: "different").
- **Read the wording carefully. It decides one-tailed vs two-tailed, and examiners test this.**
  *Mock 2 Q4d:* the researcher's 0.0309 is the one-tailed p-value. "Different" needs a two-tailed test, so p = 0.0618 > 0.05 → do NOT reject.
- **Pooled = YES** if the question says the population variances are equal (or the IB default for this test). Assumption to state: **both populations are normally distributed**.

**Poisson/Binomial test (discrete):**
- Scale λ to the whole sample period first (22/hour × 5 hours → λ = 110).
- **Critical region:** the most extreme values whose total probability is **≤ α**. On the GDC, check the values near the boundary:
  P(X≥128)=0.0502 ✗, P(X≥129)=0.0415 ✓, so the CR is X ≥ 129.
- **P(Type I error) = the ACTUAL probability of the critical region (0.0415), NOT 5%.** This is the most common mistake.
- Type I = rejecting H₀ when it is true. Type II = not rejecting H₀ when it is false.

**The conclusion sentence (2 marks, the same every time):**
> "Since p = 0.0706 > 0.05, we **do not reject H₀**. There is insufficient evidence that [context]."
- The phrase is **"do not reject"**. Never write "accept H₀".
- **Always include the context** (bicycles, rabbits, coffees). A conclusion without context loses a mark.

---

## PART 2: HP Prime (check tonight, don't assume)
Run through every one of these **on your calculator this afternoon**, using the mock numbers below, until the answers match.
- Probability: Toolbox → Math → Probability → Density / Cumulative / Inverse
  (`NORMALD_CDF`, `NORMALD_ICDF`, `BINOMIAL`, `BINOMIAL_CDF`, `POISSON`, `POISSON_CDF`). Check the order of the arguments: on the HP Prime, the parameters usually come **before** x.
- Tests: **Inference app** → Hypothesis test → 2-sample T-test (look for the **Pooled** option and the alternative <, ≠, >) and χ² GOF.
- Tables for "least n": Function app with the cdf as F1(X), then the Num view.
- If you can't find a menu by Thursday night, ask your teacher Friday morning. Don't find out in the exam.

---

## PART 3: Two-afternoon plan

**Afternoon 1 (today), ~3 h: Distributions (types 1–4)**
| Time | Task |
|---|---|
| 20 min | Read Part 1, types 1–4. Set up and test all the GDC probability commands (Part 2). |
| 60 min | Do **Mock 1 Q1 + Q2** and **Mock 2 Q1 + Q2** untimed. Check every answer against Part 4 **after each question**, not at the end. |
| 10 min | Break. |
| 45 min | Redo from scratch **only the parts you got wrong**. Write each mistake as a one-line rule (e.g. "I entered σ²"). |
| 30 min | Textbook Ch 13: 1 mixed review exercise, *only* question types where you went wrong. |

**Afternoon 2 (tomorrow), ~3 h: Tests (types 5–6) + full mock**
| Time | Task |
|---|---|
| 15 min | Reread your list of mistakes from Day 1. |
| 60 min | Mock 1 Q3–Q5 and Mock 2 Q3–Q5, untimed. Check after each one. Learn the conclusion template by heart. |
| 15 min | Break. |
| 60 min | **Timed run:** a textbook Ch 14 review set or past-paper questions, 1 min per mark, no notes. |
| 30 min | Mark it. Write your final half-page cheat list: traps + GDC menus. Read it Friday morning. Nothing new on Friday. |

**Rule:** don't spend more than 15 min reading notes at any one time. You improve by doing questions and correcting
them, not by rereading.

---

## PART 4: Answers (don't look until you've tried the question)

### Mock 1 (Yago school)
**Q1** (b) 0.673 (c) P = 0.0548 → 4.38 cats (d)(i) p = 0.395, P(N=1) = 0.0430 (ii) Var = 2.39 (e) 0.248
**Q2** (a) 0.173 (b)(i) Po(9.3): 0.0799 (ii) 0.0411 (c) p₀ = e^(−3.1) = 0.04505 → B(12, p₀), P = 0.0133
(d) λ = 3.1 + 2.1n; n = 10 → 0.137, n = 11 → 0.253, so **11 babies + Bill = 12 magpies**
**Q3** (a)(i) 0.0151 (ii) 0.0228 (b)(i) 451.7 (ii) 510.5 (c) H₀: the distances can be modelled by N(6.76, 0.12²); H₁: they cannot
(d) df = 3, p = 0.0706 (e) 0.0706 > 0.05 → do not reject H₀: insufficient evidence that the normal model is unsuitable
**Q4** (a) H₀: μ_C = μ_S, H₁: μ_C > μ_S (b) p = 0.0408 (pooled, one-tailed) (c) 0.0408 < 0.05 → reject H₀: there is evidence that chinchillas are heavier
**Q5** (a) H₀: λ = 110 (per 5 h), H₁: λ > 110 (b) CR is X ≥ 129, P(Type I) = 0.0415
(c) P(X ≥ 126) = 0.0721 > 0.05, and 126 is not in the CR → do not reject: insufficient evidence that sales increased

### Mock 2 (Version 3)
**Q1** (a) 50.5 Ω (c) p_A = 0.1587 → P(≥2) = 0.121; p_B = 0.2 → P(≥2) = 0.181
(d) 0.35·0.181 / (0.35·0.181 + 0.65·0.121) = 0.446 (e) p = 0.65·0.1587 + 0.35·0.2 = 0.1731 → E = 2.08, Var = 1.72
**Q2** (a) Po(1.2): 0.217 (b) Po(3.0), P(≥5) = 0.185 (c) Po(2.4)=0 × Po(3.6)≥3 → 0.0633
(d) B(6, 0.185), P(≤1) = 0.693 (e) n = 19 → 0.891, n = 20 → 0.907, so **20**
**Q3** (a) 31.1, 82.9, 82.9, 36.9, 6.14 (b) H₀: the number of successes ~ B(4, 0.4); H₁: it does not; df = 4
(c) p = 0.0190 (d) reject at 5% (0.019 < 0.05), do not reject at 1% (0.019 > 0.01) (e) 4 successes (contribution 7.65)
**Q4** (a) both populations normally distributed (b) H₀: μ_P = μ_Q, H₁: μ_P ≠ μ_Q (c) p = 0.0618
(d) they used a one-tailed test (0.0309 = half of the two-tailed p); 0.0618 > 0.05 → do not reject H₀
**Q5** (a) H₀: λ = 3.4 per shift, H₁: λ < 3.4 (X ~ Po(13.6) under H₀)
(b) P(X ≤ 7) = 0.0393 ≤ 0.05 ✓, P(X ≤ 8) = 0.0753 > 0.05 ✗ → **Rule A** (c) 0.0393
(d) p = P(X ≤ 8) = 0.0753 > 0.05 → do not reject: insufficient evidence that the procedure reduces defects
