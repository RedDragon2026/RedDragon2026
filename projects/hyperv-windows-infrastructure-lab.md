# Hyper-V Windows Infrastructure Lab

I inventoried a Windows lab in Hyper-V and verified a 30.2 GB copy of the original Microsoft 365 Device Lab Kit. The lab included five Windows client VMs, a domain controller, and a Configuration Manager server.

## Troubleshooting case

The host was running low on storage. Before deciding what could be moved, I needed to establish what the ZIP contained and where the configured VM state lived.

| Check | What I found |
| --- | --- |
| Opened the ZIP with PowerShell and inspected its entries | The ZIP held three entries. Its largest entry was the 30.2 GB `Microsoft365DeviceLabKit.zpaq` package. |
| Inventoried Hyper-V VMs and checkpoints | Seven registered VMs were off. Four checkpoints were named `BASE`. The deployed environment had separate virtual disk and checkpoint files. |
| Copied the ZIP to removable storage with Robocopy | One file copied, with zero failures and zero mismatches reported. |
| Compared the source and destination with `Get-FileHash` | Both copies returned the same SHA-256 digest. |

```powershell
Get-VM | Select-Object Name, State
Get-VM | Get-VMSnapshot | Select-Object VMName, Name

# Substitute your source and destination folders.
$source = 'C:\LabSource'
$destination = 'D:\LabArchive'
$archive = 'Win11_25H2_Lab.zip'
robocopy $source $destination $archive /R:1 /W:1
if ($LASTEXITCODE -ge 8) { throw 'Robocopy reported a copy failure.' }

$sourceHash = (Get-FileHash (Join-Path $source $archive) -Algorithm SHA256 -ErrorAction Stop).Hash
$destinationHash = (Get-FileHash (Join-Path $destination $archive) -Algorithm SHA256 -ErrorAction Stop).Hash
if ($sourceHash -ne $destinationHash) { throw 'The archive hashes differ.' }
'Archive copy verified.'
```

## Verified result

The destination ZIP was a byte-for-byte copy of the original lab kit archive. The configured VM disks and checkpoints were separate from the kit. A domain controller restart and full VM recovery remain unverified. Active Directory access controls and virtual networking are part of the lab scope and still need documented validation.
