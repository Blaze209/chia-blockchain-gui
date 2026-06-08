[CRITICAL] Allowance Bypass via Command Bypass List
Vulnerable Code
packages/gui/src/electron/permissions/permissions.ts:133 — resolvePermission()

Root Cause
In `resolvePermission`, the check for whether a command is in the `pair.bypass` list occurs before the allowance (spending limit) check. When a command is found in the bypass list, the function returns an `allowDecision()` which, by default, uses a `NOOP` commit function. This results in two critical failures:
1. The spending limit is completely ignored for bypassed commands.
2. The actual amount spent is not debited from the `usedMojos` tracking, meaning even if subsequent non-bypassed commands are checked, the previous large spends are "invisible" to the allowance logic.

Attack Path
1. Attacker (malicious dApp) requests a small, legitimate-looking transaction (e.g., 0.01 XCH) and encourages the user to check "Don't ask again for this command" in the Electron confirmation dialog.
2. If the user approves and checks the box, `chia_sendTransaction` (or the relevant command) is added to the dApp's `bypass` list in `dapp-pairs.yaml`.
3. Attacker can now call `chia_sendTransaction` with an unlimited amount (e.g., 1,000,000 XCH).
4. `resolvePermission` reaches line 133, sees the command in `bypass`, and returns `allowDecision()`.
5. The transaction is sent to the wallet/daemon and executed without any user prompt and without hitting any allowance limit.

PoC
./run_poc.sh
# Expected output:
# --- Allowance Bypass PoC ---
# ...
# 4. Dapp tries to spend 100 XCH (way over 1 XCH limit)
#   Decision: allow
#   Used mojos remains: 600000000000
#   Used mojos now: 600000000000
#
# [!] VULNERABILITY CONFIRMED:
#     1. Dapp spent 100 XCH which is 100x its allowance.
#     2. The spend was AUTO-ALLOWED because of the bypass list.
#     3. The spend was NOT EVEN DEBITED from the allowance tracking!

Impact
Critical. Any paired dApp that a user has trusted with "Don't ask again" for a single transaction type can bypass all spending limits and drain the user's entire wallet. This defeats the primary security purpose of the XCH allowance system.

Fix
Commands in the `bypass` list should still be subject to the allowance check and must debit the allowance if they are spending commands. The bypass check should either:
1. Be moved after the allowance check, or
2. For spend-class commands in the bypass list, it should still calculate the charge and return an `allowDecision` with a proper `makeCommit(pair.topic, charge)` instead of a `NOOP`.

However, the safest approach is that "bypass" (Don't ask again) should only apply to the *prompting* part of the permission resolution, not the *allowance* part.

Status
CONFIRMED
