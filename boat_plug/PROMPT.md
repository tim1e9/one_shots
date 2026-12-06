# Boat Plug - a game

## Overview

You have decided that you want to impress a date by taking them out on a boat ride. You pick up your date, head
to the boat ramp, put the boat in, and launch. There's just one problem: You forgot to put in the plug.

You did not notice water entering the back of your boat until you had left the boat ramp and navigated out into
deeper waters. Perhaps it was your premature, high speed takeoff in the no wake zone, or perhaps your extreme
turns in an out of the channel. Regardless, you now find yourself a long distance from the boat ramp, and 
limited time to make it back safely.

Your goal is to get the boat back to the boat ramp, and properly loaded back onto your trailer. However, along
the way, you must:
- Avoid other boaters, swimmers, and obstructions (bridges, buoys and channel markers)
- Maintain control - even though you need to move at high speed through choppy waves
- Avoid the marine patrol, who want to immediately pull you over - despite your sinking situation

As you navigate the boat, you can see the water level. You must keep the water level below the top of the
battery, or you will cause a fire and must jump out of the boat. (From there, the boat either sinks or explodes.)

If you fail to make it back on the boat trailer, you'll be forced to call your parents and tell them that
you sank (or blew up) their boat, and they are now officially landlubbers. (Perhaps they should take up something less
expensive, such as pickelball.)

If you make it back, you must quickly load the boat, and high-tail it out of the park before the cops
start asking questions. I guess this means that you win, but does anyone really win in this situation?

## Gameplay Details
- The overall look and feel is that of a sunny Florida day. The game is light and playful - like a 
  typical beautiful Florida day.
- The game starts in the middle of the bay. The date says something like: "hey, is the boat supposed to
  be this low in the water?". The player then notices the water and says: No, and we've got to get
  back to shore! They then take off for the boat ramp. The game ends when the boat sinks or the user
  makes it back to the boat ramp and gets the boat on the trailer.
- Provide a small map in the corner of the display. This provides details on how to get back to
  the boat ramp. 
- Contact with an obstacle ends the game. For example, if the player hits the bridge or a buoy,
  then a crash happens and the boat sinks. However, modern boats don't fully sink, so the user remains
  alive, and must call their parents.
- If the user makes it back to the boat ramp, the trailer is magically in the boat ramp slot and the
  boat automaticall makes its way onto the trailer. This is done for simplicity; it is very difficult
  to perform these steps in real life, so just make it simple.
- Increasing difficulty levels increases the number of hazards, and also makes the game duration longer.
- This should be an immersive 3D game. You are driving the boat, and must navigate it around all of the
  hazards mentioned above.
- You are in a bay - not the open ocean. You have plenty of water around you, but you can see both the
  coastline and the barrier islands (or keys) if you look around. You must navigate channels, bridges,
  marine life (including manatees), and other hazards.
- There should be a level indicator which shows how high the water is. Use green/yellow/red to show how extreme
- Controls are left and right keys for direction. Up arrow is the throttle. There is no brake, but like all
  boats, drag slows them down when the throttle is disengaged.
- You can also look around: The keys 'q' allows you to pan left, and 'w' allows you to pan right. Once
  you let go of the key, you slowly pan back to looking forward.
- The key 'z' allows you to look immediately back. Letting go of that key immediately returns you to looking forward
- As the boat slows, additional water comes in the boat. The bilge kicks in at some point, but it is not
  powerful enough to empty the boat when you are driving slowly.
- At full speed, the water will enter the boat slightly slower than it leaves. This gives you an opportunity
  to remove some of the water. However, if you go full speed the entire time, it is highly likely you will
  hit something.


## Technical Details

- Build a native C++17 application with CMake. Use the installed SDL3 library for the window, input, and timing,
  and use its `SDL_GPU` API to render the 3D scene. Implement the game loop, renderer, and simulation in application code.
- SDL3_mixer is installed. Its CMake package directory is /opt/homebrew/opt/sdl3_mixer/lib/cmake/SDL3_mixer. For the first
  macOS build, write the shaders directly in Metal Shading Language and load them through SDL3’s SDL_GPU API. Treat
  SDL_shadercross as optional and continue building Boat Plug.
- Build for the host platform only. Use Metal for the macOS `.app` bundle and Direct3D 12 for the Windows `.exe`.
  Keep the game and rendering code shared. Select the target backend and shader assets in the CMake build.
- Supporting tooling has already been installed, so there is no need to do it yourself.
- Update boat movement and collisions at a fixed timestep. Use a shared wave model for rendering the bay and sampling
  wave heights at the hull to drive pitch and roll. 
- Track onboard water as a gameplay value driven by a speed-dependent leak rate and a bilge pump that activates at a
  threshold. Use that value for the visible water level, the green/yellow/red gauge, and the battery-height failure trigger.
- Use SDL3_mixer for audio. Layer the engine sound with throttle, wind and water noise with speed, and hull slap with
  wave impacts. Use positional audio for nearby boats and the marine patrol.
- Performance and quality audio and video are paramount. They are at least as important as the story. I am trying
  to see if you have the ability to create 3D games. Check frame pacing and audio in a native release build while
  driving at full throttle through chop and traffic.
- There should be three levels of difficulty: beginner, intermediate, advanced. The beginner game should be winnable
  after a few tries, but the advanced should be quite challenging to finish.



If, for some reason, you are unable to build the game without additional input. Stop and say so. Include in your response
the additional information that you require.