Welcome to OpenJSK docs!

```typescript
import { Bot, DefaultPrefixManager, DefaultHandler } from 'openjsk';

const bot = new Bot({
    prefix: '!',
    restTimeOffset: 0,
    partials: [
        "REACTION",
        "USER",
        "MESSAGE",
    ],
});

bot.db = new Sequelize("sqlite::memory:");

bot.loadPlugin(new DefaultPrefixManager(bot));
bot.loadPlugin(new DefaultHandler(bot));

bot.login('token');
```

[Classes](https://github.com/5GameMaker/openjsk/wiki/Classes)

[Interfaces](https://github.com/5GameMaker/openjsk/wiki/Interfaces)

[Plugins](https://github.com/5GameMaker/openjsk/wiki/Plugins)

P. s. never question the name of this project, idk what i was thinking when i named it like that
