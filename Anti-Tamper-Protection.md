ID: _anti tamper_  
Preset: Maximum

This protection ensures the integrity of application.

This protection encrypts the methods with the checksum of the whole module, to 
ensure that the module will load only if no modification has been made to it.

**This protection produces unverifiable modules.**  
**This protection is incompatible with OS other than Windows due to usage of 
WinAPI.**

Parameters
----------

__mode__: 
This parameter define the way Neo ConfuserEx decrypts the methods. Supported values 
are:

- _normal_: 
Neo ConfuserEx would validate the checksum and decrypt the methods at the start of 
application.

- _jit_: 
Neo ConfuserEx would validate the checksum at the start of application, and decrypt 
the methods right before each method is being compiled using JIT hooks. 
(**Incompatibile with Mono, and version of .NET Framework. > 2.0. Use with care.**)

Default is _normal_.

__key__: 
This parameter define the way ConfuserEx derives the decryption key. Supported 
values are:

- _normal_: 
Neo ConfuserEx would use static algorithms with random parameters to derive the 
decryption key.

- _dynamic_: 
Neo ConfuserEx would use dynamically generated algorithms to derive the decryption 
key.

Default is _normal_.

Usage in CLI
----------

```
<protection id="anti tamper">
    <argument name="mode" value="normal" />
    <argument name="key" value="dynamic" />
</protection>
```

