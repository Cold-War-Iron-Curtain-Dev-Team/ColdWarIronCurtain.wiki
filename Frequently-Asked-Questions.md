## General Issues
### Why are main menu buttons are cut off, or the date covered up in the game by GDP statistics?
1. Go to options
1. Video settings
1. Reduce `UI scaling` to 0.9
1. If interface elements are still obstructed/covered, further reduce the `UI scaling`.

### I heard an update released, but why is my steam copy of the mod not updating?
1. Unsubscribe and resubscribe to the mod
1. If this did not work, clear game cache and delete the `mod` folder in `\Documents\Paradox Interactive\Hearts of Iron IV\mod`
1. Repeat step 1

### Why is all text replaced by question marks?
This is caused by running the game in a language that uses a different writing system than the Latin script, e.g. Russian (Cyrillic). CWIC only supports English, however there are fan-made translations for the mod available on Steam (No longer being updated).

## Gameplay FAQ
### What is the opening/main menu song?
0.34 - Neu - Hero
* [Youtube](https://www.youtube.com/watch?v=H0HsOKN3ly4)

0.3 - Frankie Goes to Hollywood - Pleasuredome
* [Youtube](https://www.youtube.com/watch?v=WzOGLKTmeuY)

0.2 - Bob Dylan - Isis - Live at Boston Music Hall, Boston, MA - November 21, 1975 - Evening
* [Youtube](https://www.youtube.com/watch?v=b9WMhNqmWcc)

### When does my focus tree switch over?
Different countries switch focus trees at different times. Some switch by election, some switch by decade, and the Soviet's switch when a new General Secretary takes power.

### How do you create nukes?
You need to have all of the following. Once you do nukes will slowly be created over time (dependent on how many Nuclear Weapons Manufacturing Plants you have)
1. Have Fission Weapons unlocked as a tech
1. Have at least one Nuclear Weapons Manufacturing Plant (this is different from Powerplant - Nuclear)
1. Change the Unarmed Nuclear Stockpile policy to Armed Nuclear State (Some nations can change it through their focus tree if historically they had a nuclear weapons program while others that didn't have to have over 90% world tension)

### How are Power Projection Points calculated?
(Total factories/100) + GDP + Puppet GDP

### How do I put air cavalry in a division?
You must research `Utility Helicopters` from the helicopters research tab, and the `Air Cavalry` technology from the infantry research tab.

### What do biological weapons do?
Nothing. They are work in progress.

### A focus in my focus tree requires some world event to happen, how do I make it happen?
Some focus trees require the completion of event chains that only appear at certain dates. You must wait for these events to pop-up and complete them to progress your focus tree.

### How do I make Beria leader as the USSR?
1. Pick Malenkov after Stalin's death
1. Launch a limited version of the purge
1. Falsify against Voroshilov
1. Scare him
1. Send Molotov away
1. Arrest Bulganin
1. Do not assassinate Shepilov
1. At the XXth Party Congress, an event will pop up which allows you to select Beria
   * This requires 500 Political Power

### How do I use the Weapons of Mass Destruction (WMD) system?
![](https://media.discordapp.net/attachments/518587204570710016/1228699127311761509/unknown.png?ex=67cf927c&is=67ce40fc&hm=4e9876f52767d4ed9447aaeeb96b6e94649d4146c9ea8ff9d4a07c349ec16cc9&=&format=webp&quality=lossless&width=979&height=1050)

### How do I win the Chinese Civil War as the ROC?
1. Use all your civilian factories to build forts on Shanghai
1. Place as many troops as possible on Shanghai and disband all northern troops to gain equipment
1. Hold Shanghai for 50 days to lose most debuffs (except -10% org and -15% move speed)
1. Begin a slow push out of Shanghai and the south of China to a river or mountains
1. Allow the PLA to attack you, exhaust themselves and then counterattack
1. Eventually the PLA should be weakened enough that they can be pushed back to Manchura, **this unlocks the ROC mainland tree.**
Thank you to @Corab on the Iron Curtain Discord for this guide.

### What are the effects of different chemical weapons?
* Mustard gas
   * -0.05 to local reorganization, +1% attrition, and -10% to local division defense.
* White Phosphorus
   * +25% to Ground Attack targeting, +2.5% attrition, and -5% to local division defense.
* Napalm
   * -1 infrastructure, -0.05 to local reorganization,  +25% attrition, and -20% to local division defense.
* Defoliant/Agent Orange
   * +15% to local Division Speed, +20% local division attack, +5% attrition.
* Sarin
   * -40% to division speed, +4% to attrition, and -30% to local division defense.
* VX
   * -50% to division speed, +50% attrition, -40% to local supplies, and -35% to local daily organization gain.
* VM
   *  -55% to local Division Speed, -50% daily org gain, +55% attrition, -55% local supplies.
* EA-3990
   * -70% to local Division Speed, -70% daily org gain, +70% attrition, -70% local supplies.
* GV
   * -82.5% to local Division Speed, -82.5% daily org gain, +82.5% attrition, -82.5% local supplies.
* A-234
   * -95% to local Division Speed, -95% daily org gain, +95% attrition, -95% local supplies.
   * Bonus- radiation: -50% to division speed, +15% attrition, -50% entrenchment speed.

## Cheats
### Ideology names
   * Conservative - `conservative`
   * Liberal Conservative - `Liberal_Conservatism`
   * Christian Democratic - `Christian_Democratic`
   * Democratic Socialist - `socialist`
   * Social Democratic - `Social_Democratic`
   * Social Liberalism - `Social Liberalism`
   * Progressive - `democratic`
   * Centrist - `centrist`
   * Classical Liberal - `liberal`
   * Marxism-Leninism - `communism`
   * Revolutionary Socialism - `trotskyism`
   * Maoism - `maoism`
   * Third Positionism - `Fascism`
   * Nationalism - `nationalist`
   * Monarchism - `monarchism`
   * Reactionary - `neutrality`
   * Democratic Islamism `islamism`
   * Radical Shiaism - `radical_shiaism`
   * Salafism - `Salafism`

### Money Cheat
`set_var currentMoney [money]`
E.g. `set_var currentMoney 100`

### Power Projection Points Cheat
`set_var foriegnPowerProjection <number>`
E.g. `set_var foriegnPowerProjection 100`