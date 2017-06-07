# Time Module

**All commands require the `IRole narrator`**

## settime none

Removes the Playing status, and removes SendMessages permission from `@everyone` to `ITextVhannel village`, and `ITextChannel werewolf`. 

## settime day

Updates the Playing status with a `☀`, and:

* Sets `@everyone`'s SendMessages permission to `Inherit` on `ITextChannel village`.
* Sets `@everyone`'s SendMessages permission to `Deny` on `ITextChannel werewolf`.

## settime day

Updates the Playing status with a `☽`, and:

* Sets `@everyone`'s SendMessages permission to `Deny` on `ITextChannel village`.
* Sets `@everyone`'s SendMessages permission to `Inherit` on `ITextChannel werewolf`.