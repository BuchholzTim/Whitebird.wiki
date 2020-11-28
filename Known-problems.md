## File '.../node_modules/dotenv/types' not found
https://cdn.discordapp.com/attachments/762583292947857459/769582754567684106/unknown.png

Solution: Restart VSCode

## "LF will be converted to CRLF"
Als Line-Endings wird LF genutzt. Dafür ist die .gitattributes zuständig. Falls beim committen Fehler der Art "LF will be converted to CRLF" auftreten muss "git config --global core.autocrlf false" ausgeführt werden


# Backend
## Execution PowerShellScript (nest cli) not possible

```
nest : Die Datei "C:\Users\m4rc9\AppData\Roaming\npm\nest.ps1" kann nicht geladen werden, da die Ausführung von Skripts auf diesem System deaktiviert ist. Weitere Informationen finden Sie unter "about_Execution_Policies" 
(https:/go.microsoft.com/fwlink/?LinkID=135170).
In Zeile:1 Zeichen:1
+ nest help
+ ~~~~
    + CategoryInfo          : Sicherheitsfehler: (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess`
````

Solution in PowerShell: 
* Check your ExecutionPolicy with `Get-ExecutionPolicy` should be 'restricted'

Start PowerShell as Admin and 
* Set-ExecutionPolicy to Remote Signed with `Set-ExecutionPolicy RemoteSigned`


