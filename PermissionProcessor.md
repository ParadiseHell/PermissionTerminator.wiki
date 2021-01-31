## Introduction

`PermissionProcessor` is designed to process different permissions, which users can add their own logic to process permissions if the logic processing permissions is not right, users can just override it.

## How to use

Add a processor using [PermissionProcessor.Factory](https://github.com/ParadiseHell/PermissionTerminator/blob/950e9539fd69e8957fbcf6dee43e592810283544/library/src/main/java/me/paradisehell/permission/terminator/processor/PermissionProcessor.kt#L86).
```koltin
PermissionTerminator.addPermissionProcessorFactory(factory).
```
For more references, have a look at [FallbackPermissionProcessorFactory](https://github.com/ParadiseHell/PermissionTerminator/blob/main/library/src/main/java/me/paradisehell/permission/terminator/processor/FallbackPermissionProcessorFactory.kt).

## Notice
`PermissionProcessor` is designed using [Chain-of-responsibility pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern), so the program will try to use `PermissionProcessor` added ahead.