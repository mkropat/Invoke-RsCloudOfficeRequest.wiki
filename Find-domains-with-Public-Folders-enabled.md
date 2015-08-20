You can use this snippet to list all domains that have Public Folders enabled:

```powershell
$exchangeDomains = .\Invoke-RsCloudOfficeRequest.ps1 /v1/customers/all/domains -UnpaginateProperty domains |
    where { $_.exchangeMaxNumMailboxes -gt 0 } |
    select -ExpandProperty name

$exchangeDomains |
    foreach { .\Invoke-RsCloudOfficeRequest.ps1 /v1/customers/all/domains/$_ } |
    where { $_.publicFoldersEnabled -eq $true } |
    select -ExpandProperty name
```