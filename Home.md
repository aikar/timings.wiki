Welcome to the Timings wiki page!

## Video Tutorial

If you'd like to see a video tutorial of how to read timings, click on the image below:

<a href="https://www.youtube.com/watch?v=T4J0A9l7bfQ"><img src="https://i.ytimg.com/vi/T4J0A9l7bfQ/maxresdefault.jpg" alt="Youtube Thumbnail" width="640" height="360"></a>

If you'd like to read what Aikar says while watching the video, [enable the subtitles](https://www.wikihow.com/Turn-On-YouTube-Subtitles) or [open the transcript](https://ccm.net/faq/40644-how-to-get-the-transcript-of-a-youtube-video).

Important timestamps (courtesy of [griffin4cats](https://www.youtube.com/channel/UCXQFmqTVmnLUR2N8HYNUF_w) in the youtube comments):

> * [0:00](https://www.youtube.com/watch?v=T4J0A9l7bfQ)-[6:04](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=364s)  
>   Problems with Timings v1, and some basics about how Timings works. If you're familiar with Timings, you can skip this.  
> * [6:05](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=365s) and onwards is Timings v2  
> * [6:05](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=365s)-[10:26](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=626s)  
>   probably the most important thing for understanding how to identify server lag using Timings v2.  
> * [12:40](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=760s)  
>   How you can have TPS loss even if you have 20 TPS, as well as an important difference between v1 and v2.  
> * [16:30](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=990s)  
>   Moment of explanation for what Lag View is versus All View. However, to understand this in context, you should start listening around [12:40](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=760s).  

## Text Tutorial

This is just a summarized version of the transcript from the video above. It's still recommended to watch the whole video to get a full grasp of how to read timings reports.  

### Introduction [0:00](https://www.youtube.com/watch?v=T4J0A9l7bfQ)-[0:35](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=35)
<!-- 
Hello there. This is Aikar and I'm gonna give a quick overview of timings v2 to help people understand how exactly to read the new format. it's kind of been a very requested feature of people asking to downgrade to v1 just because they don't understand how to read v2 and I understand that. The UI still needs a lot of work and it definitely has some more to be added to it. We're trying to improve it as much as we can but we got to deal with what we got right now because the data it does have is 10,000 times more useful than v1 so we encourage people to use v2.

Full Server Tick or "FST" - The entire minecraft tick, from when the code starts, to when the code finishes, and then when it goes to sleep in between each tick and waits that 50 milliseconds or less to go to the next tick.
 -->
### Problems with Timings v1 [0:35](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=35)-[6:04](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=364s)

<!-- 
<details>
<summary>Timings V1 Screenshot</summary>

<img src="images/ytScreenshot.png" alt="Youtube Screenshot Header">

</details>

The dropdown above shows a screenshot of what a timings v1 report looks like. 

<details>
<summary>Timings V1 Screenshot - Server Load</summary>

<img src="images/ytScreenshotHeader.png" alt="Youtube Screenshot Header">

</details>

The first thing you're going to notice when you open the above dropdown is the arrow pointing towards the server load. 

I will commonly call full server tick "FST" so if I say "FST" I'm talking about full server tick.
An FST is the entire minecraft tick, starting at what code it starts with and then what code it finishes with and then when it goes to sleep in between each tick and waits that 50 milliseconds or less to go to the next tick that is your full server tick. 

so what qualifies as lag is any time that you hit an FST that takes more than 50 milliseconds in a single run. so I got this random person's timings here through just linked in a spigot channel his FST is at 53 so that means he is running behind of 3.8 milliseconds every tick on average. so he may have had some ticks that were like 80 and then others that were 40 and it's averaging out to 53 but on average he is suffering constant TPS loss. so that's kind of your most important column just understand what's your servers overall health. then your percent total kind of shows you a look at the overall load but here's the problem with times v1; there's some buggy data. I don't understand how FST would not be 100%. this is kind of why we suggest v2. I do am aware that there are some missing parts of v1 which is what was fixing the v2. stuff like some of the plugins actual events you're not 100% tracked correctly there was a few other bugs it's been a few years since I've worked on v2 so kinda don't remember exact details but I can just guarantee you v1 has bugs; it is missing data, which they were all fixed in v2 so this you know the fact that this doesn't equal hundred-percent it's like why and how is total actually this point so and at some other point of v1 it's confusing like players or server administrators do understand how this section relates to this section so what you would generally do in a basic world is you would think this is everything minecraft that's not plug-in related and this is everything plug-in related you combine those together to get your server total but what doesn't make sense is this should always add up to 100 if you're over if your earth lagging but I just not happening so I'm not sure where that just that I think this can be in sterile report before but um disconnect so there's a disconnect somewhere not too sure but this is why we want to suggest feet to let's get their data accurate but so full server tech your overall performance and then percent tick kind of shows you on average that section of code is taking this amount of time now in the breakdown we kind of set say it's counted while those timings not included in total because your world entity tick well there's going to plug in events in there you really have to look at timing data as a tree one timing event could have children that is also other timed events so let's say on inventory move item just event fires it may do some behavior say trigger block update so you you add an item to a chest inside of inventory move item through your plugin well your plugin just trigger an update call well that update call just triggered a block physics event in another plugin so now one of these other plugins gotta block physics that block physics may take three seconds well because it took three seconds and this other plug in that three seconds is counted towards worldguard that's not desired because now looks like world guards lagging when it's actually some other plugin now you can somewhat figure that out by coming down here and finding this other block things but unless you actually look at a profiler you would not know that you would not know that world move item event Auriemma to remove item event was lacking purely because of some other plugin was calling block Fitz's event so this is the problem with the wavy ones data is represented and we solved this would be two by moving it to a tree view so I said the important column is that percent tick you can see in this plugin right here 71% percent tick however you got to look at here this is a single task and it calls average of zero point zero times per tick so that means it doesn't it doesn't run every tick runs every so often but when it does run it hurts here's the problem that like this overall shows you this would cause a spike we're causing lag spikes any time it's trigger it's good sign of that however if this code is dynamic in a way that 9 out of 10 calls do not cause lag but that tenth called us cause lag registering are the same timing this percent tick average goes down however it could still be what is causing you those lag spikes but your data has been diluted because of the averaging system so this just overall flaws a way we represented the data in v1 but you know it's still you something
 -->
### How to identify lag [6:05](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=365s)-[10:26](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=626s)


### How you can have TPS loss even if you have 20 TPS [12:40](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=760s)


### Lag View vs All View [12:40](https://www.youtube.com/watch?v=T4J0A9l7bfQ&t=760s)