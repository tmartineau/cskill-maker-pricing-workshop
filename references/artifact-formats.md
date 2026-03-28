# Artifact Format Templates

## Unit Cost Breakdown Template

```markdown
# Unit Cost Breakdown: [Product Name]

## Materials

| Item | Unit Cost | Quantity Per Unit | Cost Per Unit |
|------|----------|------------------|--------------|
| [Material 1] | $[X] / [unit] | [amount] | $[X.XX] |
| [Material 2] | $[X] / [unit] | [amount] | $[X.XX] |
| ... | | | |
| **Materials Total** | | | **$[X.XX]** |

## Labor

| Task | Time Per Unit | Rate | Cost Per Unit |
|------|:---:|:---:|:---:|
| [Production step 1] | [X] min | $[X]/hr | $[X.XX] |
| [Production step 2] | [X] min | $[X]/hr | $[X.XX] |
| [Business tasks] | [X] min | $[X]/hr | $[X.XX] |
| **Labor Total** | **[X] min** | | **$[X.XX]** |

*Labor rate: $[X]/hr (user's chosen rate)*
*Business tasks include: photography allocation, listing maintenance, customer service avg*

## Packaging & Shipping Supplies

| Item | Cost Per Unit |
|------|:---:|
| [Packaging item 1] | $[X.XX] |
| [Packaging item 2] | $[X.XX] |
| [Shipping supplies] | $[X.XX] |
| **Packaging & Supplies Total** | **$[X.XX]** |

## Overhead (Allocated Per Unit)

| Item | Monthly Cost | ÷ Est. Monthly Units | Per Unit |
|------|:---:|:---:|:---:|
| [Overhead item 1] | $[X] | [N] | $[X.XX] |
| [Overhead item 2] | $[X] | [N] | $[X.XX] |
| **Overhead Total** | | | **$[X.XX]** |

## Total Unit Cost Summary

| Category | Cost |
|----------|:---:|
| Materials | $[X.XX] |
| Labor | $[X.XX] |
| Packaging & Supplies | $[X.XX] |
| Overhead | $[X.XX] |
| **Total Before Fees** | **$[X.XX]** |

*Platform fees are calculated separately because they depend on the sale price.*
```

---

## Platform Fee Comparison Template

```markdown
# Platform Fee Comparison: [Product Name]

## Fee Calculation at $[Price]

| Fee Component | Etsy | Amazon Handmade | Gumroad | Shopify |
|--------------|:---:|:---:|:---:|:---:|
| Listing fee | $[X] | — | — | — |
| Transaction/referral fee | $[X] ([%]) | $[X] (15%) | $[X] (10%) | — |
| Payment processing | $[X] | included | included | $[X] |
| Monthly subscription | — | $[X] | — | $[X] |
| **Total fees per sale** | **$[X]** | **$[X]** | **$[X]** | **$[X]** |
| **Effective fee rate** | **[X]%** | **[X]%** | **[X]%** | **[X]%** |

*Shopify's effective per-unit fee assumes [N] sales/month to amortize the subscription.*

## Fee Impact at Multiple Price Points

| Price Point | Etsy Fees | Amazon Fees | Margin After Fees (Etsy) | Margin After Fees (Amazon) |
|:---:|:---:|:---:|:---:|:---:|
| $[X] | $[X] ([%]) | $[X] ([%]) | $[X] ([%]) | $[X] ([%]) |
| $[Y] | $[X] ([%]) | $[X] ([%]) | $[X] ([%]) | $[X] ([%]) |
| $[Z] | $[X] ([%]) | $[X] ([%]) | $[X] ([%]) | $[X] ([%]) |

## Etsy Offsite Ads Impact

*Etsy charges an additional 15% on sales from offsite ads. Approximately [X]% of sales
may come through offsite ads.*

| Metric | Without Offsite Ads | With Offsite Ads |
|--------|:---:|:---:|
| Total fees at $[price] | $[X] ([%]) | $[X] ([%]) |
| Margin per unit | $[X] ([%]) | $[X] ([%]) |
| Blended margin (est.) | — | $[X] ([%]) |

## Platform Recommendation

**Primary platform:** [Platform] — [why]
**Consider also:** [Platform] — [why, if applicable]
```

---

## Margin Analysis Table Template

```markdown
# Margin Analysis: [Product Name] at $[Price]

## Per-Unit Breakdown

| Line Item | Amount |
|-----------|-------:|
| **Revenue** | **$[X.XX]** |
| Less: Materials | ($[X.XX]) |
| Less: Labor | ($[X.XX]) |
| Less: Packaging & Supplies | ($[X.XX]) |
| Less: Platform Fees ([platform]) | ($[X.XX]) |
| Less: Overhead Allocation | ($[X.XX]) |
| **Net Margin Per Unit** | **$[X.XX]** |
| **Margin Percentage** | **[X]%** |

## Volume Projections

| Scenario | Units/Month | Monthly Revenue | Monthly Costs | Monthly Profit |
|----------|:---:|:---:|:---:|:---:|
| Conservative | [N] | $[X] | $[X] | $[X] |
| Realistic | [N] | $[X] | $[X] | $[X] |
| Optimistic | [N] | $[X] | $[X] | $[X] |

## Break-Even Analysis

- **Fixed monthly costs:** $[X] (subscriptions, tools, workspace)
- **Margin per unit:** $[X]
- **Break-even volume:** [N] units/month
- **Reality check:** [Is this achievable? How does it compare to competitor sales velocity?]

## Sensitivity Analysis

| Scenario | Impact on Margin | New Margin % | Viable? |
|----------|:---:|:---:|:---:|
| Material costs +15% | -$[X]/unit | [X]% | [Yes/Tight/No] |
| Platform fees +2% | -$[X]/unit | [X]% | [Yes/Tight/No] |
| 10% holiday discount | -$[X]/unit | [X]% | [Yes/Tight/No] |
| 50% volume month | same margin, less total | — | Fixed costs: [covered/not] |
| 5% return rate | -$[X] avg/unit | [X]% | [Yes/Tight/No] |

## Margin Health Assessment

**Overall: [Healthy / Workable / Tight / Concerning]**

[Brief assessment: where the margins are strong, where they're vulnerable, and what to
watch as the business scales.]
```

---

## Pricing Brief Template

The Pricing Brief is the final compiled deliverable. It packages all findings into a
reference document for launch and ongoing pricing decisions.

```markdown
# Pricing Brief: [Product Name]

## Executive Summary

[2-3 sentences: What was priced, what the recommended price is, and why it works.
Lead with the recommendation.]

**Recommended Price: $[X]**
**Net Margin: [X]% ($[X] per unit)**

## 1. Product Summary

**Product:** [Specific description — what it is, how it's made]
**Target customer:** [From Validation Brief or user description]
**Platform(s):** [Where it will sell]
**Production method:** [Handmade / batch / digital / hybrid]
**Production capacity:** [Units per week/month the maker can produce]

## 2. Full Cost Breakdown

### Direct Costs Per Unit

| Category | Items | Cost |
|----------|-------|-----:|
| Materials | [itemized list] | $[X.XX] |
| Labor | [X] min @ $[X]/hr | $[X.XX] |
| Packaging | [itemized list] | $[X.XX] |
| Shipping supplies | [itemized list] | $[X.XX] |
| **Direct cost total** | | **$[X.XX]** |

### Platform Fees (at $[recommended price])

| Platform | Fee Breakdown | Total Fee | Effective Rate |
|----------|--------------|:---------:|:--------------:|
| [Primary] | [itemized] | $[X.XX] | [X]% |

### Overhead (Allocated Per Unit)

| Item | Per Unit |
|------|--------:|
| [items] | $[X.XX] |
| **Overhead total** | **$[X.XX]** |

### All-In Unit Cost

| | Amount |
|---|------:|
| Direct costs | $[X.XX] |
| Platform fees | $[X.XX] |
| Overhead | $[X.XX] |
| **Total cost per unit** | **$[X.XX]** |

*This is the floor. Below this price, every sale loses money.*

## 3. Market Context

**Competitive pricing range:** $[X] - $[Y] (from [source: Validation Brief / research])
**Market positioning:** [Premium / Mid-market / Accessible]
**Key pricing differentiators:** [What justifies the price relative to competition]

## 4. Pricing Recommendation

**Recommended price: $[X]**

**How I arrived at this price:**
- Cost-plus floor (cost × [markup]): $[X]
- Market range: $[X] - $[Y]
- Value-based assessment: $[X] - $[Y]
- **Selected price: $[X]** — [reasoning for the specific number]

**Pricing psychology applied:** [Any charm pricing, anchoring, or signaling considerations]

## 5. Margin Analysis

### Per-Unit Economics

| | Amount |
|---|------:|
| Revenue | $[X] |
| Total costs | ($[X]) |
| **Net margin** | **$[X] ([X]%)** |

### Volume Scenarios

| Scenario | Units/Mo | Monthly Revenue | Monthly Profit | Annual Profit |
|----------|:---:|:---:|:---:|:---:|
| Conservative | [N] | $[X] | $[X] | $[X] |
| Realistic | [N] | $[X] | $[X] | $[X] |
| Optimistic | [N] | $[X] | $[X] | $[X] |

### Break-Even

- Fixed monthly costs: $[X]
- Units to break even: [N]
- Time to break even (at realistic volume): [X] months

### Sensitivity Check

| If This Happens... | Margin Impact | Still Viable? |
|---|---|---|
| Materials +15% | [X]% → [Y]% | [Yes/No] |
| Platform fees +2% | [X]% → [Y]% | [Yes/No] |
| 10% holiday sale | [X]% → [Y]% | [Yes/No] |

## 6. Pricing Structure

[If applicable — tiers, bundles, product ladder. If single pricing is appropriate, say so.]

### Recommended Structure

[Description of any tiers, bundles, or add-ons with specific prices and margins for each]

### Future Considerations

[Structural additions to consider after 3-6 months of sales data]

## 7. Key Risks & Recommendations

**Risks to monitor:**
- [Specific risk with mitigation strategy]
- [Specific risk with mitigation strategy]

**When to revisit pricing:**
- [Trigger: cost change, volume milestone, seasonal shift, platform fee change]

**Recommended next step:** Take this brief to the **Positioning Workshop** to develop
messaging and market positioning that communicates the value behind this price.

## Appendix: Cost Assumptions & Data Sources

| Assumption | Value | Source | Confidence |
|-----------|-------|--------|:---:|
| [Material cost] | $[X] | [where this came from] | [High/Medium/Low] |
| [Labor rate] | $[X]/hr | [user-selected] | [High/Medium/Low] |
| [Volume estimate] | [N]/mo | [source] | [High/Medium/Low] |
```

### Brief Quality Checklist

Before finalizing the Pricing Brief, verify:

- [ ] Every cost category is accounted for — materials, labor, packaging, shipping supplies,
      platform fees, and overhead
- [ ] Labor is included at a specific hourly rate the user chose consciously
- [ ] Platform fees are calculated precisely for the recommended price, not estimated
- [ ] The cost floor is clearly identified — the price below which every sale loses money
- [ ] The recommended price has clear reasoning connecting cost, market, and value
- [ ] Margin analysis includes sensitivity to realistic stress scenarios
- [ ] Break-even volume is stated and reality-checked against market demand
- [ ] Pricing structure (if applicable) is modeled with economics for each option
- [ ] Risks are specific and have mitigation strategies
- [ ] All numbers are traceable to their inputs — no mystery calculations
