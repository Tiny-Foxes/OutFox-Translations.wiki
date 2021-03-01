Hello! Are you translating a theme to another language? Reading this might help you. Here's a summary about what I'm going to talk about:

* [Where are language files stored](https://github.com/Tiny-Foxes/OutFox-Translations/wiki/Learning-how-to-translate-themes#where-are-language-files-stored)

* [Fallback](https://github.com/Tiny-Foxes/OutFox-Translations/wiki/Learning-how-to-translate-themes#fallback)

* [Starting a translation](https://github.com/Tiny-Foxes/OutFox-Translations/wiki/Learning-how-to-translate-themes#starting-a-translation)

  * [What you should translate](https://github.com/Tiny-Foxes/OutFox-Translations/wiki/Learning-how-to-translate-themes#what-you-should-translate)

* [Text Context](https://github.com/Tiny-Foxes/OutFox-Translations/wiki/Learning-how-to-translate-themes#text-context)

* [Community Translations for SoundWaves (5.3 main theme)](https://github.com/Tiny-Foxes/OutFox-Translations/wiki/Learning-how-to-translate-themes#community-translations-for-soundwaves-53-main-theme)

## Where are language files stored

Inside every theme there'll be a `Languages` folder. Inside that folder is where language files are stored. Example:
![](https://discourse.projectmoon.dance/uploads/default/original/1X/9d057d77bc1094abf510dd3dc79b4b8e6ae73673.png)

Here we can see 2 language files: **en** for English and **ja** for Japanese. It's a standard to name language files in that format (language-COUNTRY.ini). In my case, I did a Portuguese translation, but since there's also Portuguese from Portugal I had to name the file **pt-BR** (BR = Brazil).

## Fallback

You probably already noticed a `_fallback` theme in the themes folder, but if not: it's where things that are necessary for every theme gets stored, so when someone is making a theme the game doesn't blow up. The same goes for Languages: it's important to also translate the fallback for your language because the theme you're translating might not have every string that it uses on it's own folder.

## Starting a translation

To start our work, create a new file for your language(-COUNTRY, if needed) and don't forget to use the .ini extension. You can do this on Notepad with no problem but I would recommended using an actual editor like Notepad++.

Now open en.ini and your new language file, then copy all the content from en.ini to your language file. You can close en.ini now.

### What you should translate

_I'll use the SoundWaves theme as a base so it's more clear what I'm talking about._
![](https://discourse.projectmoon.dance/uploads/default/original/1X/606481c89d28584bfffba35b86ec73c343cf07b3.png)

You can see on this image and on your file that every line has a Title=Value, and that's how translation works on StepMania, you need to translate the value of the titles and you're done. The theme does all the work of what string it should use.

Now, you can't just translate literally everything that you see. On ``ModelLoadError`` for example there's a "%s" that means the theme or the game will put a string replacing that %s.

An example of that can be seen on the string ``%d Song Played`` that you'll see on the next image. 

![](https://discourse.projectmoon.dance/uploads/default/original/1X/ec3b29d302262eb0bf8c9d6348e3680288750875.png)

You'll also see lines like ``&START;``, ``&SELECT;`` etc. They're buttons that will be replaced once the game draws that string. Let's see one of those strings in action?

![](https://discourse.projectmoon.dance/uploads/default/original/1X/ba62c4742a98569d57aa09d29875bee1c09fe7c9.png)
![](https://discourse.projectmoon.dance/uploads/default/original/1X/b9fe9a48a6d945c309dac58520f2c44d1470b6f0.jpeg)

Here we can see that &START; gets replaced by a green square that represents the start button, and %d gets replace by a number that's how many songs that profile played.

Another special string is ``\n``. It creates a line break. For example, ``First Line\nSecondLine`` would result in:

_First Line_

_Second Line_

Here's a example in action from `_fallback/en.ini`:

![](https://discourse.projectmoon.dance/uploads/default/original/1X/df982b2838534a6459c7313f5c01c649308e7609.png)

## Text Context

You might also want to translate the theme in a way that someone who has never played before will understand it, instead of expecting everyone to already know what everything is. A new player might not understand what "holds" mean if that word is translated to your language, but if it was kept as "holds" the user would know that it's the literal name of the thing and not something that should make sense in your language.

Another hard example are steps: in StepMania, there are 2 kinds of steps. The ones that you press in gameplay and the steps of the chart made by the author (easy steps, hard steps...). In English, it's easy to only say steps because it makes sense for both, but that isn't the case with every language. That's why I decided to keep it named "steps" for the pt-BR translation of SoundWaves.

I hope that this helps you to translate your favorite theme to your language so more people can come and play the game with it. Thank you for reading and have a nice day.

## Community Translations for SoundWaves (SM 5.3 default until Alpha V)

Many folks are already helping translate the new SoundWaves theme for various languages. As requested by one of our translators, we'll mention those projects below in order to give them some visibility and encourage more people to join and help.

° [Polish](https://github.com/Tiny-Foxes/OutFox-PL) - Done by [MoNeko](https://github.com/JustMoneko)

° [Japanese](https://github.com/Tiny-Foxes/OutFox-ja) - Done by [はぬべき(hanubeki)](https://github.com/hanubeki)

° [Portuguese-Brazilian](https://github.com/Tiny-Foxes/OutfoxPTBR) - Done by [zerinho6](https://github.com/moruzerinho6), [SHRMP0](https://github.com/SHRMP0) and [SheepyChris](https://github.com/SheepyChris)

° [German](https://github.com/Tiny-Foxes/OutFox-DE) - Done by [DanielRotwind](https://github.com/DanielRotwind)

° [Hebrew](https://github.com/Tiny-Foxes/OutFox-he) - Done by [Snil4](https://github.com/snil4)

° [French](https://github.com/Tiny-Foxes/Outfox-fr) - Done by [Ksempac](https://github.com/Ksempac) and [Kaede573](https://github.com/Kaede573)

° [Español](https://github.com/Tiny-Foxes/OutFox-es) - Done by [JoseVarelaP](https://github.com/JoseVarelaP)

° [Hungarian](https://github.com/Tiny-Foxes/OutFox-hu) - Done by [KaZo75](https://github.com/Tiny-Foxes/OutFox-hu)

° [Italian](https://github.com/Tiny-Foxes/OutFox-IT) - Done by [Gabrimax](https://github.com/Gabrimax98)