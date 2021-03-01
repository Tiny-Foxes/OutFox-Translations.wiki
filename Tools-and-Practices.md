## Tools

Translating can be boring and tedious. Sometimes it's hard to locate & remove lines that shouldn't be there or find missing ones. Because of that, translators themselves create tools to make our job easier and faster.

### Translation Toolkit

[Translation Toolkit](https://github.com/Tiny-Foxes/Translation-Toolkit) is a tool made by [Ksempac](https://github.com/Ksempac) to help remove lines that are not needed anymore, warn about lines that are missing, check your progress, etc.

> _This project is intended as a small application to automate some tasks for translators._
>
>_It is able to parse, analyze and fix the StepMania translation files._

<!--Place image showing the tool in action here-->

### Stepmania-TranslatorViewMaker

[Stepmania-TranslatorViewMaker](https://github.com/Tiny-Foxes/Stepmania-TranslatorViewMaker) is a tool made by [Snil4](https://github.com/snil4).

> _Have you ever tried to translate a program like StepMania and wondered "Hmm, now where can I find that line in the .ini?" Now there's no need to wonder! This program will make a translator view file for your translation .ini and make you translation job easier._

<!--Place image showing the tool in action here-->

### Tiny-Webini

[Tiny-Webini](https://github.com/Tiny-Foxes/Tiny-Webini) is a tool made by [zerinho6](https://tiny-foxes.github.io/Tiny-Web/members/moruzerinho6.png) to help with translations of the [Project Moondance Website](https://projectmoon.dance/). While not used to translate StepMania (unless SM themes adopt HTML in the future), it uses the same translation system as StepMania. It makes less HTML code or none at all being necessary to translate the website.

> Translate Project Moondance with the same style StepMania uses for its translations.

![](https://camo.githubusercontent.com/2c435db7bb075741721e592f45dd372fdaca32429826a1a1d72d47afa78f8f0b/68747470733a2f2f6d656469612e646973636f72646170702e6e65742f6174746163686d656e74732f3638383138323738313236333630393836382f3739373533393533323635353535383636362f756e6b6e6f776e2e706e67)

## Best practices

### Be constant with your words

When doing a mention to "Steps", ask yourself: is it clear which "type of Steps" you're referring to? We have the following "types of steps":

* Steps, which means the notes inside of the chart or the note count.
* StepDifficulty, which means the difficulty selected of the chart, such as Novice, Expert, Hard.
* Step, which means the action of stepping in the pad or a single note.
* StepType, which means the quantization (timing/color) of the note (e.g. 4th = red, an entire beat; 8th = blue, half a beat; etc).

An good example of bad implementation is inside [Simply Love](https://github.com/Tiny-Foxes/Simply-Love-OutFox) Music Wheel screen, where you see "Steps" being mentioned as Steps Count as well as Steps Difficulty, making players confused. Take a look at the bottom left of the screen.
![](https://media.discordapp.net/attachments/688182781263609868/815703010960211986/unknown.png)

**[SoundWaves](https://github.com/Tiny-Foxes/smtheme-soundwaves-community)** does not have this issue as it says "Taps" instead of Steps and directly says the difficulty.

![](https://cdn.discordapp.com/attachments/688182781263609868/815704100522950666/unknown.png)

### Reload translations

![](https://cdn.discordapp.com/attachments/688182781263609868/815705955710271528/unknown.png)

Imagine you're editing the SoundWaves ScreenCaution and want to see how the translated string looks. You don't need to restart the entire game to see the changes, here's what you should do instead: Exit the screen you just translated, reload the metrics (`Shift + Insert`; or `Shift + F2` on older StepMania versions) and enter the screen again.

Some themes might have a problem where not all strings are updated when metrics are reloaded due to how they are made. In that case, unfortunately the only option is restart the game.