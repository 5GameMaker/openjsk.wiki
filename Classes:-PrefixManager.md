# abstract class PrefixManager extends [Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes:-Plugin)
> /plugins/PrefixManager.ts

```typescript
import { PrefixManager } from 'openjsk';

export class MyOwnPrefixManager extends PrefixManager {
    /* overrides */
}
```

Plugin with commands

# Methods

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]> getPrefixInContext(message : [Message](https://discord.js.org/#/docs/main/stable/class/Message))
> Get prefix in context of provided message
```typescript
export class MyOwnPrefixManager extends PrefixManager {
    public async getPrefixInContext(message : Message) : Promise<string[]> {
        /* some code */
    }
}
```

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<void> addPrefix(binding : [PrefixBinding](https://github.com/5GameMaker/openjsk/wiki/Types:-PrefixBinding), id : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), ...prefix : ([string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[])[])
> Bind new prefix to scope
```typescript
export class MyOwnPrefixManager extends PrefixManager {
    public async addPrefix(binding : PrefixBinding, id : string, ...prefix : (string | string[])[]) : Promise<void> {
        /* some code */
    }
}
```

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<void> clearPrefix(binding : [PrefixBinding](https://github.com/5GameMaker/openjsk/wiki/Types:-PrefixBinding), id : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
> Clear binded prefixes
```typescript
export class MyOwnPrefixManager extends PrefixManager {
    public async clearPrefix(binding : PrefixBinding, id : string) : Promise<void> {
        /* some code */
    }
}
```

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)[]> getPrefix(binding : [PrefixBinding](https://github.com/5GameMaker/openjsk/wiki/Types:-PrefixBinding), id : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
> Get binded prefixes
```typescript
export class MyOwnPrefixManager extends PrefixManager {
    public async getPrefix(binding : PrefixBinding, id : string) : Promise<string> {
        /* some code */
    }
}
```