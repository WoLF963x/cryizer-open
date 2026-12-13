# CryizEr

![kernel checks](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/WoLF963x/cryizer-open/main/status.json)

CryizEr is not open source. It is open proof.

The code is closed. The rules, the fingerprints and the test status are public. Anyone can verify that the system did not change without notice. No one can see how it is built.

## What this repository holds

01. **Rule fingerprints.** The SHA-256 of the rules in force. A changed fingerprint means a changed rule.
02. **Genesis.** The fingerprint of line 0 of the ledger. Every entry after it inherits from it.
03. **Ledger anchors.** Head hashes of the ledger, published at fixed intervals. A rewritten past does not match its anchor.
04. **Test status.** The result of every kernel run. A failed check is published as failed.
05. **Releases.** Signed builds for members.

## What this repository does not hold

Source code. Member data. Keys. Prices that are not in force.

## Operating rules

- One formula for every member. The owner included.
- A rule change is announced before it applies. It applies forward only.
- Every movement of value issues a sealed receipt. A receipt that is not in the ledger is not a receipt.
- Trust is earned in three layers: the device, the address, the seal. One layer alone opens nothing.

## Verify

```
sha256sum rules.json
```

Compare the result with `proof/rules.sha256`. Equal values mean the rules you were shown are the rules in force.

---

CryizEr runs on ByteNex. · [bytenex.net](https://bytenex.net)
