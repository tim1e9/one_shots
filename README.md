# One Shots

## When did AI get so darn boring?

Don't get me wrong, I like AI. I like building things with it. But it's just getting a little bit... boring.

Actually, it's getting a whole lot boring. Half of the tech discussions are about layoffs. The other half are chock full of people discussing tokenmaxxing, affordability, and every other dry aspect of AI. And I'm flooded with numbers. All kinds of numbers. I mean, I go to sites like HuggingFace, and my eyes glaze over. (All I can think is 'I like turtles'.)

My goodness, I can't imagine how these folks live. What's a great meal for them - toast and a glass of tepid tap water? Sheesh!

I'm trying to figure something out... Does anyone still like to have fun?


## There's no time for fun - AI IS GOING TO KILL US!

I hear a lot about how AI is going to be the end of civilization. And to be clear: I have no data to refute that position. But over time, I've found that my feelings can best be represented by a famous soliloquy from cinematic history...

> "I GOT NEWS FOR YA, PAL. THEY'RE GONNA NAIL US NO MATTER WHAT WE DO. SO WE MIGHT AS WELL HAVE A GOOD TIME!"
> - Brother Otter


I'm a lifelong developer, and the wonder and joy of discovery has been a constant in my life. However, lately, people have said that developers are "going away". Funny, I seem to still be here. And I'm not planning on leaving anytime soon.

So with that as context, let’s change things up. Maybe we can experience brief moments of excitement and wonder. Maybe we can make a game. And maybe we can even have turtles in it.


## Enter One Shots

Here's the idea: Dream up something. It could be a little arcade game, a 3D print model, or even a mobile app. Describe it in one prompt. Hand it to an AI and see what comes back. Enjoy what it creates. Share it with friends and family. Spread happiness and fun.

It's that simple.

My first one shot was "Swim Home". (Without going into detail, let's just say it was insipred by real events.) You jump off a boat, dodge sharks, and pick up trash (beer cans, vapes, etc.) on your way back to the Florida shore. I spent a morning building it with Codex. It was pretty enjoyable, so I wanted to do more. I asked Codex to generate a prompt from what we had built, and I then gave the prompt to a few other models in fresh sessions. To my great surprise, several made playable games from that single prompt. Two made versions I liked better than my original build.

## Technical Details

Ideally, a "one shot" should be very limited in technical know-how. 

In an ideal world, anyone should be able to author a one-shot. They shouldn't have to understand programming languages, game engines, or even target architectures. They should simply state what the project should do, and the system will handle the rest.

Here's the setup I used for my first native builds.

- A harness
- A model
- A programming language and a runtime
- The target machine and a few comments about architecture

For `swim_home`, I used the following:
- Harness: pi.dev
- Model: several, including codex, several from openrouter, and even ollama and strata
- Language / runtime: C and `sdl3`, but only because I want to eventually build an ESP32-based handheld for gameplay.

Since then, I found out you can make these games right in Claude or ChatGPT. I gave Claude the Swim Home prompt in its web chat, downloaded the source code it produced, and compiled it on my Mac. That whole run started in a regular chat window.

Then I asked ChatGPT to build Boat Plug for the browser. I figured I'd get a WebAssembly file to wire up. What I got was one HTML file with WebAssembly already built in. I downloaded it, opened it in my browser, and played.

If you want to try this yourself, paste a game prompt into Claude or ChatGPT and ask for a single, self-contained HTML file you can download and open. If the prompt specifies a native build, swap those instructions for the HTML request.


## What can someone get out of a one shot?

Well, that's a darn good question! It's also an unanswered one. I've been pleasantly surprised with many of the shots.
And it's fun to see the different output from the various models: Instead of staring at a bunch of numbers, you can actually "feel" how differently the models are performing. (This was pretty overwhelming for me personally. I'm still pretty surprised by the experience.)

But rather than read a bunch of attestations, why not just check them out? I've included a section in each one shot's README which includes the results of a few of my runs. Some are good. Some aren't. That probably has a lot to do with tuning. And now that I can tell better from worse, tuning has become fun again. (Well, kinda fun again.)

So back to the question: What can you get with a one shot? Some pretty decent stuff, at least that's what I think. But hey, I'm sure you can create something far better!

One more item to consider: Although this repo contains one shots, most of them weren't decent one shots on the first try. I had to iterate several times in order to feed the right information to the model(s). I'm sharing this in case you try this on your own and are disappointed with the initial results. So even though it sounds odd, there's value in making several iterations of your one shot. YMMV.

## Now it's your turn...

But yeah, enough of my yammering... This isn't about me. Try it on your own. Send a friend the same prompt and see how differently your games turn out. Or spend an afternoon making the weird little game you’ve always wanted to play.

You can find my first game here - [swim_home](./swim_home/PROMPT.md). You should be able to feed this into your favorite AI model and get a working game. And from there, you can create something that's even more fun. 

By the way, if you look closely, you'll see that my game has sea turtles, because, you know... I like turtles.

What can you make?

