# Policy Lab – MapleTech Secure Foundation

## Summary

This lab implements Azure Policy governance for a fictional company, **MapleTech Solutions**.
Three custom policies were authored and grouped into an initiative, **MapleTech Secure Foundation**,
which was assigned in `Enforce` (Deny) mode to a resource group. Enforcement was verified by
attempting non-compliant and compliant deployments via the Azure CLI against a live subscription.

All resources were created with `az` CLI commands (fully scripted, reproducible), and the resource
group was left clean afterward — no billable resources remain running.

- **Subscription**: Azure for Students (`98fe3316-7082-4299-bd73-cc87fb355015`)
- **Resource group**: `rg-policy-lab` (`canadacentral`)
- **Initiative**: `MapleTechSecureFoundation` ("MapleTech Secure Foundation"), category `Security`
- **Assignment**: `mapletech-secure-foundation-assignment`, `enforcementMode: Default` (i.e. Enforce)

## Policies

### 1. Only-CanadaCentral
- **File**: [`policy-definitions/only-canada-central.json`](policy-definitions/only-canada-central.json)
- **Effect**: `Deny`
- **Logic**: Denies any resource whose `location` does not equal the `allowedLocation` parameter
  (default `canadacentral`).

### 2. Require-ProjectName-Tag
- **File**: [`policy-definitions/require-projectname-tag.json`](policy-definitions/require-projectname-tag.json)
- **Effect**: `Deny`
- **Logic**: Denies any resource that does not have a `ProjectName` tag (parameterized tag name,
  default `ProjectName`).

### 3. Deny-Public-IP
- **File**: [`policy-definitions/deny-public-ip.json`](policy-definitions/deny-public-ip.json)
- **Effect**: `Deny`
- **Logic**: Denies creation of any resource of type `Microsoft.Network/publicIPAddresses`.

### Initiative: MapleTech Secure Foundation
- **File**: [`policy-definitions/mapletech-secure-foundation-initiative.json`](policy-definitions/mapletech-secure-foundation-initiative.json)
- Groups all three policies above under a single assignable initiative, category `Security`.

## How it was deployed (fully scripted via Azure CLI)

```bash
# 1. Create the three custom policy definitions
az policy definition create --name Only-CanadaCentral ...
az policy definition create --name Require-ProjectName-Tag ...
az policy definition create --name Deny-Public-IP ...

# 2. Group them into an initiative
az policy set-definition create --name MapleTechSecureFoundation --definitions ...

# 3. Create the target resource group
az group create --name rg-policy-lab --location canadacentral

# 4. Assign the initiative in Enforce mode
az policy assignment create \
  --name mapletech-secure-foundation-assignment \
  --policy-set-definition <initiative-id> \
  --scope <rg-policy-lab-id> \
  --enforcement-mode Default
```

Full command output/logs for every step are in [`logs/`](logs/).

## Test Cases

| # | Action | Expected | Result | Evidence |
|---|--------|----------|--------|----------|
| 1 | Deploy a resource outside Canada Central | ❌ Denied | ✅ Denied — see note below | [`logs/11-isolated-region-test.log`](logs/11-isolated-region-test.log) |
| 2 | Deploy Storage Account **without** `ProjectName` tag | ❌ Denied | ✅ Denied | [`logs/08-test-storage-no-tag.log`](logs/08-test-storage-no-tag.log) |
| 3 | Create a Public IP address | ❌ Denied | ✅ Denied | [`logs/07-test-publicip.log`](logs/07-test-publicip.log) |
| 4 | Deploy Storage Account in Canada Central **with** `ProjectName` tag | ✅ Allowed | ✅ Allowed | [`logs/09-test-storage-allowed.log`](logs/09-test-storage-allowed.log) |

**Note on test #1**: This subscription (Algonquin's "Azure for Students" tenant) already carries its
own tenant-level `Allowed locations` policy that restricts the *entire subscription* to
`canadacentral` before any resource-group-scoped policy is even evaluated (visible via
`az policy assignment list` → policy `f804e5ef616a484f9df87b1b`, parameter
`listOfAllowedLocations = ["canadacentral"]`). This made it impossible to literally deploy to East US
to prove *our* `Only-CanadaCentral` policy specifically (Azure's own guardrail blocks it one layer
earlier, with error code `RequestDisallowedByAzure` instead of `RequestDisallowedByPolicy`).

To prove our own policy's logic independently, we temporarily assigned `Only-CanadaCentral` on its
own with its parameter set to `canadaeast` instead of `canadacentral`, then attempted to deploy a
storage account in `canadacentral` (allowed by the tenant, but now disallowed by our test policy).
It was denied with `RequestDisallowedByPolicy`, `policyDefinitionName: Only-CanadaCentral`, confirming
the rule logic is correct. This isolated test assignment was deleted immediately afterward — only the
real `mapletech-secure-foundation-assignment` (parameter = `canadacentral`) remains assigned.

We did not provision an actual compliant VM for test #4's original "VM in Canada Central with tag"
scenario, to avoid incurring cost on a student subscription for a resource that would need to sit
running to be screenshotted. Instead, a Storage Account (tagged, in Canada Central) was deployed and
then deleted immediately after confirming success — proving the "Allowed" path through the same
initiative without leaving a billable resource running.

## Challenges and Lessons Learned

- **Tenant-level guardrails can shadow custom policies.** The college's own `Allowed locations`
  policy at the subscription scope pre-empted our resource-group-scoped policy for the region test,
  returning a different error code (`RequestDisallowedByAzure` vs `RequestDisallowedByPolicy`). This
  was a good reminder that policy evaluation happens across every applicable scope (management group
  → subscription → resource group), and the *first* denial wins — you have to check
  `az policy assignment list --disable-scope-strict-match` to see the full picture, not just what you
  assigned yourself.
- **`az policy definition create --rules` expects only the `policyRule` object**, not the full
  `{"properties": {...}}` wrapper used in the Portal's JSON view. Parameters go in a separate
  `--params` file containing just the `parameters` object. The JSON files under `policy-definitions/`
  keep the full Portal-style `properties` wrapper for readability/documentation; a small Python script
  extracted the CLI-shaped fragments at deploy time.
- **Windows Git Bash mangles leading `/subscriptions/...` resource IDs** into local file paths before
  handing them to `az` (an MSYS path-conversion quirk), producing a confusing
  `MissingSubscription` error with no obvious cause. Fixed by prefixing those calls with
  `MSYS_NO_PATHCONV=1`.
- **Cost-awareness matters even in "just testing policy" labs** — a real VM left running to prove an
  "Allowed" case would rack up cost on a student subscription. Substituting a Storage Account
  (effectively free, and deleted immediately) demonstrated the same enforcement decision without that
  risk.

## Video Demo

[Demo Video](https://youtu.be/2Tgk7SamlDw)
