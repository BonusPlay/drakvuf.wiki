This is a small tutorial that aims to briefly explain how REPL works and how it can be used to enchance your debugging experience with drakvuf.

### What is REPL?
REPL stands for Read Eval Print Loop. In simple term - it's a python console, what allows you to interact with running drakvuf.

### What can I do with REPL?
REPL allows you to do anything you want. Every plugin included in drakvuf can be rewritten into python using REPL. Possibilities are endless.
The most common usage of REPL is debugging.

### How is REPL working?
REPL is based on python3 [python3/c api](https://docs.python.org/3/c-api/index.html) and [ctypes](https://docs.python.org/3/library/ctypes.html). To generate bindings [ctypesgen](https://github.com/davidjamesca/ctypesgen) is used.

### How to start REPL?
First of all, you need to install required python dependencies. You can do it in virtualenv (as long as you execute rest of the commands from within). Following commands should do the trick.
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install ctypesgen ipython
```
Next, compile drakvuf with REPL enabled. To do that use add `--enable-repl` to your `configure` command. 
Then invoke `repl_start` during any breakpoint you want. You can even use it as a callback. It's that simple!

Alternatively you can run `repl` binary, which will inject a trap and put you into REPL instantly. This is very convenient tool to try out REPL.

### How do I create/remove a trap?
```python
trap = libdrakvuf.drakvuf_trap_t()
trap.type = libdrakvuf.REGISTER
trap.reg = 20 # CR3, for now this isn't in py_libdrakvuf
trap.name = b"repl_trap"
libdrakvuf.drakvuf_add_trap(drakvuf, trap);
# note, this will leak memory, as we should pass free instead of nullptr
libdrakvuf.drakvuf_remove_trap(drakvuf, trap, cast(None, libdrakvuf.drakvuf_trap_free_t))
```