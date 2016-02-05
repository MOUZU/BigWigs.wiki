### Different types of Boss Mechanic Scripts
#### and why Bossmods can't predict everything perfectly.

There are two major types of how the Boss Mechanics were implemented but in addition to that there are also a few exceptions which makes our work to predict the AI behaviour more difficult.
<br> I therefore try to sum up _my thoughts and experiences_ on those types in the following section:

1. **Timed Mechanic**
<br> That's basically what everyone think of all the mechanics - which is just wrong. 
<br> Timed Mechanics do come regularly, after time x. That means such mechanics can be predicted 100% precisely all the time. Sadly most Mechanics do not work like that.
<br> An example for bosses using plain Timed Mechanics : _Firemaw_ / _Ebonroc_ / _Flamegor_
2. **Spell Cooldowns**
<br> This one is more commonly used, it is also as simple as I named it - Cooldowns.
<br> Such Mechanics will not always come at the same time and therefore you can't predict them precisely.
<br> While Timed Mechanics come after time x, those **can** come after time x but can also come after time x+15 or x+20 and so on.
<br> The only way a Developer could create a Bossmod timer for that would be a 'Cooldown' timer with a value gathered on video footage which must not necessarily be perfect (you simply can't tell exactly what x is, you can only take a guess judging by the video footage you have access to and take eg. the lowest value)
<br> An example for bosses using Spell Cooldowns: _Razorgore_ / _Bloodlord Lashlayer_

3. **Overlapping, timed Mechanics**
<br> Now it gets more complex, the third option I present to you looks to most people of a combination of the two previously explained types.
<br> Like the name I chose, you can definitively say they are Timed Mechanics but with the addition that there are multiple of those at the same encounter and they tend to overlap each other from time to time.
<br> Because Bosses can usually not cast multiple Spells at the same time (just like players) they _queue up_ and fire instantly after each other - this is why I said it looks like a combination of Timed Mechanics and Cooldowns.
<br> Therefore I sometimes also refer to such as **Patterns**, because in a sense you could think of the Boss Mechanics to follow a certain Pattern - like the first 1-3 Spells are on time x, but at the fourth cast Spells are overlapping and therefore delaying itself.
<br> An example for bosses using Patterns: _Nefarian_ / [_Kazrogal_](https://github.com/MOUZU/DBM-Feenix-2.4.3---Hyjal/blob/master/DBM_Hyjal/Kazrogal.lua)