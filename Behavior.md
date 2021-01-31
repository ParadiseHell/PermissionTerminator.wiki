## Introducation

There are 3 kinds of behavior in **ParmissionTerminator**.
- **PermissionRationalBehavior**
  - This behavior is used to explain why we need to ask for permissions in a common way while we requesting. And in this behavior, we can do 2 things using [RationalRequest](https://github.com/ParadiseHell/PermissionTerminator/blob/main/library/src/main/java/me/paradisehell/permission/terminator/behavior/RationalRequest.kt)
    - Cancel to request permissions which will invoke `PermissionCallabck#onDenied`.
    - Do real requesting.
- **PermissionDenialBehavior**
  - This behavior is used to handle such a situation when at least one permission is denied in a common way. And in this behavior, we can do 2 things using [DenialRequest](https://github.com/ParadiseHell/PermissionTerminator/blob/main/library/src/main/java/me/paradisehell/permission/terminator/behavior/DenialRequest.kt)
    - Cancel to handle this situation which will invoke `PermissionCallabck#onDenied`.
    - Request again denied permissions.
- **PermissionNeverAskBehavior**.
  - This behavior is used to handle such a situation when at least one permission is marked never ask again. And in this behavior, we can do 2 things using [NeverAskRequest](https://github.com/ParadiseHell/PermissionTerminator/blob/main/library/src/main/java/me/paradisehell/permission/terminator/behavior/NeverAskRequest.kt)
    - Cancel to handle this situation which will invoke `PermissionCallabck#onNeverAsked`.
    - Launch system setting activity to let users allow permissions that are marked never ask again, after that `PermissionTerminator` will check whether these permissions are granted or not.

## How to use

### PermissionRationalBehavior

Add a custom `PermissionRationalBehavior` using [PermissionRationalBehavior.Factory](https://github.com/ParadiseHell/PermissionTerminator/blob/ffa61546a348830ecdd104a5919660c732885c23/library/src/main/java/me/paradisehell/permission/terminator/behavior/PermissionRationalBehavior.kt#L46), of course we can more type of `PermissionRationalBehavior`.
```kotlin
PermissionTerminator.addRationalBehaviorFactory(factoryType, factory)
```

Set a default `PermissionRationalBehavior` to handle a common situation.
```kotlin
PermissionTerminator.setDefaultRationalBehaviorFactoryType(factoryType)
```

Use a different `PermissionRationalBehavior` not just default.
```koltin
PermissionTerminator
	.with(this)
    .withRationalBehavior(rationalType)
```

Disable to use `PermissionRationalBehavior`.
```kotlin
PermissionTerminator
	.with(this)
    .disableRationalBehavior()
```

### PermissionDenialBehavior

Add a custom `PermissionDenialBehavior` using [PermissionDenialBehavior.Factory](https://github.com/ParadiseHell/PermissionTerminator/blob/ffa61546a348830ecdd104a5919660c732885c23/library/src/main/java/me/paradisehell/permission/terminator/behavior/PermissionDenialBehavior.kt#L47), of course we can more type of `PermissionDenialBehavior`.
```kotlin
PermissionTerminator.addDenialBehavior(type, factory)
```

Set a default `PermissionDenialBehavior` to handle a common situation.
```kotlin
PermissionTerminator.setDefaultDenialBehaviorFactoryType(factoryType)
```

Use a different `PermissionDenialBehavior` not just default.
```koltin
PermissionTerminator
	.with(this)
    .withDenialBehavior(denialType)
```

Disable to use `PermissionDenialBehavior`.
```kotlin
PermissionTerminator
	.with(this)
    .disableDenialBehavior()
```

### PermissionNeverAskBehavior

Add a custom `PermissionNeverAskBehavior` using [PermissionNeverAskBehavior.Factory](https://github.com/ParadiseHell/PermissionTerminator/blob/ffa61546a348830ecdd104a5919660c732885c23/library/src/main/java/me/paradisehell/permission/terminator/behavior/PermissionNeverAskBehavior.kt#L44), of course we can more type of `PermissionNeverAskBehavior`.
```kotlin
PermissionTerminator.addNeverAskBehavior(factoryType, factory)
```

Set a default `PermissionNeverAskBehavior` to handle a common situation.
```kotlin
PermissionTerminator.setDefaultNeverAskBehaviorFactoryType(factoryType)
```

Use a different `PermissionNeverAskBehavior` not just default.
```koltin
PermissionTerminator
	.with(this)
    .withNeverAskBehavior(neverAskType)
```

Disable to use `PermissionNeverAskBehavior`.
```kotlin
PermissionTerminator
	.with(this)
    .disableNeverAskBehavior()
```