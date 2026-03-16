
# Active Directory Enumeration

Active Directory enumeration is the process of gathering information about users, groups, computers, and permissions inside a domain.

## Domain Enumeration

Get-ADDomain
Get-ADForest

## Enumerating Users

Get-ADUser -Filter *

## Enumerating Groups

Get-ADGroup -Filter *

## Enumerating Group Members

Get-ADGroupMember "DNSAdmins"

Result:

hazel.lamb

## Group Properties

Get-ADGroup "Help Desk" -Properties ManagedBy

Result:

Microsoft Exchange Security Groups
