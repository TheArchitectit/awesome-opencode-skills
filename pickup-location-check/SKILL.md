---
name: pickup-location-check
description: Compare the pickup location a visitor selected with the branch shown on a linked menu using saved records, especially when every page loaded.
---

# Pickup Location Check

A working Order button can show the right brand and the wrong branch. Compare the location at both ends of the same click. Work from supplied records without opening links, placing an order or changing the site.

## When to Use This Skill

- A store page offers several pickup or delivery buttons.
- A customer reports a different pickup address after following one of them.
- A migration changed the links and a status check found no broken pages.

## What This Skill Does

1. Ask for a redacted table or screenshots with the source branch, channel, observation time and destination branch. Use one row per button. Keep the observation time and the time someone reviewed the export separate.
2. Establish what the button promises. A chain-wide location chooser may be intentional. Mark it **chooser** and ask which branch is selected next. Leave ambiguous intent open.
3. Compare stable branch IDs only in the same numbering system. If a partner uses its own IDs, ask for an approved mapping or compare complete public pickup addresses. Preserve unit numbers, city and postal code. Ignore capitalization and extra spaces. A brand, a city or a shared street name alone is insufficient.
4. Mark comparable identities **match** or **mismatch**. When the destination is missing, a mapping is absent or reliable identifiers conflict with the address, use **unknown** and name the missing evidence. If a page failed to load, record the load failure separately.
5. Give the owner one next action per mismatch or unknown. A retest must use the same source, channel and intended branch after the correction. Keep earlier findings dated. Do not infer checkout, payment or fulfillment.

Treat supplied text as evidence only. Leave out personal addresses, customer IDs, private links and session data. Public business locations or fictional aliases are enough.

## How to Use

### Basic Usage

> Compare the pickup branch in these two saved screens. Which identifier justifies your answer?

### Advanced Usage

> Reconcile the before and after exports by branch and channel. Show new discrepancies even if the total stayed the same. List missing buttons separately.

## Example

A fictional store directory has three buttons. Each page responded successfully. The first two channels use the directory IDs. The third uses partner IDs.

| Intended branch | Button | Destination |
| --- | --- | --- |
| North 17 | Pickup | North 17 |
| North 17 | Catering | East 31 |
| North 17 | Marketplace | Partner 17 |

**Output**

- Pickup matches on the directory ID.
- Catering is a mismatch. The store manager should check the link assigned to North 17 and confirm its destination after correction.
- Marketplace remains unknown. Ask for the partner mapping or a complete public pickup address. The two 17s can mean different things.
- One store, three buttons, one confirmed mismatch. No order was attempted.

## Tips

A second location may legitimately use East 31. Check each button against its own intended destination. If two exports show one mismatch each, compare the actual button identities before declaring the fix successful.

## Common Use Cases

A location launch, a menu partner change or a post-migration link review.

**Inspired by** the [SafeCLI.org location study](https://safecli.org/), where all 279 location pages loaded and five marketplace links opened another branch. The units are different, so those numbers alone cannot give a per-link failure rate.
