## Repository

OutFox translation repositories have a standard style. Repository title should be: 

"OutFox-[languageFileName[-COUNTRY]]"

_"-COUNTRY" should only be added in special cases like Portuguese where there's Portuguese from Portugal and Portuguese from Brazil, so the Portuguese-Brazilian language file is "pt-BR.ini"._

The description of the repository should be: 

"[Language Name] ([languageFileName]) Translation for StepMania 5.3 "Outfox""

Here's an example:

![](https://cdn.discordapp.com/attachments/499671331021914132/750560824183226398/unknown.png)

### Repository Format

The repository should have 2 folders, "_fallback" and "default", inside the _fallback will be the _fallback translation and default translation inside the default folder.

Only the translation file is required to be inside the folders/repository.

### Keep track

It's recommended that you include, in the file of the translation, the version that the translation was made for, here are some examples:

![](https://cdn.discordapp.com/attachments/499671331021914132/750562046097227806/unknown.png)

This file was translated/updated for StepMania Outfox 5.3 Alpha 4.8.3 so it included that version at the start of the file, you can also use releases for each version:

![](https://cdn.discordapp.com/attachments/499671331021914132/750562511736143933/unknown.png)


### License

Recommended MIT or Apache License 2.0, repositories with MIT might, in later states of the game, be required to change to Apache License 2.0 so credits are maintained.

If you're using Apache License 2.0, you can include this notice **at the end of the file**

```
Copyright 2020 Tiny-Foxes

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

## Going to OutFox

So you finished the translation for this alpha before the release, you can then **commit directly to master OR make a Pull Request** with your files to [OutFox-Translations](https://github.com/Tiny-Foxes/OutFox-Translations) so [Jose_Varela](https://github.com/JoseVarelaP) includes them in the next alpha release.