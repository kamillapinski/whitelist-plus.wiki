# File format
Text whitelist is just a simple text file containing users' names separated by new lines.
Ex.
```
json
joe
doe
```

# Configuration
```yml
whitelist:
  enabled: true
  file-path: whitelist.txt
  not-whitelisted-message: You are not whitelisted on this server
```