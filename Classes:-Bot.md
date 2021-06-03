# class Bot extends Client
> /Bot.ts

```typescript
import { Bot, BotOptions } from 'openjsk';
const bot = new Bot({} as BotOptions);
```

A vanilla discord.js [Client](https://discord.js.org/#/docs/main/stable/class/Client) class extension

# Methods

* void loadPlugin(plugin : [Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes%3A-Plugin))
> Loads a plugin
```typescript
bot.loadPlugin(new MyCoolPlugin(bot));
```

* Array<[Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes%3A-Plugin)> getPluginsOfType<T typeof [Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes%3A-Plugin)>(type : typeof [Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes%3A-Plugin))
> Searches for every plugin extends or matches provided class
```typescript
const plugs = bot.getPluginsOfType<MyCoolPlugin>(MyCoolPlugin);
```

# Fields

* [BotOptions](https://github.com/5GameMaker/openjsk/wiki/Interfaces%3A-BotOptions) options
> Initial bot options
```typescript
new Bot({
    // This object defines bot options
});
```

* Sequelize db
> Bot's ORM instance (should not be shared between several bots)
```typescript
bot.db = new Sequelize("sqlite::memory:");
```