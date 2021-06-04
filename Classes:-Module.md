# abstract class Module extends [Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes:-Plugin)
> /plugins/Module.ts

```typescript
import { Module, Bot, Command } from 'openjsk';

export class MyCoolModule extends Module {
    public constructor(bot : Bot) {
        super(bot);

        this.addCommand(new Command({
            name: "hello",
            executable: ctx => ctx.channel.send("Hello world");
        }));
    }
}
```

Plugin with commands

# Methods

* protected void addCommand(command : [Command](https://github.com/5GameMaker/openjsk/wiki/Classes%3A-Command))
> Add a command to your module
```typescript
export class MyCoolModule extends Module {
    public constructor(bot : Bot) {
        super(bot);

        this.addCommand(new Command({
            name: "hello",
            executable: ctx => ctx.channel.send("Hello world");
        }));
    }
}
```