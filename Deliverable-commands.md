These are the commands for the deliverables:

* `Get -ADComputer -Filter *`  query the active directory for your three Windows computers
* `Get-ADUser -filter 'Name -like "herm*"' -Properties Memberof `  Enumerate your two named Domain Users
* `Get-DnsClientServerAddress` `Get-DnsServerResourceRecord -ZoneName elizabeth.local -ComputerName ad01-elizabeth -RRType A` Print your DNS Server address and DNS A Records.

