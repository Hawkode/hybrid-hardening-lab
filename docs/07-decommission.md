# 7. Decommission the lab tenant

The Entra ID P2 trial behind phases 2 and 3 ends on 6 Dec 2026. This phase takes the hybrid lab apart in a safe order, records what blocked tenant deletion and why, and keeps DC01 for the next lab.

Status: in progress. Tenant cleared on 2 Dec 2026; final tenant deletion from January 2027, once the P2 subscription is deleted.

## Order

Remove whatever could lock you out first and the accounts you need to finish last.

| # | Step | Why this order |
|---|---|---|
| 1 | Export and screenshot | Nothing can be checked after it's gone |
| 2 | Pause sync on DC01 | Stops DC01 writing back while the tenant is emptied |
| 3 | Turn sync off in the tenant | Synced users become cloud-only, so they can be deleted |
| 4 | Delete CA policies | No policy can block the admin halfway through |
| 5 | Delete the access package and catalog | Packages point at groups |
| 6 | Delete app registrations | Includes the one Entra Connect created |
| 7 | Delete groups | Group-based licences must come off first |
| 8 | Delete users | Keep the admin, break-glass and tenant creator accounts |
| 9 | Cancel the P2 trial | Last subscription blocking deletion |
| 10 | Clear what the delete check flags | LinkedIn app, enterprise apps, Azure check |
| 11 | DC01 clean-up | Uninstall Entra Connect, remove its AD account |
| 12 | Delete the tenant | Only when every check is green |

## 1. Export

`Any machine with Microsoft.Graph > PowerShell > run`
```powershell
Connect-MgGraph -Scopes "Policy.Read.All"
New-Item C:\LabExport -ItemType Directory -Force | Out-Null
Get-MgIdentityConditionalAccessPolicy -All | ConvertTo-Json -Depth 10 | Out-File C:\LabExport\ca-policies.json
```
Plus screenshots of the user, group and CA lists.

## 2. Pause sync on DC01

`DC01 > PowerShell (admin) > run`
```powershell
Set-ADSyncScheduler -SyncCycleEnabled $false
Get-ADSyncScheduler | Select-Object SyncCycleEnabled
```
Result: `False`.

## 3. Turn sync off in the tenant

Uninstalling Entra Connect doesn't turn sync off for the tenant; the tenant setting has to change too. The `Microsoft.Graph.Beta` module wasn't installed, so the request goes straight to the beta endpoint through the same session.

`Any machine with Microsoft.Graph > PowerShell > run`
```powershell
Connect-MgGraph -Scopes "Organization.ReadWrite.All"
$id = (Invoke-MgGraphRequest GET "https://graph.microsoft.com/beta/organization").value[0].id
Invoke-MgGraphRequest PATCH "https://graph.microsoft.com/beta/organization/$id" -Body @{ onPremisesSyncEnabled = $false }
(Invoke-MgGraphRequest GET "https://graph.microsoft.com/beta/organization/$id").onPremisesSyncEnabled
```
Result: the last line prints nothing (`$null`), not `False`. Once sync is off, Graph reports no value. The portal confirmed it: `Entra Connect > Connect Sync` shows "Not installed" and "Sync has never run".

## 4-8. Empty the tenant

Inventory first (read-only):
```powershell
Connect-MgGraph -Scopes "User.Read.All","Group.Read.All","Application.Read.All","Policy.Read.All","EntitlementManagement.Read.All"
Get-MgUser -All | Select-Object DisplayName, UserPrincipalName
Get-MgGroup -All | Select-Object DisplayName, GroupTypes
Get-MgApplication -All | Select-Object DisplayName, AppId
Get-MgIdentityConditionalAccessPolicy -All | Select-Object DisplayName, State
Get-MgEntitlementManagementAccessPackage -All | Select-Object DisplayName
```

| Object | Count | How |
|---|---|---|
| CA policies | 3 | `Remove-MgIdentityConditionalAccessPolicy` in a loop |
| Access package and catalog | 1 each | Portal: remove assignments, delete policies, delete package, then catalog |
| App registrations | 5 | `Remove-MgApplication` in a loop |
| Groups | 14 | `Remove-MgGroup`; 2 needed their licences removed first |
| Users | 54 | Preview list, checked, then deleted in the portal |

Groups with group-based licensing refuse to delete ("A group with active licenses assigned cannot be deleted"). Remove the licences, then delete:
```powershell
$skus = @((Get-MgGroup -GroupId $g.Id -Property assignedLicenses).AssignedLicenses.SkuId)
Set-MgGroupLicense -GroupId $g.Id -AddLicenses @() -RemoveLicenses $skus
Remove-MgGroup -GroupId $g.Id -ErrorAction Stop
```

Users to delete, previewed before anything changed:
```powershell
$targets = Get-MgUser -All -Property Id,DisplayName,UserPrincipalName,UserType |
  Where-Object { $_.UserPrincipalName -notmatch '#EXT#' -and $_.UserPrincipalName -notmatch '^(admin|breakglass)@' }
"$($targets.Count) users will be deleted"
```
Kept until the end: the admin, the break-glass account, and the account that created the tenant.

## 9. Cancel the P2 trial

`admin.microsoft.com > Billing > Your products > Microsoft Entra ID P2 Trial > Cancel subscription`

- Recurring billing was already off and there's no payment method on the billing account, so nothing could be charged.
- After cancelling: status **Disabled**, deleted by Microsoft on 1 Jan 2027. "Delete subscription" stays greyed out until then.
- The tenant itself isn't deleted with the subscription. It stays on Entra ID Free until it's deleted by hand.

## 10. The delete tenant check

`Entra ID > Overview > Manage tenants > tick tenant > Delete` lists what still blocks deletion. Read it, don't confirm.

| Check | 2 Dec 2026 | Action |
|---|---|---|
| Users | Blocked | Last two accounts go on deletion day |
| LinkedIn application | Cleared | `Delete LinkedIn application` link on the check page |
| App registrations | Cleared | Step 6 |
| Enterprise applications | Cleared | Remove service principals (below) |
| License-based subscriptions | Blocked | Clears when Microsoft deletes the P2 |
| Microsoft Azure subscriptions | Blocked | Needs elevated access to check; none exist |

```powershell
Connect-MgGraph -Scopes "Application.ReadWrite.All"
Get-MgServicePrincipal -All | ForEach-Object {
  try { Remove-MgServicePrincipal -ServicePrincipalId $_.Id -ErrorAction Stop; "Removed: $($_.DisplayName)" }
  catch { "Skipped: $($_.DisplayName)" } }
```
Most lines say "Skipped": Microsoft's own apps can't be removed and don't block deletion.

Azure check: `Entra ID > Properties > Access management for Azure resources > Yes`, then `portal.azure.com > Subscriptions` showed 0 of 0. Turned back to `No` afterwards.

## 11. DC01 clean-up

Planned:
- `DC01 > Settings > Apps > Microsoft Entra Connect Sync > Uninstall`
- `ADUC > View > Advanced Features > Users` > delete the `MSOL_` sync account (check its description first)
- Verify: no `ADSync` service in `services.msc`

## 12. Delete the tenant

Planned for January 2027:
- Turn on Access management for Azure resources
- Delete the break-glass and tenant creator accounts, then empty `Users > Deleted users`
- `Manage tenants > Delete > Refresh` > every check green > `Delete`

## Gotchas

- **The tenant creator isn't a guest.** Its UPN has `#EXT#`, but `UserType` is `Member`, so a guest filter didn't exclude it. Filter on `#EXT#` too, and read every preview list before deleting.
- **Loop output can lie.** A `"Deleted: ..."` line after `Remove-MgGroup` printed even when the delete failed. Use `-ErrorAction Stop` with `try/catch`.
- **Personal accounts can't use the Microsoft 365 admin center.** The tenant creator owns billing but couldn't sign in there ("Login is not supported for consumer users without business presence"). The Global Admin cancelled the trial instead.
- **The check page can't see Azure without elevation.** It stays yellow until access management for Azure resources is on.
- **Entra ID Free can't be cancelled** on an MCA billing account, and doesn't need to be.

## Lab vs production

- In production, decommissioning a tenant needs data retention checks, legal holds and an approved change. The lab had nothing to keep.
- Turning sync off in a production tenant converts every synced user to cloud-only. Do it only as part of a planned migration.
- Cancelling a paid subscription takes it straight to Disabled. Check that nothing else depends on it first.
