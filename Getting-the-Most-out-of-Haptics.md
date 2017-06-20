This page digs into tips and tricks for higher level theory of how to develop quality haptics that don't get in the way of your user experience. These are lessons from our internal development as well as from our partners. We aim to improve the hardness of the science behind this advice.

**Table of Contents**

* [Positional Effects](#positional-effects)
* [Don't miss effects](#dont-miss-effects---absence-is-big)
* [Players listen to their backs](#players-listen-to-their-backs)
* [Natural Linking](#natural-linking)
   * [Audiovisual](#audiovisual)
   * [Interaction Driven Linking](#interaction-driven-linking)
   * [Direct Player Attention](#direct-player-attention)
* [Physical Attention](#physical-attention)
* [Timing](#timing)
* [Over-repetition](#over-repetition)  
* [More with Less](#less-is-more)
   * [Understand your Baseline](#understand-your-baseline)
   * [Limit use of high intensity](#limit-use-of-intensity)
   * [Limit excessive durations](#limit-excessive-durations)
* [Use Silence](#use-silence)

# Positional Effects
Positional haptics are a key aspect of enhancing the immersion of VR. Positional haptics are haptics that updated based on the orientation, rotation or position of the player's body.

For instance, if the player is shot in the torso, it is best if the haptics correspond approximately with the location they were shot. Due to the range of orientations of the head/torso/arms, it is likely this could be incorrect. This is the reason for the VR Mimic Tools (to make positional haptics easier) as well as why it increases immersion.

Another example would be if the user was standing in flowing water up to their shoulders. It would be best if the haptics felt like they were moving in the direction of the flowing water (or wind for another example). This requires the heading orientation of the user's torso. Knowing the position of the users arms also matters, being as if they are raised, they should not feel the rushing water.

Positional effects are valuable when done correctly but tricky due to the edge cases. The VR Mimic Tools and other future simulation tools will seek to make this easier.

# Dont miss effects -> Absence is big

One of the core emerging tenants of VR is fulfilling or subverting player expectations. If a player reaches for an object and expects an interaction to happen. The player's immersion is not interrupted when the expected interaction occurs, or if a different type of interaction occurs (this is usually for comedy or surprise reasons). However, the player's immersion will be disrupted by the absence of any interaction. It starkly reminds the player of the simulated nature of the game's reality.

**This is the same with haptics** - if the player gets shot, they will expect a haptic interaction.

To get the most out of haptics in your experience, don't miss effects that people will expect.

# Players listen to their backs

A player is surprisingly attentive to effects that occur behind them. [Example (first 20 seconds)](https://www.youtube.com/watch?v=dw8zQC7ZKgQ) - if the player has to turn around, you want to make use of the shoulder and back pads. If your game has no reason for this to occur, you might want to consider finding a brief instance to use this capability as it will increase immersion.

# Natural Linking

The current generation of haptic technology is about creating a representation that the brain can link to other senses (audiovisual), interaction expectations and cognitive understanding. In order to best deliver on the true idea of 'touch' in games, you must use the strength of this natural linking.

## Audiovisual

Audio in VR is key. When you line up the audio with what a player experiences, it amplifies the grand effect. With the addition of visual line up, this achieves the major component of capitalizing on the brain's natural linking of senses.

## Interaction Driven Linking

The other component of capitalizing on natural linking is to tie-in modulation of haptics with the interactivity. The easy metaphor is how when a player moves their head, their perspective changes. About ten years ago [Head tracking advances](https://www.youtube.com/watch?v=Jd3-eiid-Uw) were one of the first critical steps necessary. This is because at core, it is about the interactivity that makes the virtual reality feel immersive. Achieving the same with haptics is necessary to assist the brain in linking the simulated touch with the other senses.

**Examples of Interaction Linking**

If the user engages in an activity, they feel haptics. If they engage with a lighter form of that activity, they feel a lesser form of this. Imagine pressing an imaginary object against your skin. The simulated touch you'd feel should match the pressure you apply.

## Direct Player Attention

Haptics are deeply tied to what the brain expects to interpret them as. The brain uses the other senses and cognitive understanding to construct this. If you felt a light thing 'landing' on your shoulder, depending on the prompting, you could believe this is a butterfly or a large hairy spider. If prompted differently, your reaction would vary because your mental state is in a different place.

To make the most out of the currently achievable haptics, consider how to prompt your user to expect certain haptics.

**Examples**

 * Seeing gruesome maimed bodies will lead the player to expect that physical sensations won't be pleasant (thus they won't experience pleasant senses)
 * An NPC pointing at the player's torso with a shocked look on their face, shouting "SPIDER!"

# Physical Attention

The user's body is like a television screen. They are paying attention to it, but they aren't watching every part of the screen at once. Clever Hollywood directors use lighting, motion and lines to direct the spectator's attention. Your players only have so much 'physical attention'. If something occurs where they aren't paying attention, it is likely they could ignore it, misinterpret it or be confused, failing to parse all haptics they are receiving.

Being as Haptics have a limited about of understandable bandwidth to the player, you don't want to exceed the supporting role that they should fit within.

# Timing

While it may seem apparent that haptics should always line up with the moment of visual impact, or with the audio, there is a complicating factor.

Due to limitations of the current hardware, in ideal situations you must start the haptics slightly earlier for two reasons.  
* The motors may take a moment to get up to speed for very powerful effects. This can take one to several frames worth of time.
* The physical attention of players is not as crisp as audio or visual, which begins to influence their cognitive state like lightning.

If you begin effects a small amount earlier than the audiovisual components, you can deliver three different dimensions of information which creates more powerful immersion and faster player experience processing.

# Over repetition

As your brain experiences a physical sensation for a long time, it begins to ignore it. Think about the clothes you're wearing right now, how they press, hang or constrict your legs, arms or torso. I bet you didn't even notice them before the previous sentence and you'll forget them once again in less than 10 minutes. The brain is VERY good at ignoring physical sensation. If your effect repeats too often, the player's brain might start to ignore it, or not value it as crisply as shorter less common effects.

I'm not advocating to remove an effect every time the player fires a gun, but be aware that they can become numb to it, absorbing it as a commonplace part of the experience. The danger of this ties in when an important effect feels similar to a regularly repeated effect. The user's physical inattention might miss the important effect.

# Less is More

One of the easiest traps to fall into when making haptics for an experience is to think that more effects and more powerful effects will improve the overall experience the most. Make sure you are hitting variety of these categories before you go with more effects.

## Understand your baseline

You will achieve a baseline level of haptics across your entire experience. Is your baseline very intense haptics that are very long? Is your baseline infrequent minor taps? Understanding the baseline amount of haptics the user experiences will help you deliver better experiences.

## Limit use of intensity

More powerful effects aren't always better. Have you ever ridden a motorcycle, or pushed a heavy motor and your hands felt slightly numb afterwards, as if they were still shaking? You can achieve very intense levels of haptics with the suit's current 16 motors on the user. This can numb the user to more sensitive effects for a while, degrading their otherwise fine quality. As a result, you might want to make minor effects stronger. Find ways to space out the haptics so the intense moments stand out more.

## Limit excessive durations

In the same vein as high intensity effects, if effects last too long, the user can become bored and inattentive to them. Long effects can also create minor numbness which makes the subtle effects less noticeable or easy to miss.

Be very careful when you use effects that are very long. It might do more damage to your user experience than you could gain.

# Use Silence

One of the most valuable tools available to you is the concept of silence. Due to all of the ways you can numb the player or cause them to ignore your vital effects, don't be afraid to find the right time for the suit to be quiet.

Haptics are a periphery sense. They are not the main attraction of Visual or Audio.
Ask yourself if the use of haptics at a given moment are delivering on the support role.