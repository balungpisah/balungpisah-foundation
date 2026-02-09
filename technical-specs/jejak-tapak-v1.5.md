# WHITE PAPER

# THE MARKOV CREDENTIAL ENGINE

**Version 1.5**

*Core Infrastructure for Decentralized Reputation and Work-Based Credibility*

**BALUNGPISAH**

February 2026

---

## Table of Contents

1. Executive Summary
2. Problem Statement
3. Reputation Architecture
   - 3.1 Dual-Layer Scoring
   - 3.2 Reputation as Flow
   - 3.3 Visibility Model
4. Domain Anchoring (ESCO)
   - 4.1 The ESCO Framework
   - 4.2 ESCO-ID: Indonesian Extension
   - 4.3 Transferability Coefficient
   - 4.4 The Four Pillars (MVP)
5. Trust Dynamics
   - 5.1 Earning Reputation
   - 5.1.1 Contribution Type Taxonomy
   - 5.2 Decay Mechanics
   - 5.3 Vouch System
   - 5.3.1 Identity Verification Tiers
   - 5.3.2 Vouch Behaviors
   - 5.4 Difficulty Weighting
   - 5.5 Vouch Lifecycle Protocol
   - 5.6 Problem Lifecycle
   - 5.7 Platform Behaviors
6. The Slashing Protocol
   - 6.1 Slash Trigger Conditions
   - 6.2 Verifier's Liability
   - 6.3 Recursive Penalty Formula
   - 6.4 Judgment Accuracy Score
   - 6.5 Cascade Algorithm
7. Genesis Layer
   - 7.1 Genesis Porting Map
   - 7.2 Triangulation Rule
   - 7.3 Sunset Protocol
   - 7.4 Local Context (Matan Genesis)
8. Governance
   - 8.1 Stochastic Jury
   - 8.2 Novice On-Ramps
   - 8.3 Recovery Path
     - 8.3.1 Mentorship Tax
   - 8.4 Sincere Disagreement Protocol
   - 8.5 Cross-Pillar Arbitration
   - 8.6 Account Termination Protocol
9. Attack Vectors & Defenses
10. The Burn Mechanism
    - 10.1 Collective Accountability
    - 10.2 Global Difficulty Floor
    - 10.3 GDF Decay
    - 10.4 Game Theory Implications
    - 10.5 GDF Weather Report
    - 10.6 Weather Heroes
11. Composability Framework
    - 11.1 Design Principle
    - 11.2 Target Abstraction
    - 11.3 Composability Benefits
    - 11.4 Application Composition Examples
12. Technical Architecture
    - 12.1 Tandang Skill API
    - 12.2 Adversarial Simulation Framework
    - 12.3 Event Finality & Deterministic Epochs
13. Output Layer
14. Parameters Summary

---

## 1. Executive Summary

Current reputation systems are plagued by Sybil attacks (bots), "insider" bias (orang dalam), and static point-accumulation that rewards early-movers regardless of continued contribution.

The Markov Credential Engine solves these issues by treating reputation not as a static balance, but as a fluid flow through a trust graph. Utilizing Markov Chain logic similar to Google's PageRank, it creates a system where:

- Credibility must be earned through verified work
- Reputation must be maintained through continued activity
- Trust is protected through rigorous "Skin in the Game" vouching mechanics
- Bad actors are penalized through cascading accountability

The engine anchors all competence to the **ESCO** (European Skills, Competences, Qualifications and Occupations) taxonomy with custom Indonesian extensions (**ESCO-ID**), enabling global interoperability while preserving local context and preventing "Halo Effect" corruption across domains.

---

## 2. Problem Statement

Existing reputation systems fail in predictable ways:

| Problem | Consequence |
|---------|-------------|
| **Sybil Attacks** | Bots and fake accounts flood the system with noise |
| **Insider Bias** | "Orang dalam" beats actual competence |
| **Static Accumulation** | Early movers become permanent incumbents regardless of activity |
| **Halo Effect** | Reputation in one domain incorrectly transfers to unrelated domains |
| **No Accountability** | Bad vouches have no consequences; judgment quality is untracked |

The Markov Credential Engine addresses each of these through mathematical guarantees and game-theoretic incentives.

---

## 3. Reputation Architecture

### 3.1 Dual-Layer Scoring

The engine utilizes a dual-layer scoring system to separate "humanity" from "skill."

| Layer | Measures | Decay |
|-------|----------|-------|
| **Integrity (I)** | "Are you a real, honest human?" | None (unless fraud) |
| **Competence (C)** | "Can you solve problems in this domain?" | 90-day half-life |

A world-class coder (High Tech Competence) who starts giving medical advice has high Integrity (not a bot) but zero Medical Competence (don't trust the advice).

### 3.2 Reputation as Flow

Unlike traditional point systems, reputation in the Markov engine is calculated as the stationary distribution of a modified PageRank algorithm over the trust graph.

**Power Iteration:**

```
r_new = α × P × r_old + (1 - α) × teleport
```

Where:
- **r** = reputation vector (one entry per user, sums to 1.0)
- **P** = column-stochastic transition matrix derived from vouch weights
  - Each column j is normalized: P_ij = w(j→i) / Σ_k w(j→k)
  - If user j has no outgoing vouches (dangling node), j's column is
    treated as uniform (1/n) — their mass teleports to all users
- **α** = damping factor (default: 0.85)
  - Controls how much reputation flows through vouches vs. baseline
  - Higher α = more graph-dependent; lower α = more egalitarian
- **teleport** = uniform vector (1/n for all n users)
  - Guarantees convergence (irreducibility + aperiodicity)
  - Ensures newcomers with zero inbound vouches still receive
    nonzero baseline reputation
- **Convergence:** Power iteration until L2 norm of (r_new - r_old) < ε
  (default ε = 1e-6, max 100 iterations)

This is the same mathematical foundation as Google's PageRank. A vouch from a "Keystone" node transfers significantly more trust than a thousand vouches from "Novice" nodes.

**Anti-Collusion Pre-Processing (before P is built):**
- Cycle dampening via Tarjan SCC detection (§9)
- Reciprocity dampening on mutual vouch pairs (§9.2)
- Temporal burst dampening (§9.2)
- Community conductance dampening on cartel subgraphs (§9.2)

**Dangling Node Handling:**
Users with no outgoing vouches (e.g., new users who haven't vouched
anyone) contribute their mass uniformly to all users during iteration.
This prevents mass sinks and guarantees the matrix is stochastic.

**Newcomer Reachability:**
The teleport component (1 - α) / n guarantees that every user —
including newcomers with zero inbound vouches — receives a nonzero
baseline score. Combined with the 20% Novice-Claimable slots (§8.2)
and vouch latency bleed-in (§5.3), newcomers can build earned
reputation through verified work without requiring incumbent
gatekeeping.

### 3.3 Visibility Model

To prevent obsessive gamification and vouch-trading calculations:

| What | Visibility |
|------|------------|
| **Raw Markov Score** | Private (internal only) |
| **Tier (Novice → Keystone)** | Public |
| **Percentile (for CV Hidup)** | User-controlled export |

**Tier Definitions:**

Tiers are assigned based on percentile rank within each domain:

| Tier | Percentile Threshold | Symbol |
|------|---------------------|--------|
| **Keystone** | ≥99th percentile | ◆◆◆◆ |
| **Pillar** | ≥90th percentile | ◆◆◆ |
| **Contributor** | ≥60th percentile | ◆◆ |
| **Novice** | <60th percentile | ◆ |
| **Shadow** | Post-slash recovery | ○ |

**Mechanical Influence (Continuous):**

Tiers are display labels only. All mechanical effects use continuous
percentile-based functions to prevent cliff dynamics at tier boundaries:

- Jury eligibility: percentile ≥ 85 AND domain competence ≥ 0.5
- Vouch capacity: 10 + (percentile × 0.9), clamped to [10, 100]
- Endorsement weight: 1.0 + (percentile / 50.0), clamped to [1.0, 3.0]
- Auditor pool / tie-breaker: percentile ≥ 85
- Shadow status: all mechanical values = 0 (override)

**Assignment:** Users are ranked by effective competence within each domain. Percentile rank determines both display tier and continuous mechanical influence.

**Small-Domain Policy:**

Percentile-based tiers become statistically meaningful only with
sufficient population. The following guards apply:

| Population | Policy |
|------------|--------|
| < 5 users | All users display as Novice; domain flagged "Emerging" |
| 5–19 users | Percentiles computed; max tier capped at Contributor |
| ≥ 20 users | Full tier range (Keystone through Novice) |

This prevents artificially inflated tiers in nascent ESCO-ID domains
(e.g., a Dalang community of 3 people producing a "Keystone").

---

## 4. Domain Anchoring (ESCO)

### 4.1 The ESCO Framework

To ensure global interoperability and accurate competence measurement, all skills are mapped to **ESCO** (European Skills, Competences, Qualifications and Occupations)—the European Commission's multilingual classification system designed specifically for skills, occupations, and qualifications.

**Why ESCO over IPTC:**

| Criteria | IPTC | ESCO |
|----------|------|------|
| **Purpose** | Content classification | Skills & occupations |
| **Question answered** | "What topic is this?" | "What can you do?" |
| **Skill granularity** | ~1,700 topics | 13,890 skills |
| **Occupation mapping** | Indirect | 3,008 occupations |
| **CV/Credential native** | No | Yes |
| **Transversal skills** | No | Yes (critical thinking, etc.) |

ESCO provides:
- **Skills pillar**: 13,890 skills organized hierarchically
- **Occupations pillar**: 3,008 occupations aligned with ISCO-08
- **Qualifications pillar**: Links to national qualification frameworks
- **Transversal skills**: Cross-domain competencies (critical thinking, communication, etc.)

### 4.2 ESCO-ID: Indonesian Extension

ESCO is EU-centric and cannot capture Indonesian cultural knowledge. The **ESCO-ID** extension addresses this:

```
ESCO-ID (Custom Extension)
│
├── ID.001 — Bahasa & Communication
│   ├── ID.001.1 — Formal Indonesian
│   ├── ID.001.2 — Regional Languages
│   │   ├── ID.001.2.1 — Javanese (Ngoko)
│   │   ├── ID.001.2.2 — Javanese (Krama)
│   │   ├── ID.001.2.3 — Sundanese
│   │   └── ID.001.2.x — [Other regional languages]
│   └── ID.001.3 — Cultural Communication Norms
│
├── ID.002 — Local Wisdom (Kearifan Lokal)
│   ├── ID.002.1 — Traditional Knowledge Systems
│   ├── ID.002.2 — Adat & Customary Practices
│   └── ID.002.3 — Religious/Spiritual Context
│
├── ID.003 — Social Cohesion
│   ├── ID.003.1 — Gotong Royong Practices
│   ├── ID.003.2 — Community Mediation
│   └── ID.003.3 — Inter-group Relations
│
└── ID.004 — Indonesian Craft & Heritage
    ├── ID.004.1 — Batik (Tulis, Cap, regional styles)
    ├── ID.004.2 — Traditional Music (Gamelan, Angklung)
    ├── ID.004.3 — Culinary Heritage
    └── ID.004.4 — Traditional Architecture
```

**Indonesian Occupations (not in ESCO):**

| ID | Label (EN) | Label (ID) | Pillar |
|----|------------|------------|--------|
| ID.OCC.001 | Islamic Marriage Officiant | Penghulu | Culture |
| ID.OCC.002 | Wayang Puppeteer | Dalang | Culture |
| ID.OCC.003 | Traditional Midwife | Dukun Beranak | Field |
| ID.OCC.004 | Traditional Healer | Tabib | Field |

ESCO-ID is governed by Matan Genesis nodes and open for community proposals via Stochastic Jury.

### 4.3 Transferability Coefficient (τ)

Reputation transfer between skills is governed by the Transferability Coefficient, now aligned with ESCO's structure:

| Transfer Type | τ Value | Example |
|---------------|---------|---------|
| **Same occupation, different skill** | 80% | Python → JavaScript (both software dev) |
| **Same group, different occupation** | 40% | Software Dev → Database Admin |
| **Related groups** | 15% | ICT Professional → Engineering Professional |
| **Unrelated groups** | 0% | ICT Professional → Social Worker |
| **Transversal skills** | 100% | Critical thinking applies everywhere |
| **ESCO → ESCO-ID** | 10% | General rep → small cultural boost |
| **ESCO-ID internal** | 50% | Javanese context → Sundanese context |

**Polymath Bonus:** Users who achieve Pillar status in 3+ unrelated ESCO occupation groups earn a "Cross-Domain Logic" bonus, making their Integrity Score nearly unshakeable.

#### 4.3.1 Effective Competence Applications

The Transferability Coefficient enables **Effective Competence** calculation—a user's total competence in a target domain derived from all their skills weighted by τ:

**Formula:**
```
C_effective(domain) = min(1.0, Σ(C_skill × τ(skill → domain)))
```

Effective Competence is used in the following system features:

| Feature | How τ is Applied |
|---------|------------------|
| **Jury Eligibility** | Users qualify for jury duty if effective competence > 0.5 in the dispute domain |
| **Arbitration Weighting** | Jury votes weighted by effective competence in disputed domain |
| **Domain Leaderboard Projections** | Show projected rank if user focused on a related domain |
| **Verifier Assignment** | Prefer verifiers with higher effective competence |
| **Problem Claiming** | Suggest problems in domains where user has transferable competence |

**Example:** A Python developer (C_python = 0.9) has effective competence of 0.72 in JavaScript (same occupation, τ = 0.8), making them eligible for JavaScript-related jury duty even without direct JavaScript experience.

**Rationale:** Skills don't exist in isolation. A database expert understands enough about backend development to provide meaningful input on disputes, even if they've never submitted a backend solution directly.

### 4.4 The Four Pillars (MVP)

For the initial launch, competence is mapped to four broad pillars:

| Pillar | ESCO Anchor | Focus |
|--------|-------------|-------|
| **Tech & Build** | Group 2.5 (ICT Professionals) + Group 2.1 (Science & Engineering) | Code, hardware, engineering, security |
| **Field & Social** | Group 2.6 (Legal/Social) + Group 3.2 (Health) + Group 5.0 (Services) | On-ground verification, logistics, community |
| **Logic & Audit** | Transversal Skills T1.1 (Critical thinking) + T1.2 (Analytical thinking) | Fact-checking, verification, "otak" quality |
| **Culture & Context** | ESCO-ID extension | Language, local wisdom, Indonesian-specific |

---

## 5. Trust Dynamics

### 5.1 Earning Reputation

| Action | Integrity | Competence |
|--------|-----------|------------|
| Submit problem | + (small) | — |
| Verify accurately | + | + (domain) |
| Verify inaccurately | − | − (domain) |
| Solve problem (confirmed) | + | ++ (domain, weighted) |
| Vouch for good performer | + (small) | — |
| Vouch for bad performer | − | − (judgment penalty) |
| Get vouched (by high-rep) | + | + (if domain relevant) |
| Flagged as fraud | → 0 | → 0 |

### 5.1.1 Contribution Type Taxonomy

Not all contributions are equal. The system recognizes four fundamental contribution patterns, each with distinct verification models and reputation calculations.

#### The Four Types

**Type A: Defined Problems (Binary Completion)**

**Characteristics:**
- Clear success/failure criteria
- Objectively verifiable outcome
- Examples: GitHub issues, algorithm challenges, bug fixes

**Verification Model:** Binary Completion
- Problem solved correctly? → Full reputation reward
- Problem incorrect/incomplete? → No reward, potential slash

**Platforms:** Task-based (GitHub, StackOverflow, Jira, Linear)

**Decay Policy:** 365-day half-life (slower decay—skills don't expire quickly)

**Reputation Calculator:**
```
Score = Base × Quality × Difficulty × (Peer_Endorsements / Total_Reviews)
```

---

**Type B: Continuous Contributions (Time-Weighted Consistency)**

**Characteristics:**
- No single "completion" event
- Value accumulates over time
- Examples: OSS maintenance, documentation, code review

**Verification Model:** Time-Weighted
- Consistency over time measured
- Intermittent bursts valued less than sustained effort

**Platforms:** Task-based, Discussion-based

**Decay Policy:** 180-day half-life (moderate—recency matters for active projects)

**Reputation Calculator:**
```
Score = Base × Activity_Streak × Contribution_Frequency × Quality_Average
```

**Anti-Gaming Measures:**
- Minimum 7-day window to establish pattern
- Streak resets require 14-day gap (prevents micro-gaming)

---

**Type C: Subjective/Creative Work (Peer Consensus)**

**Characteristics:**
- No objective "correct" answer
- Quality determined by community consensus
- Examples: UX design, technical writing, architecture proposals

**Verification Model:** Peer Consensus
- Minimum 5 qualified peer reviews required
- Approval threshold: 60% (configurable)

**Platforms:** Content-based (Medium, Behance, Dribbble), Discussion-based

**Decay Policy:** 180-day half-life

**Reputation Calculator:**
```
Score = Base × (Approvals / Total_Reviews) × Avg_Quality_Rating × Domain_Weight
```

**Quality Controls:**
- Peer reviewers must have effective competence ≥ 0.3 in domain
- Reviews weighted by reviewer's own competence using:

**Competence-Weighted Quality Formula:**
```
Weighted_Quality = Σ(Q_i × C_eff_i) / Σ(C_eff_i)
```

Where:
- Q_i = quality score from reviewer i (0-10 scale)
- C_eff_i = effective competence of reviewer i in the domain
- Only reviewers with C_eff ≥ 0.3 are qualified to review

This ensures reviews from more competent peers carry greater weight in the final assessment.

- Outlier ratings (>2σ from mean) flagged for review

---

**Type D: Social Reputation (Quality Spectrum)**

**Characteristics:**
- Intangible value contributions
- Examples: Mentorship, community building, thoughtful code review, Q&A participation

**Verification Model:** Quality Spectrum (1-10 scale)
- Normalized to 0.0-1.0 internally
- Community rates contribution quality

**Platforms:** Discussion-based (Reddit, Discord, Discourse), Hybrid

**Decay Policy:** 120-day half-life (fastest decay—social capital is perishable)

**Reputation Calculator:**
```
Score = Base × (Quality / 10) × Social_Impact_Multiplier × Consistency_Bonus
```

**Social Impact Multiplier:**

These multipliers reward contributions that strengthen the network. The highest applicable multiplier is used:

| Condition | Multiplier | Application |
|-----------|------------|-------------|
| **Active Vouch** | 1.5× | Contributor has an active vouch toward the target user |
| **Tier Support** | 1.2× | Target user is Novice or Contributor tier |
| **Baseline** | 1.0× | All other cases (peer-level, no vouch) |

**Precedence:** Active vouch (1.5×) takes priority over tier support (1.2×). Multipliers are mutually exclusive.

**Rationale:** Higher multipliers incentivize mentorship (vouch) and helping newer members climb the reputation ladder.

---

#### Signal Derivation Sources

Each contribution type derives its signals from different data sources within the domain layer:

| Type | Signal Source | Derivation Method |
|------|--------------|-------------------|
| **Type A** | Verification outcomes | Binary success/failure from ProblemVerificationRecord |
| **Type B** | Activity log | Continuous tracking metrics (commits, reviews, sessions) |
| **Type C** | Peer reviews | Competence-weighted consensus from qualified reviewers |
| **Type D** | Vouch graph + tier data | Active vouch check (1.5×) or target tier lookup (1.2×/1.0×) |

**Architecture Note:** All signals are domain-derived (not API-provided). The ContributionService coordinates signal collection from:
- Activity tracking systems (Type B)
- Verification records repository (Type A)
- Peer review submissions (Type C)
- VouchQuery port + tier assigner (Type D)

This ensures signal integrity and prevents manipulation through API parameter tampering.

---

#### Platform-Contribution Compatibility Matrix

Not all platforms support all contribution types. The system enforces compatibility:

| Platform Type | Type A | Type B | Type C | Type D |
|---------------|--------|--------|--------|--------|
| **Task-based** (GitHub, Jira) | ✅ | ✅ | ❌ | ❌ |
| **Discussion-based** (Reddit, Discord) | ❌ | ✅ | ✅ | ✅ |
| **Content-based** (Medium, YouTube) | ❌ | ❌ | ✅ | ✅ |
| **Hybrid** (LinkedIn, Twitter/X) | ✅ | ✅ | ✅ | ✅ |

**Enforcement:**

When a user submits a contribution:
1. System looks up platform type (PlatformRegistry)
2. System looks up contribution type (ContributionTypeRegistry)
3. Validates compatibility via `platform.supports_contribution_type(type)`
4. Rejects if incompatible: `DomainError::UnsupportedContributionType`

### 5.2 Decay Mechanics

Reputation is not a trophy—it's a flow. The decay formula:

**R_new = R_old × e^(-λt)**

Parameters:

| Parameter | Value |
|-----------|-------|
| **Inactivity Trigger** | Per contribution type (see below) |
| **Competence Half-Life** | 90 days (base default; overridden by per-contribution-type policies in §5.1.1) |
| **Integrity Decay** | None (unless fraud flagged) |

**Per-Type Inactivity Triggers:**

| Contribution Type | Trigger (days) | Rationale |
|-------------------|---------------|-----------|
| Type A (Defined Problem) | 90 | Deep projects require extended focus |
| Type B (Continuous) | 30 | Ongoing work expects regular output |
| Type C (Subjective) | 60 | Creative work has natural cycles |
| Type D (Social) | 14 | Social capital is perishable |

When a user has contributions of multiple types, the longest applicable
trigger is used. This prevents penalizing deep workers who also have
social contributions.

### 5.3 Vouch System

**Vouch Budget (B):**

To prevent spam-vouching, every user has a finite vouch budget. The more people you vouch for, the less weight each vouch carries. This forces selectivity.

**Vouch Weight Formula:**

```
Budget = R × budget_factor    (default budget_factor = 0.3)
Per_Vouch_Weight = (Budget / Active_Vouches) × J_Mult × I_Mult × ID_Mult

Where:
  J_Mult = 0.5 + 0.5 × J   (Judgment: 0.5-1.0 range)
  I_Mult = 0.5 + 0.5 × I   (Integrity: 0.5-1.0 range)
  ID_Mult = Identity tier multiplier (0.5-1.2 range)
```

Total vouch power is capped at `R × budget_factor` regardless of vouch count. This prevents strategic scarcity — a user with 1 vouch has the same total influence as a user with 10 vouches. The system rewards accuracy of trust rather than scarcity of trust.

When `Active_Vouches = 0`, no vouch weight is emitted (budget exists but is unused).

The compound multiplier system ensures that:
- Low judgment (J) reduces vouch effectiveness
- Low integrity (I) reduces vouch effectiveness
- Unverified identity (ID) reduces vouch effectiveness
- All three factors combine multiplicatively to create strong anti-Sybil protection

**Vouch Latency:**

Trust doesn't transfer instantly. It "bleeds in" over 14 days:

| Day | Trust Transferred |
|-----|-------------------|
| 1-7 | 25% |
| 8-14 | 50% |
| 14+ | 100% |

If the vouchee is flagged as suspicious during the bleed-in period, the vouch can be burned before full power transfers.

### 5.3.1 Identity Verification Tiers

The system implements a progressive trust ladder based on identity verification level. Users who disclose more verifiable information gain greater influence in the reputation graph, while preserving the option for privacy-conscious anonymity.

#### The Four Tiers

| Tier | Verification Required | ID Multiplier | Sybil Cost |
|------|----------------------|---------------|------------|
| **Anonymous** | Email only | 0.5x | Minimal (easily spammable) |
| **Pseudonymous** | Phone + 90-day activity history | 0.75x | Moderate (requires sustained activity) |
| **Verified** | Government ID + biometric scan | 1.0x | High (real-world identity) |
| **Public** | Real name + social proof (LinkedIn, etc.) | 1.2x | Maximum (full accountability) |

**Key Characteristics:**

- **Downgrade Prevention:** Once verified, users cannot downgrade their identity level. This prevents the "verify to gain trust, then hide" attack vector.
- **Privacy is a Valid Choice:** Anonymous users can still participate fully—they simply carry less influence in the vouch graph. This is a feature, not a bug.
- **Configurable Multipliers:** System operators can adjust multipliers based on local threat models. Default values balance Sybil resistance with accessibility.

#### Grace Period Design

New users receive a **30-day grace period** at full vouch power (1.0x multiplier) regardless of identity level. This allows legitimate users to learn the system without immediate penalties.

**Critical Design Decision:**

The grace period is tied to **account creation date**, not verification date. This prevents the following exploit:

1. ❌ **Prevented Attack:** User creates account → Stays unverified → Maintains permanent grace period → Never faces identity penalty
2. ✅ **Correct Behavior:** Grace period starts on signup → After 30 days, identity multiplier applies → Incentivizes early verification

**Configuration:**

```toml
[identity]
grace_period_days = 30
grace_period_multiplier = "1.0"
allow_downgrade = false  # Sybil protection
```

#### Compound Multiplier Examples

The compound multiplier creates powerful anti-Sybil protection through multiplicative effects:

| Profile | J | I | ID Level | J_Mult | I_Mult | ID_Mult | Total Multiplier | Relative Power |
|---------|---|---|----------|--------|--------|---------|------------------|----------------|
| Fraudster | 0.0 | 0.0 | Anonymous | 0.5 | 0.5 | 0.5 | 0.125 | 12.5% |
| New User (grace) | 0.5 | 0.5 | Anonymous | 0.75 | 0.75 | 1.0 | 0.5625 | 56.25% |
| Good Actor | 1.0 | 1.0 | Verified | 1.0 | 1.0 | 1.0 | 1.0 | 100% |
| Trusted Expert | 1.0 | 1.0 | Public | 1.0 | 1.0 | 1.2 | 1.2 | 120% |

**Game Theory Impact:**

The compound multiplier creates an **8x power difference** between a worst-case fraudster (0.125x) and a verified good actor (1.0x). This makes Sybil attacks economically infeasible without eliminating privacy options.

#### Integrity Multiplier on Vouch Weight

Integrity now **directly affects vouch power**, not just overall reputation. This is a critical change that closes a gap from earlier versions.

**Rationale:**

A user with high judgment (good at evaluating others) but low integrity (frequently slashed for their own work) should NOT have full vouch power. The compound multiplier penalizes this pattern through the I_Mult component.

**Formula:** `I_Mult = 0.5 + 0.5 × I`

This ensures:
- Minimum 50% vouch power (I=0 doesn't eliminate influence entirely)
- Linear scaling with integrity
- Consistency with judgment multiplier pattern

### 5.3.2 Vouch Behaviors

Beyond the standard positive vouch, the system supports multiple vouch behaviors that create different trust dynamics.

#### Positive Vouch (Default)

**Effect:** Standard trust endorsement
- Weight multiplier: 1.0
- Bleed-in applicable: Yes (14-day latency)
- Dampening effect: None

**Use Case:** "I trust this person's work and judgment"

#### Skeptical Vouch (Trust-But-Verify)

**Effect:** Endorsement with reservation
- Weight multiplier: 0.75 (reduced trust transfer)
- Bleed-in applicable: Yes
- Dampening effect: **Yes** (creates dampening on other positive vouches)

**Use Case:** "I see potential, but want to monitor performance closely"

**Dampening Mechanism:**

When a user receives N skeptical vouches, all positive vouches to that user are dampened:

```
Dampening_Factor = 1.0 - (0.1 × N_skeptical)
Dampening_Factor = max(0.70, 1.0 - (0.1 × N_skeptical))

Effective_Positive_Weight = Original_Weight × Dampening_Factor
```

Maximum dampening is capped at 30% (floor = 0.70) to prevent cheap griefing attacks where multiple skeptical vouches could otherwise eliminate a target's positive vouch effectiveness entirely.

**Skeptical Vouch Stake:**

Skeptical vouches require a reputation stake (bond) to prevent cheap griefing:

```
Stake = max(0.02 × R_skeptic, min_stake)
```

Outcome resolution:
- Correct (target slashed/poor): Stake returned + J reward (+0.03/+0.05/+0.08)
- Wrong (target performed well): Stake burned + J penalty (-0.03)

**Example:**
- User has 3 positive vouches (weight: 10 each) + 2 skeptical vouches
- Dampening Factor = 1.0 - (0.1 × 2) = 0.8
- Effective positive weight per vouch: 10 × 0.8 = 8
- With 4 skeptical vouches, Dampening Factor = max(0.70, 1.0 - 0.4) = 0.70 (not 0.60)

**Rationale:**

Skeptical vouches allow experienced users to signal "emerging talent with risks" without fully committing their reputation. This creates a middle ground between full endorsement and no vouch.

**Skeptical Vouch Expiry:**

Skeptical vouches auto-expire after 90 days (configurable) to prevent
permanent stigma anchoring:

- On expiry: vouch transitions to Decayed, stake returned, dampening recalculated
- Renewal: skeptic may re-stake after a 7-day cooldown to extend by another 90 days
- If outcome resolves before expiry: normal J reward/penalty applies

This forces skeptics to periodically re-evaluate their position and pay
renewed cost, preventing cheap "set and forget" permanent dampening.

**Judgment Impact — Outcome-Dependent Model:**

Unlike positive vouchers who receive standard J-score penalties, skeptical vouchers use an
outcome-dependent model that rewards correct risk assessment:

| Outcome | Skeptical J Impact | Rationale |
|---------|-------------------|-----------|
| Good | -0.03 | Heavier penalty — skepticism was unwarranted and stake is burned |
| Poor | +0.03 | Reward — caution was justified |
| Slashed | +0.05 | Larger reward — risk assessment validated |
| Fraud | +0.08 | Largest reward — correctly identified fraud risk |

Skeptical vouches do **not** affect the voucher's Integrity score (unlike positive vouches),
since skeptical vouchers are explicitly signaling reservation rather than full endorsement.

**Anti-Abuse:**

- Skeptical vouches still carry Judgment liability (outcome-dependent)
- Mass skeptical vouching on good users accumulates -0.03 J per vouch (death by a thousand cuts)
- Prevents "skeptical vouch everyone to hedge bets" strategy
- Skeptical vouch weight is capped at 0.5 (vs uncapped for positive vouches)
- Skeptical vouches require reputation stake — frivolous skepticism costs real reputation
- **Collusion mitigation:** Repeated skeptical-vouch-then-slash patterns (where a user skeptical-vouches an accomplice who deliberately gets slashed to farm +0.05 J) are detectable via Recursive Slash analysis (§6). The accomplice's slash penalties far outweigh the skeptic's J gain, making this a net-negative strategy for colluding pairs

#### Future Vouch Behaviors (Extensible via OCP)

The system is designed for extensibility. Planned future behaviors include:

**Conditional Vouch:**
- Vouch active only if vouchee maintains certain metrics
- Example: "I vouch as long as activity > 1 contribution/month"

**Mentorship Vouch:**
- Higher liability, higher reward
- Voucher commits to monitoring and guiding vouchee
- Rewards distributed to mentor on vouchee success

**Project-Scoped Vouch:**
- Vouch applies only within a specific ESCO domain
- Example: "I vouch for Alice in Python development, but not frontend"

### 5.4 Difficulty Weighting — Staged Estimation

Not all problems are equal. Difficulty is determined through a three-stage pipeline:

- **Stage 1 — AI Baseline:** Instant estimate via Tandang Skill API based on skill complexity, scope, and historical data
- **Stage 2 — Market Adjustment:** Problems unsolved for 48h+ get "bounty" increase
- **Stage 3 — Reviewer Calibration:** High-rep verifier can nudge ±10% based on actual effort

**Adversarial Guardrails:**

The AI difficulty estimate is advisory, not authoritative. Multiple safeguards prevent oracle manipulation:

| Guardrail | Description |
|-----------|-------------|
| **Bounded Adjustment** | AI estimate is clamped to [0.1, 0.9]; extreme values require manual verifier override |
| **Verifier Consensus** | Final difficulty = weighted average of AI estimate and verifier calibrations (Stage 3 has override authority within ±10%) |
| **Audit Sampling** | 5% of completed problems are randomly re-estimated by a second AI model; divergence > 0.3 triggers investigation |
| **Historical Anchoring** | AI estimate is compared against median difficulty of similar ESCO-tagged problems; outliers flagged |
| **Metadata Fraud Slash** | Deliberate ESCO mis-tagging for reward farming triggers Recursive Slash (§6.1, 80% penalty) |

**Metadata Fraud:** Deliberately mis-tagging ESCO codes for rep farming triggers Recursive Slash for both solver and verifier.

### 5.5 Vouch Lifecycle Protocol

A Vouch is not permanent. It has a lifecycle tied to system events.

#### 5.5.1 Vouch States

| State | Description | Triggered By |
|-------|-------------|--------------|
| **Active** | Vouch is live and contributing to vouchee's reputation. **This is the only state that qualifies as an "active vouch" for Type D social impact multipliers (1.5×).** | Default state after latency period |
| **Suspended** | Temporarily frozen pending investigation | Vouchee under dispute review |
| **Withdrawn** | Voucher voluntarily removes vouch | Voucher action |
| **Burned** | Vouch destroyed due to vouchee's fraud | Slash trigger |
| **Decayed** | Vouch weight reduced to zero | Voucher inactivity (90+ days) |

**Definition — Active Vouch:** For contribution processing (especially Type D), a vouch is considered "active" if and only if it is in the Active state. Suspended, Withdrawn, Burned, or Decayed vouches do NOT qualify for the 1.5× social impact multiplier.

**Suspension Trigger Rules:**

Vouch suspension is NOT triggered by a single dispute filing.
To prevent dispute flooding as a griefing vector:

| Rule | Value |
|------|-------|
| **Dispute Stake** | 3% of disputer's R (min 0.05) |
| **Suspension Quorum** | 2 independent disputes (Keystone/Pillar counts as 2) |
| **Max Open Disputes** | 3 per user simultaneously |
| **Target Cooldown** | 14 days between disputes on same target by same disputer |
| **Min Percentile** | 30 (prevents Novice-spam) |
| **Frivolous Dispute** | Stake burned + J penalty (-0.03) |
| **Upheld Dispute** | Stake returned + J reward (+0.02) |

#### 5.5.2 Voluntary Withdrawal

A Voucher may withdraw their vouch at any time:

| Withdrawal Timing | Consequence |
|-------------------|-------------|
| **During Latency (0-14 days)** | No penalty; vouch burns cleanly |
| **After Latency, vouchee clean** | Small J penalty (-0.01) for "poor initial judgment" |
| **After Latency, vouchee flagged** | No penalty; withdrawal seen as correction |

**Rate Limit:** Max 2 withdrawals per 30 days to prevent gaming.  
**Configurable:** Window length via `vouch.withdrawal_cooldown_days` and max withdrawals via `vouch.withdrawal_max_per_window` (defaults 30 days / 2).

#### 5.5.3 Cascading Burn

When a vouchee is slashed:

```
VOUCHEE SLASHED
      │
      ▼
All Active Vouches → State: Burned
      │
      ▼
Each Voucher receives:
  - J penalty (per Section 6.4)
  - Reputation penalty (per Section 6.3)
      │
      ▼
Voucher's own vouches recalculated
(Their reduced rep means less weight to THEIR vouchees)
```

#### 5.5.4 Re-Vouch Window (Innocent Bystander Protection)

When a vouchee is slashed, **innocent third parties** who were vouched by the voucher (not the bad actor) should not be permanently damaged by cascading effects.

**The Problem:** Alice vouches for Bob (bad actor). Alice also vouches for Carol (innocent). When Bob is slashed, Alice loses reputation, which reduces the weight of Alice's vouch to Carol. Carol is collateral damage.

**The Solution — Re-Vouch Window:**

| Phase | Duration | What Happens |
|-------|----------|--------------|
| **Grace Period** | 7 days | Carol's effective reputation is temporarily frozen at pre-slash level |
| **Re-Vouch Opportunity** | During grace | Other Keystones/Pillars can step in to vouch for Carol |
| **Settlement** | After 7 days | Carol's reputation recalculates with new vouch network |

**Mechanics:**
- System identifies all "innocent bystanders" (users vouched by the slashed voucher who are NOT the bad actor)
- Their reputation is marked "Pending Recalculation" with 7-day hold
- Dashboard shows: "⚠️ Your voucher was penalized. Seeking new vouches recommended."
- After 7 days, reputation settles to new equilibrium

**Why This Works:**
- Protects innocent users from sudden reputation cliff
- Creates opportunity for community to "rescue" good actors
- Maintains accountability (Carol still loses rep if no one re-vouches)
- Prevents gaming (only works for users with clean record)

### 5.6 Problem Lifecycle

Every problem follows a defined lifecycle with clear accountability at each stage.

#### 5.6.1 Problem States

```
SUBMITTED → CLAIMED → SOLVED → VERIFIED → CLOSED
    │          │         │         │
    ▼          ▼         ▼         ▼
 [EXPIRED]  [ABANDONED] [REJECTED] [DISPUTED]
                         │
                         ▼
                   [AUTO-VERIFIED]
```

| State | Description | Timeout |
|-------|-------------|---------|
| **Submitted** | Problem posted, awaiting solver | 30 days |
| **Claimed** | Solver has claimed, working | 7 days |
| **Solved** | Solution submitted, awaiting verification | 14 days |
| **Verified** | Verifier approved, awaiting challenge period | 3 days |
| **Auto-Verified** | No verifier claimed; auto-approved with flag | 7 days |
| **Closed** | Final; reputation distributed | — |
| **Expired** | No solver claimed | — |
| **Abandoned** | Solver gave up | — |
| **Rejected** | Verifier rejected solution | — |
| **Disputed** | Under Stochastic Jury review | — |

**Auto-Verify Rule:** If a solution remains in "Solved" state for 14 days without a verifier claiming it, the system auto-verifies with a flag. The solver receives 75% of the reward immediately, with the remaining 25% held in escrow. If no dispute is raised during the extended 7-day dispute window (instead of the normal 3 days), the escrowed amount is released to the solver. If disputed and overturned, the full provisional payment is clawed back.

#### 5.6.2 Verification Backlog & Domain Efficiency Hit

**The Problem:** If problems pile up in "Solved → awaiting verification" state, the system becomes sluggish. Verifiers are the bottleneck.

**Domain Efficiency Score (E):**

Each ESCO domain tracks a real-time efficiency score (7-day rolling window):

```
E_domain = Problems_Verified / (Problems_Verified + Problems_Awaiting_Verification)
```

This formula ensures E is always in [0, 1]:
- E = 1.0 when no backlog (all submitted problems verified)
- E = 0.5 when backlog equals verified count
- E → 0 when verification is severely behind

| E Score | Status | Consequence |
|---------|--------|-------------|
| ≥ 0.9 | **Healthy** | Normal operations |
| ≥ 0.7, < 0.9 | **Sluggish** | Warning displayed on domain dashboard |
| ≥ 0.5, < 0.7 | **Backlogged** | Bounty multiplier (1.2x) for verifications |
| < 0.5 | **Critical** | Domain Efficiency Hit triggered |

**Cold Start:** New domains with < 10 total problems are exempt from E tracking.

**Domain Efficiency Hit:**

When E < 0.5, **all Keystones and Pillars in that domain** receive a collective accountability nudge:

| Impact | Description |
|--------|-------------|
| **Earning Reduction** | -5% reputation earning until E ≥ 0.7 |
| **Dashboard Alert** | "🔴 Your domain needs verifiers" |
| **Weekly Report** | Public domain health leaderboard |

**Why This Works:**
- Creates collective responsibility for domain health (not just individual metrics)
- High-rep users have skin in the game for verification throughput
- Prevents "I only solve, never verify" free-riding
- Self-correcting: as people verify more, penalty lifts

**Exemptions:**
- Users who verified 3+ problems in the past 7 days are exempt from earning reduction
- New Keystones/Pillars receive a 60-day grace period from the date of tier promotion

#### 5.6.3 Abandoned Problem Penalty

Solvers who claim but don't deliver:

| Abandonment Count | Consequence |
|-------------------|-------------|
| **1st** | Warning; -0.01 J |
| **2nd** | 24-hour claim cooldown; -0.02 J |
| **3rd+** | 7-day claim ban; -0.05 J |

Abandoned problems return to "Submitted" with priority boost.

### 5.7 Platform Behaviors

The system categorizes platforms by their interaction model, with each platform type having distinct verification strategies and contribution weight multipliers.

#### Platform Categories

**Task-Based Platforms**

**Examples:** GitHub, StackOverflow, Jira, Linear, Asana

**Characteristics:**
- Discrete, completable units of work
- Clear success criteria
- Often tied to software development

**Supported Contribution Types:** Type A (Defined Problems), Type B (Continuous)

**Verification Strategy:** Binary Completion
- Pull request merged? → Verified
- Issue closed with solution? → Verified
- Code review approved? → Verified

**Weight Multiplier:** 1.0 (baseline)

**Default Decay Policy:** 365 days (skills persist)

---

**Discussion-Based Platforms**

**Examples:** Reddit, Discord, Discourse, Slack communities

**Characteristics:**
- Conversational, thread-based
- Value in thoughtful participation
- Quality > quantity

**Supported Contribution Types:** Type B (Continuous), Type C (Subjective), Type D (Social)

**Verification Strategy:** Peer Consensus
- Minimum peer reviews: 5
- Approval threshold: 60%

**Weight Multiplier:** 0.8 (accounts for signal/noise ratio)

**Default Decay Policy:** 120 days (discussions age quickly)

---

**Content-Based Platforms**

**Examples:** Medium, YouTube, Substack, Behance, Dribbble

**Characteristics:**
- Long-form creation
- Quality judged by audience reception
- Portfolio-style

**Supported Contribution Types:** Type C (Subjective), Type D (Social)

**Verification Strategy:** Quality Spectrum (1-10 scale)
- Minimum quality score: 6.0
- Peer reviewers weighted by domain competence

**Weight Multiplier:** 0.9 (slightly discounted for subjectivity)

**Default Decay Policy:** 180 days (content has longevity)

---

**Hybrid Platforms**

**Examples:** LinkedIn, Twitter/X, Hacker News

**Characteristics:**
- Support multiple interaction patterns
- Both task completion and social engagement
- Mixed verification models

**Supported Contribution Types:** All (Type A, B, C, D)

**Verification Strategy:** Context-dependent
- Falls back to primary verification model based on contribution type
- Secondary fallback if primary unavailable

**Weight Multiplier:** 1.0 (versatility rewarded)

**Default Decay Policy:** 180 days (middle ground)

---

#### Platform Configuration Example

```toml
[platform.task_based]
enabled = true
decay_half_life_days = 365
contribution_multiplier = 1.0
supported_types = ["defined_problems", "continuous_contributions"]

[platform.discussion_based]
enabled = true
decay_half_life_days = 120
contribution_multiplier = 0.8
min_peer_reviews = 5
approval_threshold = 0.6
supported_types = ["continuous_contributions", "subjective_creative", "social_reputation"]
```

---

## 6. The Slashing Protocol

The engine maintains a high-signal environment through cascading accountability. When trust is betrayed, the damage propagates to those who enabled it.

### 6.1 Slash Trigger Conditions

| Trigger | Slash % | Description |
|---------|---------|-------------|
| **Confirmed Fraud** | 100% | Fake identity, deliberate deception |
| **Metadata Fraud** | 80% | ESCO mis-tagging for rep farming |
| **Collusion (Vouch-Ring)** | 60% | Closed-loop vouch scheme |
| **Repeated Bad Judgment** | 30% | 3+ vouches for slashed users |
| **Verification Failure** | 20% | Verified something false |

### 6.2 Verifier's Liability

While Vouchers are penalized for "Bad Judgment," Verifiers (the ones who confirmed the fake work) receive enhanced penalties. They are the system's gatekeepers; their failure is more costly.

| Role | Multiplier | Rationale |
|------|------------|-----------|
| **Voucher** | 1.0x | Trusted judgment |
| **Verifier** | 1.5x | Gatekeeper duty |
| **Genesis Node** | 2.0x | Highest trust, highest risk |

If a Verifier approves fraudulent work, their penalty is 50% higher than a Voucher who simply trusted the wrong person.

### 6.3 Recursive Penalty Formula

When User A is slashed, their vouchers (B) are penalized:

**Penalty_B = S × (w_{B→A} / R_B) × δ^level**

Where:
- S = base slash percentage (default: 0.5)
- w_{B→A} = weight of vouch B gave to A
- R_B = B's reputation at time of vouch
- δ = decay factor per hop (default: 0.5)

Applied:

**R_B(new) = R_B(old) × (1 - Penalty_B)**

### 6.4 Judgment Accuracy Score (J)

A permanent score tracking quality of vouching decisions:

| Event | J Impact |
|-------|----------|
| Vouch for user who performs well | +0.02 |
| Vouch for user who performs average | 0 |
| Vouch for user who performs poorly | -0.05 |
| Vouch for user who gets slashed | -0.10 |
| Vouch for user who commits fraud | -0.20 |

J affects effective vouch weight through the compound multiplier:

**J_Mult = 0.5 + 0.5 × J**

Low J also disqualifies users from Stochastic Jury service.

**Critical Threshold:** Users with J < 0.3 lose the ability to Verify and must spend 30 days in Shadow Tier to recalibrate.

### 6.5 Cascade Algorithm

```
FRAUD DETECTED: User A
        │
        ▼
LEVEL 0: Slash A → R_A = 0, I_A = 0
        │
        ▼
LEVEL 1: Penalize direct vouchers
         Apply: Penalty = S × (w/R) × δ^1
         Apply: J = J - 0.10
        │
        ▼
CHECK: R_new < θ × R_old? (θ = 0.7)
       YES → Cascade to Level 2
       NO  → Stop
        │
        ▼
LEVEL 2+: Repeat with δ^2, δ^3...
          Max Depth: 3 levels
          Min Penalty: 5% (below = stop)
```

---

## 7. Genesis Layer

The "cold start" problem—who starts with trust?—is solved by porting authority from established external systems.

### 7.1 Genesis Porting Map

| Pillar | ESCO Anchor | Genesis Source | Required Proof |
|--------|-------------|----------------|----------------|
| Tech & Build | Group 2.5, 2.1 | GitHub / GitLab / Stack Overflow | Top 2% contributors |
| Field & Social | Group 2.6, 3.2, 5.0 | NGO / UN / PMI (Red Cross) | 5+ years field leadership |
| Logic & Audit | T1.1, T1.2 (Transversal) | Scopus / IFCN / AJI | H-index or certification |
| Culture & Context | ESCO-ID | Matan / Majelis / Dikbud | Years of public discourse |

### 7.2 Triangulation Rule (Multi-Sig Trust)

No single "God Node." Genesis Badge requires three overlapping verifications:

**Genesis Badge = Source A + Source B + Peer Challenge**

Example for Tech Genesis:
- GitHub (top 2% contributor)
- LinkedIn (verified engineering history)
- Peer Challenge (3 early-adopters vouch Integrity)

All three must pass. Fail one = no Genesis status.

### 7.3 Sunset Protocol (Anti-Dynasty)

Genesis weight is a loan, not a gift.

| Parameter | Value |
|-----------|-------|
| **Initial Genesis Weight (W_g)** | 100 units |
| **Monthly Decay** | 10% |
| **Sunset Threshold** | Configurable (see below) |

Total Reputation:

**R_total = W_g(t) + R_e**

**W_g(t) = W_g(0) × (0.9)^t**

**Sunset Definition:** Genesis status expires when W_g falls below the configured sunset threshold.

#### Threshold Options

Two viable configurations balance bootstrap needs vs. organic reputation transition:

| Configuration | Threshold | Timeline | Use Case |
|---------------|-----------|----------|----------|
| **Rapid Sunset** | 35.0 | ~10 months | Mature networks ready for organic reputation |
| **Gradual Sunset** | 1.0 | ~44 months | Early-stage networks needing extended bootstrap |

**Default:** Rapid Sunset (threshold = 35.0, ~10 months)

**Checkpoint:** At month 10, W_g ≈ 35 regardless of threshold choice. This serves as a natural evaluation point.

**Outcome:** Inactive founders become Novice like everyone else once sunset completes.

### 7.4 Local Context — Matan Genesis

ESCO doesn't capture Indonesian cultural knowledge. Solution: ESCO-ID extension under Culture & Context pillar:

- **ESCO-ID Governance:** Matan/Majelis Genesis Nodes already vetted through years of public discourse
- **Primary Role:** Integrity Verifiers (confirm new users are "Good Human")
- **Secondary Role:** ESCO-ID taxonomy stewards

These nodes anchor the system's cultural soul.

---

## 8. Governance

### 8.1 Stochastic Jury

Disputes and appeals are handled by randomly selected peers:

| Step | Process |
|------|---------|
| **Selection** | 5-7 users with percentile ≥ 85 and domain competence ≥ 0.5, randomly selected from relevant domain |
| **Skin in Game** | Jurors stake small reputation to vote |
| **Outcome** | Majority rules; winners get Judgment boost |
| **Transparency** | All evidence + votes public after verdict |

### 8.2 Novice On-Ramps — The 20% Rule

To prevent Keystones from monopolizing all opportunities:

- 20% of problems are "Novice-Claimable" for first 48 hours
- Forces healthy distribution of work
- Allows new talent to level up without competing against veterans

### 8.3 Recovery Path — Road to Redemption

Users who are slashed (but not for fraud) can recover:

| Stage | Duration | Allowed Actions |
|-------|----------|-----------------|
| **Shadow Tier** | 30 days | Verify only (lowest risk) |
| **Probation** | Next 30 days | Verify + Solve (no vouch) |
| **Full Restoration** | After probation | All actions |

#### 8.3.1 Mentorship Tax

While in the Shadow Tier, recovering users pay a **Mentorship Tax** — a portion of their earned reputation is redirected to compensate the community for monitoring a previously flagged actor.

**Earning Distribution During Shadow Tier:**

| Destination | Percentage | Rationale |
|-------------|------------|-----------|
| **User (recovery)** | 75% | Incentive to continue contributing |
| **Assigned Auditor** | 15% | Compensates Keystone for audit burden |
| **GDF Recovery Pool** | 10% | User actively heals the system they damaged |

**Mechanics:**
- Upon entering Shadow Tier, a Keystone/Pillar is assigned as **Recovery Auditor**
- Auditor reviews all Shadow Tier user's verifications for 30 days
- Auditor receives 15% of all reputation the Shadow user earns
- 10% goes to a pool that accelerates GDF decay (see Section 10.6)
- If Auditor fails to catch repeated bad behavior, Auditor receives Judgment penalty

**Why This Works:**
- Compensates real labor (auditing is work)
- Creates mentor-mentee dynamic, not just punishment
- Shadow user contributes to healing the system's "weather"
- Auditors have skin in the game for quality recovery

### 8.4 Sincere Disagreement Protocol

In traditional systems, a "boss" decides disputes. In the Markov engine, **the Graph has the last say**. When two Keystones disagree without ill-intent (a "Sincere Disagreement"), the engine treats it as Signal Noise—valuable uncertainty data that must be resolved mathematically and socially.

#### 8.4.1 Mathematical Equilibrium (Default State)

Reputation is a fluid. If Keystone A vouches for a user but Keystone B refuses or withdraws, the user's score stabilizes at the **weighted average**.

**The Logic:** If one expert says "Keystone-quality" and another says "Novice-quality," the system assumes "Contributor" (middle ground). The reputation vector (R) doesn't reach peak height because flow is restricted—water coming from one pipe instead of two.

**Formula:**
```
R_user = Σ(vouch_weight × voucher_reputation) / Σ(potential_vouch_weight)
```

When Keystones disagree, the denominator includes unrealized potential, naturally dampening the score.

#### 8.4.2 Domain Sovereignty (The Specialist Tie-Breaker)

When disagreement concerns a specific skill (e.g., "Is this code secure?"), the engine weights by **domain-specific Competence**.

**Scenario:** Keystone A and B disagree on a Tech verification.

| Keystone | C_tech | Effective Weight |
|----------|--------|------------------|
| A | 95 | Higher multiplier |
| B | 82 | Lower multiplier |

**Resolution:** Keystone A's assessment carries more weight for this specific transaction. The system grants authority to whoever has the deeper proven track record in that ESCO skill.

**Formula:**
```
Effective_Vouch = base_vouch × (C_domain / C_domain_max)
```

#### 8.4.3 Uncertainty Flag (Automated Hold)

When two Keystones in the **same domain** with **similar reputation** disagree on a verification, the system triggers an Automated Hold.

**Process:**
1. Problem status changes from "Verified" → "Under Peer Review"
2. Market Adjustment triggers: Bounty increases (two experts can't agree = officially "Complex")
3. Third independent Keystone (or high-rep Pillar) must weigh in as Tie-Breaker
4. Tie-Breaker knows their Judgment Accuracy (J) is on the line

**Trigger Conditions:**
```
IF |C_A - C_B| < 10 AND both are Keystone/Pillar in domain
THEN trigger Uncertainty Flag
```

#### 8.4.4 Stochastic Jury (The Supreme Court)

For fundamental disagreements about Integrity or social behavior (e.g., "This person is a great leader" vs. "This person is toxic"), the dispute escalates to Governance.

**Process:**
1. 5 randomly selected Keystones from **Logic & Audit** pillar are summoned
2. Jurors review evidence with skin in the game (J score at risk)
3. Majority rules with one special option:

**"Let the Graph Decide" Ruling:** If the Jury determines the disagreement is subjective style rather than objective fraud, they may rule neutrally. Both Keystones keep their positions, and the user's score remains at the mathematical midpoint until more work provides clarity.

#### 8.4.5 Cost of Disagreement

To prevent weaponizing disagreement to slow down rivals:

| Outcome | Consequence |
|---------|-------------|
| Jury finds disagreement is **subjective** | No penalty; both positions stand |
| Jury finds one Keystone **objectively wrong** | Losing Keystone: J penalty (-0.03) |
| Jury finds **bad faith** disagreement | Losing Keystone: Slash trigger (30%) |

#### 8.4.6 Resolution Summary

| Disagreement Type | Who Wins? | Mechanism |
|-------------------|-----------|-----------|
| **Simple Vouching** | The Math | Reputation lands at weighted average |
| **Technical Verification** | The Specialist | Multiplier favors higher ESCO competence |
| **Integrity/Social** | The Jury | Random peers review and vote |
| **Subjective Style** | The Future | User stays at lower tier until more work clarifies |

#### 8.4.7 The "Otak" Philosophy

A "Conflicting Vouch" is valuable signal. It tells the system: *"This user is controversial or operating at the edge of known limits."*

The engine responds by **slowing reputation growth** until uncertainty is resolved through more work. This is not punishment—it's epistemic humility encoded in mathematics.

**Key Insight:** In a Markov system, disagreement doesn't create deadlock. It creates data that the Graph uses to find equilibrium.

### 8.5 Cross-Pillar Arbitration

When disputes involve users from different pillars (e.g., Tech vs. Culture), the system needs a mechanism to prevent "pillar tribalism."

#### 8.5.1 The "Otak vs. Hati" Problem

**Scenario:** A Tech Keystone and a Culture Keystone disagree on whether a solution is valid. The Tech person says "It works, the code is correct." The Culture person says "It violates local norms, it's harmful."

**Neither is wrong in their domain.** Both assessments are valid within their expertise.

#### 8.5.2 Multi-Pillar Jury

For cross-pillar disputes, the Stochastic Jury composition changes:

| Standard Jury | Cross-Pillar Jury |
|---------------|-------------------|
| 5-7 from relevant domain | 2 from each disputed pillar + 1 from Logic & Audit |
| Domain-specific expertise | Multi-perspective deliberation |
| Majority rules | Requires cross-pillar majority |

**Cross-Pillar Majority:** The verdict must have at least one vote from each pillar represented. A 3-2 split where all 3 are from the same pillar does NOT count as valid majority.

#### 8.5.3 Resolution Paths

| Finding | Outcome |
|---------|---------|
| **Tech correct, Culture override** | Solution valid but flagged "Use with cultural caution" |
| **Culture correct, Tech override** | Solution rejected; solver keeps partial rep for technical effort |
| **Both valid, irreconcilable** | Solution accepted in Tech domain only; excluded from Culture leaderboards |
| **Neither convincing** | Return to Uncertainty Flag; more evidence needed |

#### 8.5.4 Pillar Sovereignty Principle

**Core Rule:** No pillar can unilaterally override another pillar's domain-specific assessment.

- A Tech Keystone cannot declare a Culture assessment "wrong" (only "irrelevant to Tech")
- A Culture Keystone cannot declare a Tech verification "wrong" (only "harmful despite correctness")

This prevents "Otak" (logic) from dominating "Hati" (heart) or vice versa.

### 8.6 Account Termination Protocol

What happens when a user leaves, dies, or is permanently banned?

#### 8.6.1 Voluntary Exit

A user may voluntarily terminate their account:

| Action | Consequence |
|--------|-------------|
| **Request Exit** | 30-day cooling off period |
| **During Cooling Off** | Can cancel; all functions normal |
| **After 30 Days** | Account enters "Memorial" state |

**Memorial State:**
- Profile visible but marked "Inactive (Voluntary Exit)"
- No new vouches can be given or received
- Existing vouches continue contributing but decay over time (see 8.6.4 Memorial Influence Fading)
- Historical contributions preserved for transparency
- **Vouch Budget: Frozen, NOT reallocated** (see 8.6.4)

#### 8.6.2 Death Protocol

When evidence confirms a user has died:

1. **Verification:** Requires 3 Keystone attestations OR official documentation
2. **Transition:** Account enters "Memorial (Deceased)" state
3. **Legacy:** Contributions attributed to "Estate of [Username]"
4. **Vouch Budget:** Frozen, NOT reallocated (see 8.6.4)
5. **Governance:** Cannot vote; historical votes preserved

**Why Preserve?** The dead user's vouches were made with judgment. Redistributing their budget would change meaning. Their influence fades naturally through inactivity, but their past decisions stand.

#### 8.6.3 Permanent Ban (System-Initiated)

For users banned due to fraud:

| Action | Consequence |
|--------|-------------|
| **Ban Trigger** | Confirmed fraud (100% slash) |
| **Immediate** | Account frozen; all vouches burned |
| **Cascade** | Recursive slash to vouchers (per Section 6.5) |
| **Permanent** | Account marked "Terminated (Fraud)"; cannot recreate |
| **Vouch Budget** | Destroyed (burned to GDF), NOT reallocated |

**Sybil Prevention:** Banned users' identifying information is hashed and stored to prevent re-registration.

#### 8.6.4 The "No Reallocation" Principle

**When a user exits (voluntary, death, or ban), their Vouch Budget is NEVER redistributed to other users.**

| Exit Type | Vouch Budget Fate |
|-----------|-------------------|
| **Voluntary Exit** | Frozen; decays naturally over time |
| **Death** | Frozen as Memorial; influence fades through normal decay |
| **Fraud Ban** | Burned to GDF (contributes to system weather) |

**Why No Reallocation?**

The Vouch Budget represents *that specific person's judgment capacity*. It's not a transferable asset like money. When someone dies or leaves:

- Their past vouches remain valid (they made those decisions)
- Their *future* vouching capacity simply doesn't exist anymore
- Reallocating budget would imply their judgment can be "inherited" — it cannot

**Memorial Influence Fading:**

Instead of sudden reallocation, Memorial accounts fade naturally:

```
Memorial_Influence(t) = Original_Influence × e^(-λ_memorial × t)
```

| Parameter | Value |
|-----------|-------|
| **Memorial Decay Rate (λ_memorial)** | 0.023 (30-day half-life) |
| **Minimum Influence** | 5% of original (floor) |

After ~6 months, a Memorial account's remaining vouches carry minimal weight, but the historical record remains.

**Edge Case — Vouch Chain Collapse:**

If a critical voucher (e.g., Genesis Node) dies and their Memorial influence decays, users who depended heavily on that single vouch will see gradual reputation decline.

**Mitigation:** Dashboard warns users: "⚠️ 60%+ of your reputation depends on a single voucher. Diversify recommended."

---

## 9. Attack Vectors & Defenses

| Attack | Defense |
|--------|---------|
| **Sybil (bots)** | Integrity layer + Peer Challenge + Markov math + Identity tiers (bots have zero impact) |
| **Vouch-Ring (collusion)** | Topological analysis + Cycle dampening + Reciprocity dampening (0.7×) + Temporal burst detection |
| **Cartel Amplification** | Community conductance analysis + intra-cluster dampening (§9.2) |
| **Vouch Budget Gaming** | Fixed epoch budget caps total vouch power (§5.3) |
| **Exit Scam (hijacking)** | Vouch Latency (14-day bleed-in); vouch can be burned |
| **Matthew Effect** | Vouch Budget + 20% Novice slots |
| **Metadata Fraud** | Recursive Slash for both solver and verifier |
| **Genesis Corruption** | Triangulation + Sunset Protocol + 2.0x Genesis Multiplier |
| **Permanent Dynasty** | 90-day competence decay + 10-month Genesis sunset |
| **Identity Gaming: Delayed Verification** | Grace period tied to account creation date (not verification date) |
| **Identity Gaming: Verify-Then-Downgrade** | Identity level downgrades disabled by default |
| **Identity Gaming: Grace Period Farming** | Email + phone verification barriers; cost > 30-day benefit |
| **Skeptical Vouch Griefing** | Dampening floor (30% max) + Reputation stake (§5.3.2) |
| **Stigma Anchoring (permanent skeptical)** | Skeptical vouch auto-expiry (90d) + renewal stake (§5.3.2) |
| **Dispute Flooding (suspension grief)** | Dispute stake + quorum + rate limits + percentile gate (§5.5.1) |
| **Tier Cliff Manipulation** | Continuous percentile-based mechanics replace hard tier gates (§3.3) |

### 9.1 Identity Gaming Attack Vectors

#### Attack: Delayed Verification

**Strategy:**
1. Attacker creates account
2. Stays in grace period (Anonymous but 1.0x multiplier)
3. Attempts to maintain grace period indefinitely

**Defense:**
- Grace period tied to **account creation date**, not verification date
- After 30 days, identity multiplier applies regardless
- No way to "reset" grace period

---

#### Attack: Verify-Then-Downgrade

**Strategy:**
1. Attacker verifies identity (gains 1.0x multiplier)
2. Builds reputation
3. Downgrades to Anonymous (hoping to keep reputation but hide identity)

**Defense:**
- Identity level downgrades **disabled by default** (`allow_downgrade = false`)
- Once verified, cannot return to Anonymous/Pseudonymous
- Configuration option exists for special cases (e.g., witness protection) but requires system admin action

---

#### Attack: Grace Period Farming

**Strategy:**
1. Attacker creates multiple accounts
2. Uses each during 30-day grace period at full power
3. Abandons accounts after grace period ends
4. Creates new accounts to repeat

**Defense:**
- Email verification required (rate-limited per IP/device)
- Phone verification for Pseudonymous+ (expensive for attacker)
- Grace period benefit is **only 30 days of 1.0x**, after which multiplier drops
- Cost/benefit: Effort to create account > 30 days of limited activity value

---

### 9.2 Collusion Detection

#### Reciprocity Dampening

Mutual vouch pairs (A→B and B→A both active and positive) are a basic
form of collusion. Both edges in a reciprocal pair receive a dampening
factor (default: 0.7×) applied to their effective weight.

- Only applies when both edges are positive vouches
- Skeptical + positive pairs are exempt
- Dampening is multiplicative with other dampening factors

#### Temporal Vouch Correlation

Coordinated vouch bursts — where N vouches arrive at the same target
within a short window — are flagged as potential cartel coordination:

- Window: 24 hours (configurable)
- Minimum burst size: 3 vouches (configurable)
- Dampening: 0.5× applied to all burst vouches (configurable)

This detects "vouch bombing" where a coalition simultaneously endorses
a target to boost them past a percentile threshold.

#### Community Conductance Analysis

Beyond individual cycles and reciprocal pairs, the system detects
organized cartels using graph community structure analysis:

1. Communities are identified via label-propagation or Louvain algorithm
2. For each community, graph conductance is computed:  
   `conductance = external_edges / min(internal_volume, external_volume)`
3. Suspicious communities (`conductance < 0.1` AND `internal_density > 0.8`
   AND `size >= 5`) receive intra-community edge dampening (default: 0.5×)

This catches sophisticated cartels that maintain a few strategic external
edges to avoid cycle detection while amplifying reputation internally.

---

## 10. The Burn Mechanism

When a user is slashed for fraud, their reputation doesn't simply disappear — a portion is "burned" into a Global Difficulty Floor, temporarily raising the bar for everyone. This creates collective accountability: fraud doesn't just hurt the fraudster, it affects the entire community.

### 10.1 Collective Accountability

**Core Insight:** If your neighbor is a fraud, it eventually makes your work harder. This creates hyper-vigilance throughout the network.

- **Without Burn:** "Fraud is someone else's problem. I just focus on my own work."
- **With Burn:** "If I see suspicious activity and don't report it, my own earning rate drops when fraud is discovered. I have skin in the game for community health."

### 10.2 Global Difficulty Floor (GDF)

When fraud is detected:

```
FRAUD DETECTED: User A (R = 80)
        │
        ▼
R_A → 0 (slashed as before)
        │
        ▼
Burned_R = 80 × Burn_Rate (0.1) = 8 units
        │
        ▼
Global_Difficulty_Floor += 8
```

The GDF affects reputation earning for everyone:

**R_earned = R_base × (1 / (1 + GDF_normalized))**

Where GDF_normalized = Global_Difficulty_Floor / Total_System_Reputation

### 10.3 GDF Decay

The Global Difficulty Floor is temporary:

**GDF(t) = GDF(0) × e^(-λ_gdf × t)**

| Parameter | Value |
|-----------|-------|
| **Burn Rate** | 10% of slashed reputation |
| **GDF Half-Life** | 14 days |
| **Max GDF Impact** | 20% earning reduction cap |

### 10.4 Game Theory Implications

**Self-Regulating Immune System:**
- More fraud → Higher GDF → Harder to earn rep → More incentive to catch fraud early
- Less fraud → Lower GDF → Easier earning → System health maintained

**Prevents Fraud Fatigue:**
In systems without collective consequence, users become desensitized to fraud. With Burn, every fraud event has tangible impact — keeping the community engaged in prevention.

**Sabotage Protection:**
An attacker cannot weaponize the Burn against the community because they lose 100% of their reputation while only 10% burns. The cost/benefit is always net negative for the attacker.

### 10.5 GDF Weather Report

To make the Burn Mechanism tangible and actionable, the GDF is displayed as a **public "Weather Report"** on @tandangIndex. Abstract percentages become visceral, shared experience.

**Weather Status Levels:**

| GDF Range | Weather | Icon | Public Message |
|-----------|---------|------|----------------|
| 0-5% | **Cerah** (Clear) | ☀️ | "Clear skies. System healthy. Keep building." |
| 5-10% | **Berawan** (Cloudy) | 🌤️ | "Light clouds forming. Stay vigilant." |
| 10-15% | **Hujan** (Rain) | 🌧️ | "Rain incoming. Community audit recommended." |
| 15-20% | **Badai** (Storm) | ⛈️ | "Storm warning. Active fraud detected. All hands on deck." |

**Display Integration:**
- @tandangIndex shows current weather in every query response
- Dashboard prominently features weather status
- Push notifications when weather changes (especially degradation)
- Weekly "Weather Forecast" summarizing GDF trends

**Example @tandangIndex Response:**
```
@tandangIndex @user123

Tier: Contributor ◆◆
Domain: Tech & Build (ESCO 2.5)
Status: Active

🌤️ System Weather: Berawan (GDF +7%)
    "Light clouds forming. Stay vigilant."
```

**Why Weather Metaphor Works:**
- Universal understanding (everyone talks about weather)
- Removes blame from individuals, focuses on collective state
- Creates shared vocabulary ("the weather's bad lately")
- Fits Indonesian cultural context (weather is daily conversation)

### 10.6 Weather Heroes

Users who actively contribute to lowering the GDF receive public recognition as **Weather Heroes** — gamifying the community cleanup process.

**How to Become a Weather Hero:**

| Action | GDF Impact | Hero Points |
|--------|------------|-------------|
| Report fraud that leads to confirmed slash | GDF eventually decays | +50 |
| Successful verification that prevents fraud | Prevents GDF increase | +20 |
| Shadow Tier audit (as assigned Keystone) | 10% of mentee earnings → GDF pool | +10 per audit cycle |
| Contribute to GDF Recovery Pool voluntarily | Direct GDF reduction | +5 per unit |

**GDF Recovery Pool:**

A special fund that accelerates GDF decay. The recovery pool divides the standard decay result, so a larger pool means faster GDF reduction:

**GDF_decay_accelerated = standard_decay / (1 + Pool_Factor)**

Where standard_decay = GDF(t) × e^(-λ_gdf × t) and Pool_Factor = GDF_Recovery_Pool / Total_GDF

Sources of the pool:
- 10% of Shadow Tier earnings (Mentorship Tax)
- Voluntary contributions from high-rep users
- Portion of slashing penalties (optional parameter)

**Weather Hero Recognition:**

| Hero Level | Points Required | Badge | Perks |
|------------|-----------------|-------|-------|
| **Penjaga Cuaca** (Weather Watcher) | 100 | 🌱 | Public recognition |
| **Pembersih Langit** (Sky Cleaner) | 500 | 🌿 | +5% Judgment Score boost |
| **Pahlawan Badai** (Storm Hero) | 2000 | 🌳 | Eligible for Governance proposals |
| **Legenda Cerah** (Clear Sky Legend) | 10000 | 🏔️ | Permanent badge, Genesis-equivalent trust |

**Leaderboard:**
- Weekly "Weather Heroes" leaderboard on @tandangIndex
- Seasonal recognition (quarterly "Pahlawan Musim")
- Heroes featured in system announcements during weather improvements

**Why This Works:**
- Turns abstract "community health" into concrete, achievable goals
- Creates positive-sum competition (everyone benefits from lower GDF)
- Provides alternative path to status beyond just solving problems
- Recognizes the often-invisible labor of system maintenance

---

## 11. Composability Framework

The Markov Credential Engine is built on **entity-agnostic primitives** that can be composed by application layers without modification to core domain logic.

### 11.1 Design Principle

**Primitives, Not Applications.** The domain layer provides pure behavioral primitives. Platform-specific logic (Gotong Royong, Freelance, Q&A, Governance) belongs in the application layer, not domain.

```
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                          │
│   Gotong Royong │ Freelance │ Q&A Forum │ Governance            │
│                                                                 │
│   Composes primitives with entity-specific targets:             │
│   - EndorsementTarget::problem(uuid)                            │
│   - VerificationTarget::proposal(uuid)                          │
│   - ContributionTarget::document(uuid)                          │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                       DOMAIN PRIMITIVES                         │
│                                                                 │
│   Endorsement          │ Entity-agnostic vouching for targets   │
│   MultiVerification    │ Consensus-based verification           │
│   ContributionAggregate│ Multi-contributor authorship           │
│   MultiProposer        │ Co-proposer credit                     │
│   CollaborativeProblem │ Multi-solver work                      │
│   Contribution         │ Individual work commitment             │
│                                                                 │
│   All use generic Target types: { id: UUID, target_type: str }  │
└─────────────────────────────────────────────────────────────────┘
```

### 11.2 Target Abstraction

Each primitive operates on a **generic target** rather than a hardcoded entity ID:

| Primitive | Target Type | Example Targets |
|-----------|-------------|-----------------|
| Endorsement | `EndorsementTarget` | problem, solution, proposal, content |
| MultiVerification | `VerificationTarget` | solution, proposal, contribution, content |
| VerificationRecord | `VerifiableTarget` | solution, proposal, content |
| VerifierAssignment | `VerifiableTarget` | solution, proposal, content |
| ContributionAggregate | `ContributionTarget` | solution, document, proposal, research |

**Structure:**
```
Target {
    id: UUID,           // The entity's unique identifier
    target_type: String // Discriminator: "problem", "solution", etc.
}
```

### 11.3 Composability Benefits

| Benefit | Description |
|---------|-------------|
| **Platform Independence** | Same endorsement logic works for problems, proposals, or content |
| **Reduced Duplication** | One verification primitive serves solutions, governance, and moderation |
| **Future Extensibility** | New entity types require no domain changes |
| **Testing Simplicity** | Primitives tested once, composed freely |

### 11.4 Application Composition Examples

**Problem Endorsement (Community Help):**
```rust
let target = EndorsementTarget::problem(problem.id());
let endorsement = Endorsement::new(target, endorser_id, tier, j_score, reason)?;
aggregate.add_endorsement(endorsement)?;
```

**Governance Proposal Verification:**
```rust
let target = VerificationTarget::proposal(proposal.id());
let verification = MultiVerification::new(target, required_verifiers)?
    .with_consensus_type(ConsensusType::SuperMajority);
```

**Document Co-Authorship:**
```rust
let target = ContributionTarget::document(document.id());
let contributions = ContributionAggregate::new(target, primary_author_id);
contributions.add_contributor(Contributor::new(coauthor_id, ContributionRole::CoAuthor))?;
```

---

## 12. Technical Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        ACTION LAYER                             │
│         Submit │ Verify │ Solve │ Vouch │ Appeal                │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     TANDANG SKILL API                           │
│   Skill extraction │ ESCO tagging │ Difficulty estimation       │
│   Bahasa Indonesia NLP │ ESCO-ID extensions │ Transferability   │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EVENT PROCESSOR                            │
│       Records all actions │ ESCO tagging │ Timestamps           │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     MARKOV CALCULATOR                           │
│  Trust matrix rebuild │ Decay application │ Sybil detection     │
│  Topological analysis │ Transferability (τ) │ GDF application   │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     REPUTATION STORE                            │
│  Integrity scores │ Competence (per ESCO skill) │ Judgment (J)  │
│  Historical snapshots │ Slash records │ Global Difficulty Floor │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                       OUTPUT LAYER                              │
│    @tandangIndex API │ CV Hidup (ESCO-tagged) │ Permissions     │
└─────────────────────────────────────────────────────────────────┘
```

### 12.1 Tandang Skill API

A self-hosted skill extraction and classification service that powers domain anchoring:

**Core Capabilities:**
- Extracts ESCO skills from problem text, CVs, and job descriptions
- Supports Bahasa Indonesia via multilingual embeddings (upgradeable to IndoBERT)
- Maintains ESCO-ID taxonomy for Indonesian cultural extensions
- Provides Stage 1 AI difficulty estimation
- Calculates transferability coefficients between skills

**API Endpoints:**
```
POST /extract-skills         → skills from text
POST /extract-occupations    → occupations from text
POST /estimate-difficulty    → AI difficulty score
GET  /skill/{id}             → skill details
GET  /taxonomy/tree          → full taxonomy hierarchy
GET  /transferability/{a}/{b}→ τ coefficient between skills
POST /cv-hidup/generate      → generate living CV structure
```

**Architecture:**
- Initial deployment uses inference services (HuggingFace, multilingual sentence-transformers)
- Upgradeable to self-hosted IndoBERT for Bahasa Indonesia optimization
- ESCO data imported from official EU releases
- ESCO-ID governed by Matan Genesis nodes

**Implementation Note:** The Skill API is currently embedded in the domain
crate (`crates/domain/src/problem/`) rather than deployed as a separate
microservice. Microservice extraction is planned for a future release when
operational scaling requirements justify the infrastructure overhead.

### 12.2 Adversarial Simulation Framework

The engine includes an agent-based simulation framework (`crates/simulation/`)
for empirically validating game-theoretic properties. Five agent archetypes
model adversarial behavior:

- **HonestAgent**: Baseline — genuine contributions and vouches
- **StrategicAgent**: Optimizes for maximum reputation with minimum effort
- **SybilAgent**: Creates fake identities and dense internal vouch networks
- **GriefingAgent**: Uses skeptical vouches and slashes to suppress targets
- **CartelAgent**: Coordinates with allies for mutual amplification

Success criteria: Honest agents must always outperform strategic agents
given equal contribution. Sybil, griefing, and cartel strategies must
have net-negative ROI.

#### Validated Scenarios

The following scenarios are run as tests to ensure ongoing fairness guarantees:

| Scenario | Composition | Pass Criteria | Status |
|----------|-------------|---------------|--------|
| Baseline | 1000 HonestAgents | Score distribution follows expected power law | ✅ Passing |
| Sybil | 5% SybilAgents | Sybil net ROI < 0 | ✅ Passing |
| Strategic | 10% StrategicAgents | HonestAgent mean > StrategicAgent mean | ✅ Passing |
| Griefing | 1 GriefingAgent vs 1 target | Griefing agent loses more than victim | ✅ Passing |
| Cartel | 20-member CartelAgent | Cartel captures ≤ 10% of top positions | ✅ Passing |

If any scenario fails after a parameter change, the change is rejected until
calibration is adjusted. Calibration decisions will be documented as Architecture
Decision Records in `docs/adr/`.

### 12.3 Event Finality & Deterministic Epochs

The Markov Credential Engine operates as a **deterministic state machine**
over an append-only event log. All nodes that process the same event
sequence in the same order MUST produce identical reputation vectors.

#### 12.3.1 Canonical Event Log

All state-changing operations (vouch, slash, contribution, dispute,
verification, epoch transition) are recorded as immutable events with:

- **Event ID:** UUID v4 (globally unique)
- **Sequence Number:** Monotonically increasing within the log
- **Timestamp:** Wall-clock time of submission (informational only)
- **Ordering:** Events are ordered by sequence number, NOT timestamp

Idempotency: duplicate Event IDs are silently ignored.

#### 12.3.2 Epoch Boundaries

Epoch transitions are explicit events in the log:

```
EpochBoundary {
    epoch_id: u64,
    events_included: Range<SequenceNumber>,
    config_hash: Hash,
    previous_state_hash: Hash,
}
```

State transition is a pure function:
```
State_{t+1} = f(State_t, Events[epoch_boundary.events_included], Config_t)
```

Any node can verify correctness by replaying events from genesis.

#### 12.3.3 Ordering Rules

When vouch and slash events cross within the same epoch:

| Scenario | Rule |
|----------|------|
| Vouch created, then target slashed (same epoch) | Slash applies; vouch is burned as part of cascade |
| Slash processed, then new vouch arrives (same epoch) | Vouch targets a slashed user → rejected |
| Concurrent slashes on overlapping vouch chains | Process in sequence number order; each cascade sees the results of prior slashes |

#### 12.3.4 Jury Randomness

Jury selection RNG is seeded deterministically from:
```
seed = Hash(epoch_id || dispute_id || previous_state_hash)
```

This ensures all nodes select the same jury for the same dispute,
without requiring an external randomness beacon for MVP.

#### 12.3.5 MVP: Centralized Canonical Log

For the initial deployment, the canonical event log is a PostgreSQL
database with SERIALIZABLE transaction isolation. A single leader
node processes epoch transitions. Federation is planned for future
releases via log replication + deterministic replay.

#### 12.3.6 Future: Federated / BFT Operation

When multiple independent operators run nodes:
- Event log backed by a BFT consensus layer (e.g., Raft, Tendermint)
- Epoch results are content-addressed (hash of inputs + outputs)
- Third parties can challenge by replaying and comparing hashes
- VRF-based jury randomness replaces hash-based seeds

---

## 13. Output Layer

The engine produces three primary outputs:

### 13.1 @tandangIndex (Social Media Integration)

Real-time reputation query via social media mention. Users can check anyone's:
- Tier (Novice → Keystone)
- Domain expertise (ESCO skills)
- Activity status (active vs. decaying)

### 13.2 CV Hidup (Living CV)

The primary exportable credential. Key feature: it is dynamic, not static.

- **Dynamic QR:** The CV is a live link, not a static PDF. If the user becomes inactive, their "Pillar" status visibly decays to "Contributor" in real-time
- **ESCO skill(s)** with percentile ranking (EU-compatible)
- **ESCO-ID skills** for Indonesian-specific competencies
- Verified contributions (anonymized if needed)
- Integrity score tier
- Timestamp of export (credentials are time-sensitive due to decay)

### 13.3 Proof of Reality (PoR)

For Field/Social tasks, verification requires:
- Multi-perspective media (Solver + independent Verifier)
- Geolocated, timestamped photos/videos
- AI audit for metadata tampering and AI-generated artifacts

---

## 14. Parameters Summary

| Parameter | Value | Symbol |
|-----------|-------|--------|
| Base Slash Percentage | 50% | S |
| Level Decay Factor | 0.5 | δ |
| Review Threshold | 0.7 | θ |
| Max Cascade Depth | 3 levels | — |
| Min Penalty (stop threshold) | 5% | — |
| Competence Half-Life | 90 days | — |
| Inactivity Trigger (Type A) | 90 days | — |
| Inactivity Trigger (Type B) | 30 days | — |
| Inactivity Trigger (Type C) | 60 days | — |
| Inactivity Trigger (Type D) | 14 days | — |
| vouch_budget_factor | 0.3 | Fraction of R allocated as total vouch budget |
| Vouch Latency Period | 14 days | — |
| Genesis Monthly Decay | 10% | — |
| Genesis Fraud Multiplier | 2.0x | — |
| Verifier Liability Multiplier | 1.5x | — |
| Judgment Threshold (Shadow) | J < 0.3 | J |
| Novice-Claimable Slots | 20% | — |
| Same occupation transfer | 80% | τ |
| Same group transfer | 40% | τ |
| Related groups transfer | 15% | τ |
| Unrelated groups transfer | 0% | τ |
| Transversal skills transfer | 100% | τ |
| Stochastic Jury Size | 5-7 | — |
| Shadow Tier Duration | 30 days | — |
| Burn Rate | 10% | — |
| GDF Half-Life | 14 days | — |
| Max GDF Impact | 20% | — |
| **Mentorship Tax (to Auditor)** | 15% | — |
| **Mentorship Tax (to GDF Pool)** | 10% | — |
| **Shadow User Retention** | 75% | — |
| **GDF Weather: Cerah** | 0-5% | ☀️ |
| **GDF Weather: Berawan** | 5-10% | 🌤️ |
| **GDF Weather: Hujan** | 10-15% | 🌧️ |
| **GDF Weather: Badai** | 15-20% | ⛈️ |
| **Weather Hero: Penjaga Cuaca** | 100 pts | 🌱 |
| **Weather Hero: Pembersih Langit** | 500 pts | 🌿 |
| **Weather Hero: Pahlawan Badai** | 2000 pts | 🌳 |
| **Weather Hero: Legenda Cerah** | 10000 pts | 🏔️ |
| **Disagreement J Penalty (wrong)** | -0.03 | J |
| **Disagreement Slash (bad faith)** | 30% | S |
| **Domain Sovereignty Threshold** | 10 pts | C |
| **Re-Vouch Window (Grace Period)** | 7 days | — |
| **Vouch Withdrawal Rate Limit** | 2 per 30 days (configurable via `vouch.withdrawal_cooldown_days` + `vouch.withdrawal_max_per_window`) | — |
| **Vouch Withdrawal J Penalty** | -0.01 | J |
| **Problem Claim Timeout** | 7 days | — |
| **Problem Verification Timeout** | 14 days | — |
| **Verified Challenge Period** | 3 days | — |
| **Auto-Verified Challenge Period** | 7 days | — |
| **Problem Expiration** | 30 days | — |
| **Domain Efficiency: Healthy** | E ≥ 0.9 | — |
| **Domain Efficiency: Sluggish** | E ≥ 0.7, < 0.9 | — |
| **Domain Efficiency: Backlogged** | E ≥ 0.5, < 0.7 | — |
| **Domain Efficiency: Critical** | E < 0.5 | — |
| **Domain Efficiency Hit** | -5% earning | — |
| **Backlog Bounty Multiplier** | 1.2x | — |
| **Abandon J Penalty (1st)** | -0.01 | J |
| **Abandon J Penalty (2nd)** | -0.02 | J |
| **Abandon J Penalty (3rd+)** | -0.05 | J |
| **Abandon Claim Ban (3rd+)** | 7 days | — |
| **Cross-Pillar Jury Size** | 2+2+1 | — |
| **Account Exit Cooling Off** | 30 days | — |
| **Memorial Decay Rate** | 0.023 (~30d half-life) | λ_memorial |
| **Memorial Influence Floor** | 5% of original | — |
| **Identity: Anonymous Multiplier** | 0.5 | ID_Mult |
| **Identity: Pseudonymous Multiplier** | 0.75 | ID_Mult |
| **Identity: Verified Multiplier** | 1.0 | ID_Mult |
| **Identity: Public Multiplier** | 1.2 | ID_Mult |
| **Identity Grace Period** | 30 days | — |
| **Identity Grace Period Multiplier** | 1.0 | — |
| **Identity Downgrade Allowed** | false | — |
| **Contribution Type A Half-Life** | 365 days | — |
| **Contribution Type B Half-Life** | 180 days | — |
| **Contribution Type C Half-Life** | 180 days | — |
| **Contribution Type D Half-Life** | 120 days | — |
| **Platform: Task-Based Multiplier** | 1.0 | — |
| **Platform: Discussion-Based Multiplier** | 0.8 | — |
| **Platform: Content-Based Multiplier** | 0.9 | — |
| **Platform: Hybrid Multiplier** | 1.0 | — |
| **Peer Consensus Min Reviews** | 5 | — |
| **Peer Consensus Approval Threshold** | 60% | — |
| **Quality Spectrum Min Score** | 6.0 | — |
| **Skeptical Vouch Multiplier** | 0.75 | — |
| **Skeptical Vouch Dampening** | 0.1 per skeptical | — |
| **PageRank Damping Factor** | 0.85 | α |
| **PageRank Convergence Threshold** | 1e-6 | ε |
| **PageRank Max Iterations** | 100 | — |
| **Min Population (Tier Display)** | 5 | — |
| **Min Population (Upper Tiers)** | 20 | — |
| **Skeptical Vouch Max Duration** | 90 days | — |
| **Skeptical Vouch Renewal Cooldown** | 7 days | — |
| **Dispute Stake Fraction** | 3% of disputer's R (min 0.05) | — |
| **Suspension Quorum** | 2 independent disputes | — |
| **Max Open Disputes Per User** | 3 | — |
| **Dispute Target Cooldown** | 14 days | — |
| **Dispute Min Percentile** | 30 | — |
| **Frivolous Dispute J Penalty** | -0.03 | J |
| **Upheld Dispute J Reward** | +0.02 | J |
| **AI Difficulty Min Bound** | 0.1 | — |
| **AI Difficulty Max Bound** | 0.9 | — |
| **AI Audit Sampling Rate** | 5% | — |
| **AI Divergence Threshold** | 0.3 | — |
| **Jury RNG Seed** | Hash(epoch_id ‖ dispute_id ‖ state_hash) | — |
| **Epoch Event Ordering** | Sequence number (not timestamp) | — |
| **MVP Consensus** | Single-leader PostgreSQL (SERIALIZABLE) | — |

---

## Appendix B: Implementation Conformance Matrix

This matrix tracks the implementation status of whitepaper features against the domain code, API endpoints, and test coverage.

### Core Reputation System

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §3.1 | Dual-layer scoring (R_e + W_g) | ✅ | BDD | Implemented in ReputationService |
| §3.2 | PageRank-based flow (α, teleport, dangling, convergence) | ✅ | BDD + Unit | Formal spec (PR-12); code already implements column-stochastic, α=0.85, uniform teleport, dangling mass redistribution |
| §3.3 | Tier assignment (percentile-based) | ✅ | Unit + BDD | Using TierConfig (99/90/60); Small-N policy with min_population guards (PR-13) |

### Contribution Types

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §5.1.1 Type A | Defined problems verification | ✅ | BDD | Problem/Solution flow |
| §5.1.1 Type B | Continuous tracking | ✅ | BDD | ActivityLog integration |
| §5.1.1 Type C | Peer consensus (competence-weighted) | ✅ | Unit + BDD | C_eff ≥ 0.3 qualification |
| §5.1.1 Type D | Social impact (vouch + tier) | ✅ | Unit + BDD | 1.5×/1.2×/1.0× multipliers |

### Vouch System

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §5.3 | Vouch budget calculation | ✅ | Unit + BDD | Formula: Budget = R × budget_factor; per-vouch = Budget / Active_Vouches |
| §5.3.1 | Identity tier multipliers | ✅ | Unit | 0.5/0.75/1.0/1.2 |
| §5.3.2 | Positive/Skeptical vouch | ✅ | BDD | Skeptical multiplier 0.75 |
| §5.5.1 | Vouch lifecycle states | ✅ | Unit + BDD | Active/Suspended/Withdrawn/Burned/Decayed |
| §5.5.2 | Voluntary withdrawal | ✅ | BDD | Rate limit: 2 per 30 days |
| §5.5.3 | Cascading burn on slash | ✅ | BDD | Judgment penalties applied |
| §5.3.2 | Skeptical vouch expiry (90d auto-expire) | ✅ | Unit + BDD | Stake returned, dampening recalculated (PR-14) |
| §5.5.1 | Dispute spam protection (stake + quorum + rate limits) | ✅ | Unit + BDD | 12 unit tests + 6 BDD scenarios (PR-15) |

### Decay & Epoch

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §5.2 | Exponential decay (per type) | ✅ | Unit + BDD | Type A:365d, B:180d, C:180d, D:120d |
| §5.4 | AI difficulty guardrails (bounded, audit, divergence) | ✅ | Unit | Clamping [0.1,0.9], 5% audit sampling, 0.3 divergence threshold (PR-16) |
| §5.4 | Epoch job (recalculation) | ✅ | BDD | Weekly batch processing |
| §5.4 | Tier assignment in epoch | ✅ | Unit | Uses same tier_from_percentile() |
| §12.3 | Event finality & deterministic epochs | ✅ | Unit | Deterministic state machine spec; jury RNG seeded from epoch_id+dispute_id+state_hash (PR-17) |

### Genesis Layer

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §7.3 | Genesis decay W_g(t) = W_g(0) × 0.9^t | ✅ | Unit + BDD | Monthly retention 0.9 |
| §7.3 | Sunset threshold | ✅ | Unit | Default: 35.0 rapid (~10mo), configurable to 1.0 gradual (~44mo) |
| §7.4 | Matan Genesis context | ✅ | BDD | ESCO-ID integration |

### Slash & Recovery

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §6.4 | Judgment scoring (J) | ✅ | Unit + BDD | Threshold J < 0.3 triggers Shadow |
| §6.5 | GDF (Good Deeds Fund) recovery | ✅ | BDD | Weekly decay job |
| §8.3 | Shadow Tier recovery path | ✅ | BDD | 30-day recovery period |
| §8.3.1 | Mentorship Tax (75/15/10) | ✅ | BDD | Auditor assignment flow |

### Governance

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §8.1 | Stochastic jury selection | ✅ | BDD | Deterministic seeded selection from eligible pool (§12.3.4) |
| §8.2 | Novice on-ramps (20% rule) | ✅ | BDD | Problem difficulty targeting |
| §8.4 | Uncertainty flow (tie-breaker) | ✅ | BDD | 3rd verifier assignment |
| §8.5 | Cross-pillar arbitration | ✅ | BDD | 2+2+1 jury structure |

### Domain Efficiency

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §9 | Efficiency tracking (E = V/(V+A)) | ✅ | BDD | 7-day rolling window |
| §9 | Hysteresis (E<0.5 trigger, E≥0.7 clear) | ✅ | BDD | Hit activation logic |
| §9 | Earning reduction formula | ✅ | BDD | Exponential decay on contributors |
| §9 | Exemptions (cold start, active verifiers) | ✅ | Unit + BDD | <10 problems, 3+ verifications |

### Account Lifecycle

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §8.6.1 | Voluntary exit (30-day cooling-off) | ✅ | BDD | Cancellable during window |
| §8.6.2 | Death attestation (3 required) | ✅ | BDD | Keystone/Pillar validation |
| §8.6.3 | Memorial accounts | ✅ | BDD | 30-day half-life decay |
| §8.6.4 | Vouch budget burned (not redistributed) | ✅ | BDD | No reallocation on exit |

### Slash Protocol

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §6.1 | Slash trigger conditions | ✅ | Unit + BDD | ConfirmedFraud, QualityViolation, etc. |
| §6.2 | Verifier's liability | ✅ | BDD | Cascade to approving verifiers |
| §6.3 | Recursive penalty formula | ✅ | Unit + BDD | Depth-weighted cascade with dampening |
| §6.5 | Cascade algorithm | ✅ | BDD | Slash event propagation |
| §6 | Skeptical-collusion detection | ✅ | Unit + BDD | Skeptical-vouch-then-slash pattern detection (PR-3) |

### Weather System (GDF)

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §10.1 | Collective accountability | ✅ | BDD | Community-wide GDF contributions |
| §10.2 | Global Difficulty Floor (GDF) | ✅ | Unit + BDD | Floor calculation formula |
| §10.3 | GDF decay | ✅ | Unit + BDD | Weekly decay job |
| §10.5 | GDF Weather Report | ✅ | Unit + BDD | Weather state (Clear/Cloudy/Stormy/Typhoon) |
| §10.6 | Weather Heroes (+50/+20/+5) | ✅ | Unit + BDD | Hero tiers, fraud report/prevention/GDF points (PR-5) |
| §10.6 | Hero point idempotency | ✅ | Migration | Unique index on (user_id, source_type, source_id) |

### Vouch Adversarial Scenarios

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §5.3 | Full J × I × ID multiplier | ✅ | Unit + BDD | Three-factor vouch budget formula (PR-1) |
| §5.5 | Adversarial vouch lifecycle (VL-019–024) | ✅ | BDD | 6 scenarios: withdraw, dedup, quarantine, rate limit, identity downgrade, rollback (PR-4) |
| §8.1 | Competence-weighted jury finalization | ✅ | Unit + BDD | C_eff weighted verdict tallying (PR-2) |

### Adversarial Simulation (§12.2)

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §12.2 | Simulation framework (`crates/simulation/`) | ✅ | Unit | 5 agent archetypes, SimState, SimScenario, SimResult with Gini coefficient (PR-9) |
| §12.2 | Scenario execution & calibration | ✅ | Unit | All 5 scenarios passing: baseline, sybil, strategic, griefing, cartel (PR-10) |
| §12.2 | Whitepaper alignment & congruency fixes (G-1–G-5) | ✅ | Unit | Decay clarification, bleed-in test, auto-shadow test, GDF formula fix, Skill API note (PR-11) |

### Phase 2 Additions (PR-12 through PR-17)

| Section | Feature | Status | Test Coverage | Notes |
|---------|---------|--------|---------------|-------|
| §3.2 | PageRank formal spec (teleport, dangling, α, convergence) | ✅ | — | Whitepaper-only; code already correct (PR-12) |
| §3.3 | Small-N percentile policy (min population guards) | ✅ | Unit + BDD | `min_population_for_tiers=5`, `min_population_for_upper_tiers=20` (PR-13) |
| §5.3.2 | Skeptical vouch expiry (90d auto-expire + renewal) | ✅ | Unit + BDD | Stake returned on expiry, 7d renewal cooldown (PR-14) |
| §5.5.1 | Dispute spam protection (stake + quorum + rate limits) | ✅ | Unit + BDD | 12 unit tests + 6 BDD scenarios (PR-15) |
| §5.4 | AI difficulty guardrails (bounded, audit, divergence) | ✅ | Unit | Clamping [0.1,0.9], 5% audit sampling, 0.3 divergence threshold (PR-16) |
| §12.3 | Event finality & deterministic epochs | ✅ | Unit | Deterministic state machine spec; jury RNG seeded from epoch_id+dispute_id+state_hash (PR-17) |

### Architecture Conformance

| Requirement | Status | Notes |
|-------------|--------|-------|
| Signal derivation (domain-layer) | ✅ | All signals computed by ContributionService |
| VouchQuery port (dependency inversion) | ✅ | Clean separation from TrustGraph ownership |
| Percentile-based tier assignment (unified) | ✅ | Same logic in API persistence + epoch job |
| Competence-weighted peer reviews (C_eff ≥ 0.3) | ✅ | Type C qualification check |
| Active vouch definition (Type D 1.5× multiplier) | ✅ | Only Active state qualifies |

### Legend

- ✅ **Implemented**: Feature fully implemented with test coverage
- 🚧 **Partial**: Core logic exists but needs configuration/policy decision or CI validation
- ❌ **Not Implemented**: Planned but not yet built
- **BDD**: Behavior-driven tests in `tests/bdd/features/`
- **Unit**: Unit tests in `markov-engine/crates/*/tests/`

---

**— END OF WHITEPAPER —**

*Pro-Competence. Siapa pun yang memecahkan masalah, menang.*

BALUNGPISAH — February 2026
