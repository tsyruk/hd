# Command Library

Real commands, when to use them, and how to read the output.

| Page | What is in it |
|------|---------------|
| [CMD](cmd.md) | Classic network, system, and file commands |
| [PowerShell](powershell.md) | Admin tasks, networking, services, printers, AD |
| [Run Commands](run-commands.md) | `Win + R` shortcuts that open tools instantly |
| [Tier 2 Toolbox](tier2-toolbox.md) | Event logs, remoting, policy, BitLocker, disk, registry, scripts |

## Which tool to use

| Tool | Best for |
|------|----------|
| **CMD** | Quick checks, network commands, legacy tools |
| **PowerShell** | Admin work, filtering output, Active Directory, scripts |
| **Run box** | Opening Windows tools in one step |
| **Terminal (Mac)** | See [macOS](../os-support/apple-macos.md) |

!!! tip "Run as administrator"
    Many commands need elevation. Search for Command Prompt or PowerShell, right-click, and choose **Run as administrator**. If you see "Access is denied", that is usually why.

## Safe versus risky

| Safe (read-only) | Think first (changes things) |
|------------------|------------------------------|
| `ipconfig`, `ping`, `nslookup`, `Get-*`, `whoami`, `systeminfo` | `del`, `Remove-*`, `Set-*`, `Stop-*`, `netsh ... reset`, `format`, `diskpart` |

!!! warning "Before you change something"
    Note it in the ticket, confirm approval if required, and use `-WhatIf` in PowerShell where it is supported.
