Default modules are modules loaded in automatically by the compiler, whereas custom modules are loaded in through the `DEPENDENCIES` property in your fscript.env file.

You can load a module in using the need operator (`<!module_name>`).

Current default modules include:

* [[web|web-Module]]
* [[math|math-Module]]
* [[system|system-Module]]