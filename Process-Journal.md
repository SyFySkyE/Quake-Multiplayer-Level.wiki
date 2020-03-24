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

## 3/19/20
Thankfully was able to coordinate some playtesting during Quarantine! Thanks to this, I managed to fix a spawn that would glitch out in certain version of Quake such as nQuake and FTE Quake. Over the next few days I'll be digging through the feedback I received and how to implement it!