# Example 3 — The flake that was a product race

## Before

A payment-confirmation test fails about one run in twenty and is labelled flaky. The proposed remedy is a longer wait in the test, and deletion is discussed when the wait does not help. Nobody checks whether the product itself sometimes confirms payment before recording it.

## After

Root-cause work categorises the failure from evidence: the test waits on the correct condition, state is isolated, and the intermittent failure correlates with a real ordering race in the product's confirmation flow. The flake becomes a product bug, the test is kept as its witness, and after the product fix the test is run repeatedly under varied order and load until the old flip rate would certainly have shown.

Note: demonstrates QA-306, QA-308, QA-309 — root-cause before remedy, a flake can be a real bug, and one green run proves nothing (BAN-QA-154).
