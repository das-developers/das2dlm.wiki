### FUNCTION
das2c_credload

### PURPOSE
Load credential and match conditions from an optionally encrypted file

### CALLING SEQUENCE
```idl
num_creds = das2c_credload()
num_creds = das2c_credload(filename)
num_creds = das2c_credload(filename, symetric_key)  ; TODO
```
### OPTIONAL INPUTS
|Parameter|Type|Purpose|
|---------|------|-------|
|filename |String<p>`!NULL`|The full path to the file where credentials and match conditions are saved. If not provided `$HOME/.das2_auth` or `%USERPROFILE%/.das2_auth` is used. For interoperability, this is the same file name used by das2py<p>The default location can also be indicated by using !NULL for this input.|
|symetric_key<p>(TODO)|String|A password used to encrypt and decrypt the credentials file.<p>*This is not yet implemented in das2C, but is documented here to indicate planned development*|

### OUTPUT
Returns the new number of loaded credentials and match patterns.
Since new credentials are merged in with the existing set in 
memory, calling this function twice for the same file should
always produce the same value for the second output.

### EXAMPLE
Determine if a file contains credentials and match condititons not
already in memory.
```idl
nCurCreds = n_elements(das2c_creds())
nNewCreds = das2c_credload()
print, string(nNewCreds - nCurCreds, format="%d credentials loaded")
```

### MODIFICATION HISTORY
*C. Piker 2023-12-12, Initial Version*
