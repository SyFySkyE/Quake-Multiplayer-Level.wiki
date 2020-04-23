This is where I'll do my best to follow [MDMA](https://www.gamesasresearch.com/mdma) guidelines on proper documentation of the design and development of this project! 

## 3/3/20
Alright, gotta get my project all set up! Bless the people that make this as easy as it is.
I'm going into this with a fairly blank mind, I don't have any kind of expectation or any idea of what kind of experience I want to make with this, aside from being a multiplayer map.
Just like with MegaMan Maker, I'll learn the tools and mess around and see if inspiration strikes.
And if it's anything like MegaMan Maker, I'll be able to make something interesting. Just hope there's more levers and values I can play with compared to MegaMan Maker. 

Just finished with the tutorial. It seems like Probuilder but much easier and snappier? I guess since these games were still much more grid based. I wonder how I could make those diagonal walls and routes like in Doom. Overall, I'm pretty excited by the potential these tools are giving me. I'm still not quite sure what my design goals are, but I think I'll spend most of tomorrow playing around Trenchbroom, playing through the main Quake mode and possibly some custom multiplayer maps. By tomorrow night I'll hopefully have a rough idea of what my design goals are and even a 2D top-down
sketch. 

## 3/4/20
There is something worrying me compared to other level editors I've played with. Up to this point, I've used editors for games that I either played a lot in or I felt like I understood the general feel of. For those games, I felt like I knew what went into a good level. That really isn't the case with me and Quake. I only played Quake for the first time a few weeks ago, and I haven't played very much. When I played The Abandoned Base with some friends recently, I was told that that map was supposedly one of the best. Whenever I Google it, people say the same thing. And I don't really quite understand it. It's not that I think it's a bad map, I just feel like I don't really don't /get/ it. I feel like I don't really jive with Quake as I did with Doom, and I really don't know what goes into a good Quake level. I wish I had more time to play through all the games, but maybe I can look at this differently. Maybe I can use my inexperience to bring a fresh new perspective and make an interesting map. 

I spent what little free time I had today watching John Romero play Quake on [Dev Plays by Doublefine](https://www.youtube.com/watch?v=ygp4-kmjpzI&list=PLIhLvue17Sd6u2akeZZdYVBxNtfWZPm5W&index=13). I also watched some videos on walkthroughs of [The Abandoned Base](https://quake.fandom.com/wiki/DM3:_The_Abandoned_Base), comments all over the internet say how great this map is. and some videos from people talking about why they love Romero's [design](https://www.youtube.com/watch?v=ptHurafdCoQ). It's really fascinating to just listen to Romero talk. For some reason, I thought he'd be... Meaner? I'm not quite sure what I mean. He's just _really_ good at communicating his design processes. Anyway, off-topic. I've gotten some good ideas for the level, though. I'll write this in my manifesto later today, but I'm starting to see why The Abandoned Base is so good. A lot of the design is still used today. It made me think back to the analysis of the map Hijacked I made a week ago. A lot of the same stuff. Multiple in's and out's, a bunch of them for major landmarks. A mix, or contrast between large open areas and closed claustrophobic areas. I think this is gonna be the basis for the top-down map I'll make later tonight.

## 3/5/20
(This entry references the innital maps posted on the ([2D Top Down Map Page](https://github.com/SyFySkyE/Quake-Multiplayer-Level/wiki/2D-Top-Down-Map)). I've posted the pictures here as well, but that may change depending on how clunky this journal gets.)

Made a bubble chart this morning. Interesting how laying out a bunch of circles in a blank Illy file and rearranging them for a half hour and I feel like progress is happening. Anyway, here's the initial bubble chart.

![Innit bubble chart](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/Initial%20bubble%20chart%203%205%2020-01-01.png)

Note that scale isn't being in the size of the routes. It isn't going to take minutes to get from one focal point to another! But scale _is_ used for focal point emphasis. 
I think it's a promising start. My intention is to have two major focal points close to each other. These points will have fives in's and out's. The minor focal points in the middle of the map will have four. The edge focal points will have three. For now, at least.

![Innit level outline](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/innit%20map%203%205%2020-01.png)

Here's the temp map going into a bit more detail using the bubble chart. I think this map is going to be subject to change, especially when I start implementing it. Since I'm not quite sure what makes a good Quake level, I'll start implementing this map earlier and testing it as I'll be learning as I go.

Looking at this map, I focus on asymmetry and contrast between height levels and the size of areas and paths. From what I've experienced, those traits should make for a fun map. What I'm not quite sure on is the little challenges of each areas, such as a tight rope segment or a maze section. I think these will be fun if used sparingly and not in major focal points. These challenges should be rewarded properly (health, powerups) and punished sparingly (simply dropping to a lower level). Again, we'll see how this goes. I'm excited already!!

## 3/5/20
Asked for some feedback from my peers (thanks John!), got some helpful advice! Also reiterates and confirms some of my own fears and risks about this project. Let's assess these risks and mitigate.

- Be concerned about the size of each focal point
- Be concerned about the number of focal points. As John points out, points farther away from action encourages players to not travel there. If they don't,
	That area shouldn't be a part of it.
- Taking both points into account, Quake maps are typically better when smaller, compact, chaotic.

The solution? Playtest. This week I'll start greyboxing and immediately start testing to see if there are areas where people aren't dying, or if players are confused on where to go or any other issue that may come with having two many areas.


## 3/10/20
Whew! Back. Real life got in the way pretty bad, but we're back! Just in time for a virus to take me out again. Maybe if I get quarantined I can focus on this more... 
_Anyway._ After some early playtest I had with my previous level, I found that scaling the map back a bit will give the map a greater focus. My goal here was to fix the issues the previous map had: Confusing layout, multiple major focal points that split action up, players couldn't find each other and they couldn't memorize it very well. Let's take a look at the revised map.

![Command_Center 2nd design pass](https://github.com/SyFySkyE/Quake-Multiplayer-Level/raw/master/Art/innit%20map%203%2010%2020-01.png)

Since this map has a focused center and I'm sick of not having a name, I went this COMMAND_CENTER for now.

## 3/11/20
I've finished about half of the map now. Things are going quite well. I think it'd be interesting for some focal points to have different height levels and ways for the player to explore them. This can count as an entrance/exit. Two of the points used to have a one-way teleport and elevator, but I'd be cutting down an exit and we need at least three for the side points! Also one of the playtesters mentioned liking the ring around the rosie type of path, which is interesting! I thought all players would focus on the center, but maybe I can make interesting paths between the side points as well.

## 3/12/20
Yikes. This map got really outta control. After I finished desiging the fourth room, which ended up being at an odd angle and a very interesting path within it, my tech debt boiled over. I was focused too much on just getting the block out done while not really focusing on the bad verts that littered the level.

![Yikes!](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/quakeBad.PNG)

So I ended up starting over from scratch. Well, not really. I had figured out the angles and sizes, I just had to do a better job of keeping everything on grid! 

![Much better!](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/quakeGood.PNG)

## 3/13/20
Alright! This iteration is finally complete. As I built out the map, I had some fun ideas on how to spruce up the implementation of the outline. I made sure to alternate between the size of rooms, the height, rooms that connect to multiple levels and the complexity of each room. For rooms that connected to different heights, I made sure each did so differently. One room's stair case circles outside the main focal point. Another has two differing paths where the higher has better items but has holes that drop to to the lower! I also placed the rocket launcher in the middle of the lower point, on top of a brush. The only way to collect it is to drop down from the top, where all the action will be. Everywhere else can see it, but can't reach it. 

I'm very curious as to what players will think about the number of pickups, spawn location and the gaps in [this](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/Quakegap.PNG) route. 

Here are some other screens from the initial greybox!

![Main spawn, showing how each focal point has at least three different in's and out's. Minor points have at least that minimum.](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/QuakeSpawn.PNG)
Main spawn, showing how each focal point has at least three different in's and out's. Minor points have at least that minimum.

![The bottom-center of the main point. Notice the multiple sightlines.](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/Quake%20center.PNG)
The bottom-center of the main point. Notice the multiple sightlines.

![The top-center of said focal point. The center holds the action while the only way to grab the rocket launcher is by dropping down to a location with the most sightlines. ](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/Quakerocketcenter.PNG)
The top-center of said focal point. The center holds the action while the only way to grab the rocket launcher is by dropping down to a location with the most sightlines.

![A path with a staircase connecting a lower and upper point.](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/quakestrairscase.PNG)
A route with a staircase connecting a lower and upper point.

Time to write up a feedback form and see if I can convince some friends to play it with me. I wonder if I can find veteran Quake players online that'll test it as well...

I'll also be making shorter video journals documenting major steps of the process, such as a [walkthrough of my greybox](https://youtu.be/bbqCyy-zrVM), along with explaining some of my design thinking along the way. 

[![Quake Multiplayer Map 1](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V2/NewFocal1.PNG?raw=true)](https://youtu.be/bbqCyy-zrVM "Quake Multiplayer Map 1")

## 3/19/20
Thankfully was able to coordinate some playtesting during Quarantine! Thanks to this, I managed to fix a spawn that would glitch out in certain version of Quake such as nQuake and FTE Quake. Over the next few days I'll be digging through the feedback I received and how to implement it!

## 3/26/20
Alright, finally got a second to look at the feedback. Unfortunately I was only able to get feedback from two players, but hopefully I'll get some more in after today. Due to the quantity of feedback and the fact I'm very lucky to have another playtest session, I'll hold off implementing some of these changes until after today. Nonetheless, helpful data is helpful data. Below I'm going to rewrite the questions I asked players, their individual score, combined score and my own personal reflection of it.

### 1. What place did you get?
Myself: 1
Player 1: 2
Player 2: 3
I didn't think about it, but the more complex the map is, the bigger advantage the map designer has. This is a problem. My first thought is to not be a participant, but then I wouldn't be able to see firsthand how people play my map since we're working remotely. Actually, maybe I can spectate?? I wonder if the server would allow that. We'll see how many of my friends show up first. Either way, I'm going to record the session and study it later. 

### 2. How easy or difficult was it to learn the map layout? (1 being impossible, 10 being very easy)
Player 1: 3
Player 2: 10
Average: 6.5
This is an instance where I desperately need more data, as the range is way too high. Both values seem like outliers, or possibly only one of them are. 

### 3. How easy or difficult was it to find other players? (1 being impossible, 10 being very easy)
Player 1: 7
Player 2: 10
Average: 8.5
This seems good. I was actually a bit worried about this being a problem when I first designed my top-down map. On the other hand, if it's this easy when there's three people, will it too chaotic with four? Something to keep in mind.

### 4. How easy or difficult was it find new weapons or other pickups? (1 being impossible, 10 being very easy)
Player 1: 9
Player 2: 10
Average: 9.5
While a high number is certainly better than a low number, this instantly tells me that there may be too many pickups in the map. I felt like there certainly was when I was playing by myself, but I wasn't sure how it'd feel with other players. I may expand on this question and add another one below it asking, "On a scale from 1 to 10, 1 being too little, 5 being just right and 10 being too many, how many pickups were there?"

Side note to myself, I may also ask the same question in terms of chaos.

### 5. Did pickups feel as if they were placed in strategic or random positions? (1 being very random, 10 being very strategic)
Player 1: 4
Player 2: 7
Average: 5.5
I think this confirms my prior suspicion of there being too many pickups, but that isn't all that's wrong here. It's the number AND the placement of the pickups. Players feel like they were thrown about without any real strategy. This is going to be one of my major focus points before fleshing out the map. I will likely take out many of the pickups and place them in more strategic locations. To do this, I'm going to run through the level and think about what item should go in what place, and imagine the many different scenarios the player may run into, or how to emphasize and de-emphasize certain locations and paths. I'll have to do a lot of brainstorming for the proper locations of pickups.

### 6. What areas felt more fun to go to than others? Please describe.
Player 1: "Hard to say, I felt like combat all happened mostly in one corner (with the lift) and never really moved away. "
Player 2: "Mid was very active with everyone trying to get the rocket launcher"
I found these answers pretty fascinating. Player 2's response was what I was hoping for. Action centering in the middle focal point with players trying to get the rocket launcher. Key word: trying. I may be looking too far into this one.
Player 1's is in direct contrast with player 2's experience. Unfortunately I don't remember exactly how the level played out when I played with them (another reason why I need to record my gameplay in the future). I wish I could see hotspots of activity, but regardless, player 1's experience is extremely valid. I can definitely see the area being a problem since it has multiple spawn points, open in's and out's and a slipgate to that area. This is something I'm going to carefully monitor, and I will definitely modify this area in some way. How much I modify will depend on if I get any more feedback on this area.

### 7. Were there any areas that felt less fun or places you tried to avoid? Please describe.
Player 1: "Tried to avoid the corridor with holes in it."
Player 2: "N/a"
I'm glad I got some feedback on that corridor! That was something I was not sure of and I wanted to test. Player 1 was not a fan, and I think I personally agree. It's something I didn't really realize until I started playing Quake with my peers, but Quake multiplayer, to me, is incredibly fast-paced and rewards quick thinking. Mainly I just blast around at full speed and don't think too much, and the corridor with holes can easily break that flow. So much that Player 1 avoided it, which is not intentional. As I mentioned in my original design, I wanted to not overly punish players for falling through the hole, and I put some items on the lower floor to make it more of an escape plan than a punishment, but it seems like I may have failed in giving that experience. I'm going to see if I receive more feedback on this area, but it most likely will see a revision regardless.
And while Player 2's "N/a" may be them showing that they liked all of the map, I don't receive any useful information out of that. It may be a sign that they didn't explore the map too much or stayed in one area. Or that they couldn't name the area because it's hard to tell them apart. Or they were just too lazy. I can really only speculate on a non-answer.

### 8. Did you ever die after just spawning? (1 being often, 10 being rare)
Player 1: 8
Player 2: 5
Average: 6.5
On the good side, but could be better. I definitely remember killing one of them right after they spawned. Although some careful rearranging of spawns and maybe hiding them a bit more should lessen the number of "bad spawns", I think it'd benefit the entire map if the central was more emphasized than the points around it, which would lead to more focus on the center where there is absolutely no spawns.

### 9. How do you feel about the size of the map? (1 being too small, 5 being just right, 10 being too big)
Player 1: 6
Player 2: 5
Average: 5.5
This is good! This is interesting as the [original design](https://github.com/SyFySkyE/Quake-Multiplayer-Level/raw/master/Art/Initial%20bubble%20chart%203%205%2020-01-01.png) I made was much, much bigger and when I started implementing it, I made it to be much smaller to the point where I was worried about the size. But it seems like it felt good for a Quake map.

### 10. How do you feel about the complexity of the map? (1 being too simple, 5 being just right, 10 being too complex)
Player 1: 8
Player 2: 5
Average: 6.5
Not too bad, but enough for me to wonder how I could keep the map mostly the same size but make it less complex. Maybe the corridor with the two paths can be changed or modify portions of the map to be more symmetrical. Or, it could be a matter of the map being not being textured yet. Another thing to keep a close eye on today's playtests.

### 11. How much Quake 1 have you played prior to playing this map? (1 meaning none, 10 meaning a lot)
Player 1: 7
Player 2: 3
Average: 5
Another interesting statistic. It's interesting to note the player with little Quake experience found the level to be more digestible and fun more than the person that didn't. I'm not quite sure what to make of this information, it's something I need more time to think about.

### 12. Overall, how much fun did you find the level? (1 being no fun, 10 being very fun)
Player 1: 6
Player 2: 8
Average: 7
Lots can be improved, and I have quite a few ideas floating around already. But, I want to wait until today's playtests for increased clarity before I get into too much detail.

### 13. Any closing thoughts on this map?
Player 1: "The lift being in the middle of a floor with a hole above it meant that a lot of the times you would drop down and be lifted right back up. "
Player 2: N/a
I made two fixes to the map before today's playtests. One was a spawn issue I detailed in the last post, the other I've adjusted the lift by checking a "lowTriggerVolume" bool on the lift, which makes it behave like how both Player 1 and I wish. It activates right away if you jump on top of it, but if you fall on it, it won't activate right away.

Closing thoughts.
One of the big things to focus on is pickups. There needs to be less, but more importantly, they need to be placed in more strategic locations. They need to be placed in a way that induces a suitable flow for the map. Good pickup placement should emphasize the middle and de-emphasize other points as players liked fighting in the middle but not when it focused elsewhere. Emphasizing the center should less the amount of spawn killing, but the spawns themselves should be adjusted, too. Proper placement should help players remember rooms as the rooms would then have a purpose of being, "The room with the super nail gun", or "the room with the super shotgun", helping players remember the rooms by matching it with their function. 
The corridor with the holes should be rethought, maybe taken out entirely.
I originally looked at, "The Abandoned Base" for inspiration, but since my map is so much smaller, I should also look at smaller Quake MP maps for additional inspiration. After today's playtesting, I'm going to record their feedback, then combine it with past feedback, make changes before moving onto implementing more complex geometry. 

## 4/1/20
It took a few extra days, but I got some more playtesting data to go off of. 

### 1. What place did you get?
Player 3: 1
Me: 2
Player 2: 3
Player 1: 4
Personal note, Player 3 absolutely slaughtered. I'm very curious about what a more experienced player thought of the map.

### 2. How easy or difficult was it to learn the map layout? (1 being impossible, 10 being very easy)
Player 1: 3
Player 2: 10
Player 7: 7
Average: 6.7
It seems that, for the most part, players didn't struggle too much learning the map's layout. But, this should be a priority because it's still an issue for some players. By refining the map and shrinking some of the unnecessary parts, hopefully that will make it easier to memorize. Of course, greater set pieces and texturing should make this easier as well.

### 3. How easy or difficult was it to find other players? (1 being impossible, 10 being very easy)
Player 1: 7
Player 2: 10
Player 3: 8
Average: 8.3
This seems good. Now I'm a bit wary about shrinking the map in an effort to give it a greater focus. Something to keep an eye out in future iterations.

### 4. How easy or difficult was it find new weapons or other pickups? (1 being impossible, 10 being very easy)
Player 1: 9
Player 2: 10
Player 3: 10

Average: 9.7
In the future, this should be asked like on a scale from 1-10 where 5 is the sweet spot. 

### 5. Did pickups feel as if they were placed in strategic or random positions? (1 being very random, 10 being very strategic)
Player 1: 4
Player 2: 7
Player 3: 6
Average: 5.7
Already working on more strategic pickups. Since my map ended up being much smaller, I need to carefully consider what weapons I want flying around the map. I'm thinking shotguns and nailguns, with a special weapon in the center. I also need to consider where to put these pickups to encourage flow.

### 6. What areas felt more fun to go to than others? Please describe.
Player 1: "Hard to say, I felt like combat all happened mostly in one corner (with the lift) and never really moved away." 
Player 2: "Mid was very active with everyone trying to get the rocket launcher"
Player 3: "I liked how you had to get to the rocket in the central area; it seems like that would be the main place to fight.  I also really liked the elevator but feel like there should be more of them."
Seems like I'm doing well in the second area. I wonder if I can find another place to throw an elevator... Something to consider for sure.

### 7. Were there any areas that felt less fun or places you tried to avoid? Please describe.
Player 1: "Tried to avoid the corridor with holes in it."
Player 2: "N/a"
Player 3: "The stairwells felt a bit claustrophobic after having such high ceilings in most of the other rooms."
The stairs in the rooms that split off into two routes definitely feel off now that Player 3 mentioned it. I increased their height while changing some other room's ceiling height so there's still some contrast.

### 8. Did you ever die after just spawning? (1 being often, 10 being rare)
Player 1: 8
Player 2: 5
Player 3: 7
Average: 6.7
Other question to look out for during this next iteration when the points are a bit smaller. I changed up some positions so no spawn can be seen from the middle point, and teleport and elevators position the player to look away from spawns. 

### 9. How do you feel about the size of the map? (1 being too small, 5 being just right, 10 being too big)
Player 1: 6
Player 2: 5
Player 3: 6
Average: 5.7
This is good! Hopefully this doesn't change now that the rooms are smaller. If so, they'll be enlarged juuust a bit and then we'll retest. 

### 10. How do you feel about the complexity of the map? (1 being too simple, 5 being just right, 10 being too complex)
Player 1: 8
Player 2: 5
Player 3: 5
Average: 6
Hopefully this will stick around 5. But just because a map is a bit smaller doesn't mean it can't get more complex.

### 11. How much Quake 1 have you played prior to playing this map? (1 meaning none, 10 meaning a lot)
Player 1: 7
Player 2: 3
Player 3: 9
Average: 6.3
Something I'll assume will stay the same throughout playtests. By this point, you either played Quake a bunch or you're fairly new to it. I'm finding these values to not be too related to the other answers I'm being given, not as much as I thought. I thought that more experienced Quake players would find the map easier, but that's not necessarily the case. Nor is it the opposite. Player experience and preference seems to be trumping this value.

### 12. Overall, how much fun did you find the level? (1 being no fun, 10 being very fun)
Player 1: 6
Player 2: 8
Player 3: 8
Average: 7.3
I'm confident that I can get this number higher. 

### 13. Any closing thoughts on this map?
Player 1: "The lift being in the middle of a floor with a hole above it meant that a lot of the times you would drop down and be lifted right back up. "
Player 2: N/a
Player 3: "Without textures and/or props it felt a bit confusing at first."
It might be important to be put some interesting geometry in each area. Right now the focal points are purely from my point of view, not from the players'. Before the next test, I want to have a different set of textures for each room (still just temporary textures), so testers can say, "Oh yeah, the blue room was fun" or "That green room? The one with the elevator? That one sucks."

Closing thoughts.
After having a few days of playtesting and reflecting, I have a good idea of how to improve the map. In addition to implementing standard fixes, such as spawn location, elevator function and ceiling height, some of the points are gonna be shrunk down a bit. This is an effort to refocus the map and really center in on the focal point. Right now, some of the other points are the same size or even larger than the main point, with ceilings that are higher than the center, too. The other points and paths are gonna be for spawning, chasing or escaping a player. There will also be health pickups throughout that route as well. I really want players to spawn in, grab a weapon and storm the center. Then either chase a player out of the center, escape to grab to grab some health or ammo or possibly get lucky enough to land in the center. I put plenty of routes both in and out of the center to have encourage this. Another thing that's gonna encourage this is pickup placement. It's incredibly important to put these pickups in positions that encourage this flow.

## 4/3/20
Alright, just finished up lighting up the level. I'm pretty certain on following this "creepy prison" feel, so I've added a bunch more cages and whatnot. I was planning on having standard enemies in there, but unfortunately enemies don't spawn in multiplayer. I may even rename the map to "Containment Center" or something like that. I'm glad I figured this out before I started texturing. 

Before we move on, let's talk a bit about how the map changed based on the feedback. 
1. All testers felt like there were too many pickups and that they weren't placed very strategically. I've dramatically reduced the amount of pickups, instead taking careful tally of what's in the map. (1 nail gun, 1 super shotgun, 2 medkits on each floor, 2 nail pickups on each floor and 3 shell pickups. Two on the first, one on the second). I've placed this items throughout the path around the center, and on paths on lead out from the center. So, if you're in the center and you need to recoup your health or ammo, I've put those items juuuust within sight if you're running around the center. The items are purposely placed on paths to encourage exploration.
The rocket launcher kept its place in the middle as most players liked the concept.
2. Some players thought the map was confusing. Each point and path now has a bit of complex geometry so players can now tell them apart. The next point also helps mitigate this.
3. Some players felt that the action stayed in one room, such as the elevator room. In an effort to mitigate both this and the last point, I worked on streamlining the map. This meant shrinking some of the minor points a bit, as some of them were as big as the center one and flow was broken.
4. Some players felt that they would be spawned into danger. Spawns are now carefully positioned away from other paths, and other focal points have a bit more cover. Players will no longer spawn within eyesight of the center, and they will be spawn off the traveled path. 
5. Some players enjoyed the elevator but would bother players if they were trying to drop on top of them. Elevators now function a bit different, and there's another one. 

Here are some screen grabs of the map in its current state.

Keep in mind the screengrabs are much darker than they actually are!

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/NailgUnlight.PNG)

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/NailgUnlight1.PNG)

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/NailgUnlight2.PNG)

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/NailgUnlight3.PNG)

As I've mentioned, I'm going to go for more of a prison/containment atmosphere. As such, I wanted the geometry to reflect this and give more of a creepy eerie feeling as they're running through the map between encounters. As you can see from the above screen grabs, the lights are down low, they're a bit sparse. I also added some cages with some peculiar elements that if players get a chance, they'll go... "Huh... What the hell is this far?" Check the screengrabs below!

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/Cage%201.PNG)
A bit hard to see due to the clipping plane, but I initially wanted monsters to spawn within the bars. Not with the intention of hurting players, but just as a creepy backdrop. As monsters can't be spawned in deathmatches, I'll have to communicate this idea in another way.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/Cage%202.PNG)
Another cage, this time with a creaky moving platform within. While I know players will never stop long enough to watch, the platform actually moves in an upside-down pentagram motion.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/V3/NewFocal.PNG)
This beaut is the new ceiling above the center. I might put a new question in my feedback form, asking what players think is the environment the map takes place in. I'm very curious now! Sidenote, ever since I made the decision to be a containment center, this map now looks much more Quake-ish.

Hopefully next week I can get some more play testing in to see how people like the new changes. After that, I really wanna focus on texturing and we'll be about done!

## 4/9/20
Alright got another round of playtesting in! 

### What place did you get?
Player 1: 2
Player 2: 3
Player 3: 4

I just barely edged out this one. Interesting to note that I didn't clean house this time. Maybe the map is a bit easier to play and learn.

### How easy or difficult was it to learn the map layout? (1 being impossible, 10 being very easy)
Player 1: 7
Player 2: 9
Player 3: 6
Average: 7.33

A noticeable improvement over the last iterations, but I'm confident I can get this higher. When I start textering, I'm going to focus on each area having their own distinct texture groups. I'm hoping this will increase memorability. 

### How easy or difficult was it to find other players? (1 being impossible, 10 being very easy)
Player 1: 9
Player 2: 9
Player 3: 7
Average: 8.3

Same number as before. I'm pretty happy with this result.

### How did you feel about the quantity of pickups on the map? (1 being almost none, 5 being just right, 10 being way too many)
Player 1: 6
Player 2: 5
Player 3 6
Average: 5.67

Side note: This question used to be, "How easy was it to find pickups?" but I felt the question didn't really answer whether the number of pickups felt good. This was very interesting to iterate on! I originally felt like I needed tons and tons of items, but after taking all of them out and adding in a very, very small fraction of them, I felt that the map would surely suffer for it. But players really liked it more it would seem!

### Did pickups feel as if they were placed in strategic or random positions? (1 being very random, 10 being very strategic)
Player 1: 8
Player 2: 10
Player 3: 7
Average: 8.3

As expected, a very noticeable improvement!

### What areas felt more fun to go to than others? Please describe.
Player 1: I liked the teleporter area, but I was ducking around basically everywhere. 
Player 2: Rocket gun room because it provided a large enough space to shoot safely but also gave a lot of ways to escape.
Player 3: The area around the rocket launcher surprised me a lot, as players could drop down and catch someone off guard pretty easily, so I liked it.

The rocket room might be the most untouched area throughout this entire process. I wonder if I could make it even more special-looking somehow.

### Were there any areas that felt less fun or places you tried to avoid? Please describe.
Player 1: The staircase areas, not sure exactly why, but I tended to move away from them asap. 
Player 2: Escalators. Just couldn't really use them because they'd either take a bit to activate or I'd fall off.
Player 3: The elevators felt more like they were in the way than being used for transportation.

Those darn elevators are back at it again! I'll take another stab at making them work, taking them out if I gotta. Also the stairs comment is interesting. Replaying my map now, visibility is pretty low in these areas, and when I shrunk them, the staircases are a bit cramped now. I think I'll widen them up and make sure that paths have a clear light.

### Did you ever die after just spawning? (1 being often, 10 being rare)
Player 1: 8
Player 2: 3
Player 3: 5

Yikes, the spawn killing is happening pretty badly right now. This next week I'm going to re-position and re-orient all my spawns so they're as safe as possible. 

### How do you feel about the size of the map? (1 being too small, 5 being just right, 10 being too big)
Player 1: 5
Player 2: 6
Player 3: 4
Average: 5

Ooh, a perfect score! I need to keep an eye on this when I slightly adjust the size of some of these rooms.

### How do you feel about the complexity of the map? (1 being too simple, 5 being just right, 10 being too complex)
Player 1: 6
Player 2: 5
Player 3: 5
Average: 5.3

Another sweet spot. Not much to say on these values, we've iterated till we hit the sweet spot.

### How much Quake 1 have you played prior to playing this map? (1 meaning none, 10 meaning a lot)
Player 1: 8
Player 2: 2
Player 3: 7
Average: 5.67

I'm really not sure exactly what I was expecting when I put this question in. I suppose I was expecting some kind of pattern to emerge, like people who played Quake a lot or not at all would tend to like it more or less, but it really didn't end up that way. And the more I think about it, the more I think that's right. Players can tell a good map from a bad map, regardless of their play experience. Any art consumers can detect a sense of quality, regardless of their ability to articulate it.

### Overall, how much fun did you find the level? (1 being no fun, 10 being very fun)

Player 1: 9
Player 2: 8
Player 3: 7
Average: 8

A smooth curve upward across all versions. I'm hoping putting in some little tweaks and texturing will give it enough personality to bump up this number.

### Any closing thoughts on this map?
Player 1: Change the inner skybox texture to lava. 
Player 2: Thought the amount of thought and details(pentagram on the lava ceiling, skybox) behind this were nice! 
Player 3: I like that pentagram.

Closing thoughts: People definitely liked the little details I threw in! I'll definitely be focusing on that during this next week. I think I'll double down on the containment center from hell concept I've been developing throughout the course of this map, and this next post will mostly consist of pictures showing how I utilized that concept amongst other feedback!

## 4/15/20
As of last night, Containment_Center is complete.
Let's walk through hell one last time, shall we?

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/UpperCenter.PNG)

Really happy with how the upper center turned out. 

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/UpperRing.PNG)

This is the upper room with the lift. Notice the larger lift hole. The lift is much, much more forgiving now. 
Keep note that due to how Snip Clip works, the wall and ceiling comes off much darker than it really is.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/TPSecond.PNG)

One of the rooms with a teleporter, next to the lift. Notice the interim textures between texture groups.
Snip Clip makes this picture seem much darker than it really is, even after a Photoshop touch up.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/StairUpper.PNG)

Upper stair area next to the nailgun. Note the horizontal pillar hanging over the stairs. I really wish I had more room for structural design like this in other parts of the level.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/Spawn1.PNG)

One of the main spawn areas. I put a bright red light in the cage in the back where I originally wanted to spawn harmless bad guys in, giving it more of a "containment" feel.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/ShotgunToMain.PNG)

Didn't realize until I was passing by this path that it looked too metal.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/ShotgunRoom.PNG)

Note the highlight over the super shotgun. I really liked these wall textures... The house gives a bit of cover, although players can still shoot through the slits!

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/PathToSpawn1.PNG)

Staircase leading from one of the main spawn points. The interim textures might need to be a bit different here....

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/NailGun.PNG)

The room with the nailgun, in one of the staircases. One of my playtesters mentioned that they moved away from the stairs after I had shrunk them, so I enlarged it just a bit this time.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/LowerCenter.PNG)

The lower part of the center area. This part I wanted to give it a bit of an underground feel, like a containment cell deep underground. The orange-ish dirt wells and the yellow warning/construction strips were meant to convey this feel.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/LiftLower.PNG)

The area with the lift! Much more forgiving now. I have yet to slip off or bang my head going up. When I got feedback that the lift was still causing problems, I wasn't quite sure how to address it. The elevator couldn't really go bigger otherwise it'd clip and become a bit of a nuisance. When I was brainstorming on how to fix it, I realized that players would only jump on it from the front of it or the back, not the sides. So I found that by only lengthening it on the Z-axis and not the sides, players stopped sliding off of it or hitting their head while ascending. 

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/GreenRoom.PNG)

Green room! Notice the slits in the ground. A player traveling through green room and follow players who are below and ambush them! Or even shoot through the slits!

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/BlueRoom.PNG)

And blue room, right below green room. Players can look up and shoot toward players in green room.

Before we go, let's look at some charts I've gathered using the data across the iterations.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/Data/MapLearningCurve.PNG)

Interesting how this shot up. I think adding architectural nuances, different function and trimming the fat from the level helped with learning the map layout quite a bit. Slimming the map down and focusing on the center really helped this. 

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/Data/MapComplexity.PNG)

A good improvement. Going with simpler rooms and functions seemed to help quite a bit.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/Data/MapPlacement.PNG)

This is probably the most drastic change. Going with fewer items and carefully placing each one made a dramatic difference. Definitely the biggest change that was made. 

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/Data/SpawnKill.PNG)

Unfortunately, this got worse in its latest incarnation. Slimming down the map improved the overall experience, but the increased focus on the center meant the points more closely located were contested more often. These spawn areas should be deleted entirely and moved elsewhere I believe. I should be mindful of how trimming the fat off maps makes existing spawns closer to the action.

![](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/Data/Fun.PNG)

A slight improvement overall. Refocusing the map and giving it little details definitely showed off in playtests. Players really liked the center and the little details.

I also changed up the map a bit based on watching others play my map. After some careful consideration, I took out the elevator in what is now blue room. The elevator that stayed no longer has the low trigger bool enabled as players were confused on its function and how it took a few seconds to activate. I also reordered the pickups in the level to help with breadcrumbing players throughout the level. And lastly, I reoriented spawns once again to be as out of the main center as possible. Players spawn in front of focal points to help with orientation. 

## 4/16/20
[![Containment Center Walkthrough](https://github.com/SyFySkyE/Quake-Multiplayer-Level/blob/master/Art/FINAL/UpperCenter.PNG)](https://youtu.be/yFJ4rt19lrE "Containment Center Walkthrough")

A detailed walk through of my map can be found by clicking the above thumbnail or [here](https://youtu.be/yFJ4rt19lrE). Once again, many thanks to my close friends that helped test the map for me, shout out to SiN for their custom .wad, many thanks to the Quake mapping discord for being incredibly nice for a newbie like myself, and thank you for reading this. This was really fun, and I hope to make some custom maps again shortly! For now, the map download has been properly [released](https://github.com/SyFySkyE/Quake-Multiplayer-Level/releases/tag/v1.0). 