# abstract class Languager extends [Plugin](https://github.com/5GameMaker/openjsk/wiki/Classes:-Plugin)
> /plugins/Languager.ts

```typescript
import { Module, Bot, Command } from 'openjsk';

export class MyCustomLanguager extends Languager {
    /* overrides */
}
```

Plugin with commands

# Methods

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> getLanguageIn(message : [Message](https://discord.js.org/#/docs/main/stable/class/Message))
> Get language in context of provided message
```typescript
const lang = await ctx.bot.getPluginsOfType(Languager)[0].getLanguageIn(ctx.message);
ctx.channel.send(lang);
```

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> getLanguage(target : Partial<[LanguagerTarget](https://github.com/5GameMaker/openjsk/wiki/Interfaces%3A-LanguagerTarget)>)
> Get language of provided target
```typescript
const lang = await ctx.bot.getPluginsOfType(Languager)[0].getLanguage({
    user: ctx.message.author.id,
    guild: ctx.guild?.id,
});
ctx.channel.send(lang);
```

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<void> setLanguage(target : Partial<[LanguagerTarget](https://github.com/5GameMaker/openjsk/wiki/Interfaces%3A-LanguagerTarget)>, lang : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
> Set language of target
```typescript
const lang = await ctx.bot.getPluginsOfType(Languager)[0].getLanguage({
    user: ctx.message.author.id,
    guild: ctx.guild?.id,
}, "prefix$");
ctx.channel.send(lang);
```

* abstract [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[LanguagerInstance](https://github.com/5GameMaker/openjsk/wiki/Class%3A-LanguagerInstance)> instantiate(message : [Message](https://discord.js.org/#/docs/main/stable/class/Message))
> Instantiate instance of languager
```typescript
const languager = await ctx.bot.getPluginsOfType(Languager)[0].instantiate(ctx.message);

// btw it's already done within Context.languager
```

* static [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) format(text : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), data : { [key : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)] : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) })
> Format string (replaces %tag% with something from provided data object in text)
```typescript
const str = ctx.bot.getPluginsOfType(Languager)[0].format("%name% is %age% year(s) old", { name : "Peter", age : 21 });
```