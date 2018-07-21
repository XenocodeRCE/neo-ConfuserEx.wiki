ID: _ref proxy_  
Preset: Normal

This protection encodes and hides references to type/method/fields.

Parameters
----------

__mode__: 
This parameter define the way Neo ConfuserEx hide the references. Supported values 
are:

- _mild_:
Neo ConfuserEx would add an indirection method as proxy.

- _strong_:
Neo ConfuserEx would add a dynamic method delegate as proxy.

- _ftn_:
Neo ConfuserEx would use function pointer as proxy. Not implemented yet.

Default is _mild_.

__encoding__: 
This parameter define the way Neo ConfuserEx encodes the method references. 
Supported values are:

- _normal_: 
Neo ConfuserEx would use static algorithms with random parameters to encode the 
references.

- _expression_: 
Neo ConfuserEx would use dynamically generated expressions to encode the references.

- _x86_: 
Neo ConfuserEx would use dynamically generated native x86 expressions to encode the 
references. (**Produces unverifiable modules**)

Default is _normal_.

__Other parameters__: 

- __internal__: 
This parameter is a boolean value, indicates whether Neo ConfuserEx should also 
hide internal references. Default is `false`.

- __typeErasure__: 
This parameter is a boolean value, indicates whether Neo ConfuserEx should hide the 
types of method parameters. Default is `false`.

- __depth__: 
This parameter define how deep is the generated expression if __encoding__ is 
set to _expression_ or _x86_. Default is 3.

- __initCount__: 
This parameter define how many delegate initializer should be added if __mode__ 
is set to _strong_. Default is 16.

Usage in CLI
----------

```
<protection id="ref proxy">
	<argument name="mode" value="strong" />
	<argument name="encoding" value="x86" />
	<argument name="depth" value="8" />
	<argument name="internal" value="true" />
	<argument name="typeErasure" value="false" />
</protection>
```
