---
type: fix
system: Business Central
area: AL-Go / AL Development
client: French Broad EMC
error_code: AL1025
status: unverified
created: "{{date}}"
updated: "{{date}}"
---
# BC - AL1025 File Does Not Match Any Definition  
  
## Symptom  
  
AL-Go or the AL compiler gives a warning that a file does not match any definition.  
  
## Error Message  
  
```text  
Warning: AL1025 The file at location '...' does not match any definition.  
```  
  
## Likely Cause  
  
A non-AL support file exists inside the app/project folder and is being picked up during compilation.  
  
Common examples:  
  
- `.txt` files  
- notes or documentation files  
- connection information files  
- exported data files  
- files copied into the source folder by mistake  
  
## Fix  
  
Move the non-AL/support file outside of the AL project source path, or place it somewhere that is not included in the AL compilation process.  
  
For example, move this:  
  
```text  
FBEMC-Developer-Functions/Planning/SharePointConnectionInfo.txt  
```  
  
Out of the AL source folder if it is only used as documentation or setup reference.  
  
## Commands / Code  
  
```text  
  
```  
  
## Verification  
  
- Pipeline completes without the AL1025 warning.  
- The file is still available where needed.  
- The file is no longer inside the AL source path being compiled.  
  
## Related Notes  
  
- [[AL-Go Common Errors]]  
- [[AL Development]]  
- [[FBEMC - Partners Bridge for BC]]