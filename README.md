# CSSStyleSheet: insertRules() and insertAlreadyCreatedRules()

Author: Abdul Samad
Status: Proposal
Created: 2026-12-05

## Problem

Currently CSSStyleSheet only provides:

sheet.insertRule(rule, index)
sheet.deleteRule(index)

This only works for a SINGLE rule at a time.

Problems:
1. For bulk insertion, developers have to loop and call insertRule many times. This is slow and triggers multiple style recalculations.
2. There is no way to copy already created CSSRule objects from one stylesheet to another without converting to string (rule.cssText) and re-parsing them. This loses object identity and is inefficient.

## Proposed APIs

### 1. insertRules(cssText)

Inserts multiple rules from a single CSS text at once.

Example:
const rules = sheet.insertRules(".a{color:red} .b{color:blue}");
// rules = [CSSRule for .a, CSSRule for .b]

Should accept an optional index as second argument, like insertRule.

### 2. insertAlreadyCreatedRules(rules)

Inserts already created CSSRule objects without re-parsing.

It should accept:
- A single CSSRule
- An array of CSSRule
- A CSSRuleList

Examples:

// 1. Copy all rules
targetSheet.insertAlreadyCreatedRules(sourceSheet.cssRules);

// 2. Copy a single rule
targetSheet.insertAlreadyCreatedRules(sourceSheet.cssRules[0]);

// 3. Copy custom array
targetSheet.insertAlreadyCreatedRules([rule1, rule2]);

## Use Cases

1. CSS-in-JS libraries inserting hundreds of rules
2. Copying Constructed Stylesheets
3. DevTools and extensions copying styles
4. Design systems reusing same rules in multiple sheets
5. Performance: Avoid string serialization + parsing

## Alternatives Considered

1. Loop insertRule - Slow, multiple recalcs
2. Use adoptedStyleSheets with same sheet - Does not allow partial copy or modification
3. rule.cssText + insertRule - Loses identity, slow parsing

## Open Questions

1. Should insertRules return array or number of inserted rules?
2. Should insertAlreadyCreatedRules clone the rules or move them?
3. What should happen on invalid rule?

## References

Chromium Issue: https://issues.chromium.org/issues/587029493
