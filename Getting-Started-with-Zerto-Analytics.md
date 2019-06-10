## Getting Started

Place the folder and contents on your hard drive in a location known to you. From there run the following command to import the module into your session:

```PowerShell
PS C:\>Import-Module <path>\ZertoApiWrapper\ZertoApiWrapper\ZertoApiWrapper.psm1 -force
```

This will import the module into your current session and make the function available to you use and test.

### Connecting to a Zerto Analytics

Before any of the Zerto Analytics functions will work, you will need to connect and authenticate to the Zerto Analytics site. To do this you will use the `Connect-ZertoAnalytics` function. You will need to supply credentials to authenticate against the Zerto Analytics site. These credentials should be a [PSCredential Object](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-credential?view=powershell-6). If credentials are not provided, the user will be prompted for a username and password.

```PowerShell
PS C:\>$credential = Get-Credential
PS C:\>Connect-ZertoAnalytics -credential $credential
```

After successful execution, a few Module level variables are set that are not exposed. These variables keep track of the Zerto Analytics connection information along with the authentication headers. A "Last Action" variable is also set to keep track of when the last call was made to the API to determine if the authentication information has expired or not. 

### Using the Module

A help system is available with the module. Each command can be viewed with the `Get-Help` command. While each command has a help page, it may not be fully fleshed out yet. To see all possible functions you can use with Zerto Analytics, run the following command after the module has been imported:

```PowerShell
PS C:\>Get-Command -module ZertoApiWrapper -Noun ZA*
```

Once you have found the command that you want to know about you can call `Get-Help <Command>` to take a look at the help page, or if you want to see syntax, `Get-Command <Command> -syntax`.

