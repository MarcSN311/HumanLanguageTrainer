# HumanLanguageTrainer — Design

Extract the unspoken rules of native-sounding language ("you wouldn't say it like that")
from human A/B judgments, as explicit, testable patterns.

## Principles

1. **Humans only judge.** Everything else — corpus ingestion, pattern discovery, test-pair
   construction, validation, naming, accepting/rejecting rules — is automatic.
2. **Minimal AI in the loop.** No generative model edits, judges, or describes text.
   The only learned model is a Universal Dependencies (UD) parser (tagging/parsing, never
   writing). AI-generated text exists only as the *object of study* (one of the corpora).
3. **Language-agnostic.** Patterns are expressed over UD (universal POS tags, dependency
   relations, morphological features) plus per-language lexical bindings that are mined,
   not hand-written.
4. **AI ≠ non-native.** Deviations are attributed to a source: `ai`, `l2`, `l2:<L1>`, or
   both. They differ in kind:
   - AI: mostly *statistical* (legal constructions, wrong frequency/distribution; too smooth).
   - L2: mostly *categorical* (errors, L1 interference, unidiomatic collocations).

## Human task

Shown two texts. The judge:
- picks the one that sounds more natural (required),
- optionally marks the span that feels off,
- optionally tags the other text: `sounds AI` / `sounds foreign` / `both` / `just bad`.

## Rule format

```yaml
id: auto-generated, deterministic hash of the pattern
type: error | idiom | distribution
source: [ai | l2 | l2:<L1>]          # inferred from evidence, not set by hand
detect:                               # structural query over UD parses
  match: sentence-initial token, deprel in {advmod, cc}, lemma in $CONNECTORS
  measure: rate per sentence          # distribution rules: a rate + threshold
  threshold: "> 0.25"
context: {register: ..., text_length: ...}   # optional conditions
bindings:                             # mined per language
  de: {CONNECTORS: [zudem, darüber hinaus, außerdem]}
  en: {CONNECTORS: [moreover, furthermore, additionally]}
transform:                            # optional deterministic tree edit (inject/remove)
  remove: delete matched token, re-capitalize next token
description: rendered from the pattern by template, never written by a model
belief: {ai: {mean, ci}, l2: {mean, ci}, per_language: {...}}
evidence: [pair ids]
status: candidate | testing | accepted | rejected | redundant
```

## Pipeline (all automatic)

### 1. Ingestion
- Native corpora: UD treebanks, pre-2022 web/forum text, Wikipedia.
- L2 corpora with native corrections: Lang-8 (multilingual), MERLIN, Falko.
- AI corpus: scripted generation with several models and prompts, mirroring the native
  corpora's topics and registers.
- Everything is parsed to UD (UDPipe/Stanza) once and stored.

### 2. Candidate discovery (statistics only)
- **Contrastive mining**: log-odds ratio with informative Dirichlet prior
  ("Fightin' Words", Monroe et al. 2008) over word n-grams, POS n-grams, dependency
  subtrees and function-word rates, for native-vs-AI and native-vs-L2.
- **Distribution features**: sentence-length variance, paragraph uniformity, list/triad
  frequency, punctuation profiles.
- **Span mining**: frequent-subtree mining over spans judges marked as "off".
- **Symbolic mutation** of existing rules: generalize (lemma → POS), specialize (add
  context), split, merge.
- **Cross-language bindings**: lexical lists transferred via statistical word alignment on
  parallel corpora (e.g. OPUS + eflomal), then re-validated per language.

### 3. Test-pair construction (no generative editing)
In order of preference:
1. **Natural minimal pairs**: learner sentence + native correction (Lang-8, MERLIN, Falko);
   atomic Wikipedia edits (WikiAtomicEdits).
2. **Matched pairs**: texts with vs. without the pattern, matched on topic, length and
   register (as in observational studies).
3. **Deterministic tree transforms**: inject/remove the pattern by a reversible UD edit,
   always paired with a **control edit** of the same size that does *not* touch the
   pattern. The measured effect is `T+R` vs `T+C`, not `T+R` vs `T`.

A pattern that is neither detectable symbolically nor testable via pairs does not enter the
loop.

### 4. Model and validation
- **Bradley–Terry / logistic model** over rule features predicts A/B choices; rule weights
  are the rule strengths. The rule set *is* the predictor — no neural judge.
- Per-judge reliability is modelled (judge random effects).
- Effects are estimated per source (ai / l2) and per language.
- **Lifecycle thresholds** (automatic):
  - accept: credible interval of the effect excludes 0 and adds held-out predictive power
    beyond the current rule set (ablation),
  - reject: posterior mass concentrated within ±ε of 0,
  - redundant: no added predictive power over correlated accepted rules,
  - unclear after budget: send to mutation (split/specialize) or archive.

### 5. Active selection
The next pair shown to a judge is the one with maximal expected information gain on the
rule weights (most uncertain / most disputed rules first; factorial designs for correlated
rules).

## Known limits
- Semantic/discourse-level AI tells (empty platitudes, summaries that add nothing) are only
  partially capturable with lexical and distribution features.
- Without a proxy judge, more human judgments are needed; natural minimal pairs make each
  judgment more informative.
- The UD parser is a learned model; its errors propagate into detection.

## Loop

```
corpora ─► UD parse ─► mining / span mining / mutation ─► candidate rules
                                                              │
         ┌────────────────────────────────────────────────────┘
         ▼
   active selection ─► pair finder (natural / matched / transform + control)
         │
         ▼
      human judgment (A/B, optional span + tag)
         │
         ▼
   Bradley–Terry update ─► accept / reject / redundant / mutate ─► back to candidates
```
