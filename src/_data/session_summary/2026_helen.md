## What canvas actually is ([1m08s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=68s))

Helen sets up the element in one slide of code and one analogy — a rectangle you paint on with JavaScript rather than paint — and makes clear this is a talk about outcomes, not a tutorial.

> "It's like a rectangle that you can draw pictures on. But in this case, rather than drawing pictures with paint, you draw pictures with JavaScript"

> "Three dimensions is too many. I don't want to do Doom, it's too many dimensions. I can only think in two"

> "If you want to learn about Canvas, go to MDN. I'm not actually going to teach you about how it works. I'm just going to talk about outcomes in this talk"

## Where you'll find it in the wild ([2m46s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=166s))

Whiteboards, maps, charts and games all have obvious reasons to reach for canvas — including the CBBC auto-platformer that set this whole talk going, and whose premise Helen cannot let pass unchallenged.

> "You've got whiteboarding apps and you can see why you might want to draw on that because that is just a drawing thing. We have maps, we have data visualisation and charting"

> "They are thieves. Their whole thing is that they're stealing food from all these various characters who are presented as villains to take to a birthday party. And I just don't think that that's right"

> "this game is kind of what inspired this talk once I was working on that"

## What a good web page gives you for free ([4m28s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=268s))

A BBC News article shows semantic HTML doing its job, and a genuinely beautiful piece of alt text gets read out in full — because this is the baseline canvas has to be measured against.

> "this is a very simplified impression of the source of this page and it's got some lovely semantic HTML. It's an article. We've got an H1 at the top there"

> "A hedgehog sits on short grass among fallen autumn leaves. The animal's face is turned slightly to the left with dark eyes and nose visible. Brown and cream fur is visible beneath a coat of sharp spines"

> "It's very soothing"

## The accessibility tree, and the many ways people use a computer ([5m16s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=316s))

Keyboard, touchscreen, games controller, screen reader, braille display, speech recognition, switch systems, eye tracking — rather than supporting each one directly, we hand information to a tree and let the device take it from there.

> "there are a lot of different ways that people might use a computer. And this is a non-exhaustive list of ways that you might do that"

> "rather than supporting all of these things individually, we have the accessibility tree, which is like the DOM. It is a tree structure representation of the elements on the page"

> "it gives us information about the role, state and other properties of the elements on that page"

## Demos of it going right ([6m59s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=419s))

VoiceOver reads the article start to finish, and voice control labels every interactive element — including a close button that tells you exactly what to say to it.

> "it told me everything that was on the page. It told me what each thing was, how to interact with it and so forth, which is good"

> "if there's no accessible text associated with an interactive element, then I can use the numbers to figure out what's going on and select it by number"

> "the close button said close panel on it and that gave me the information what to say because otherwise I might have had to just figure out just what would I need to do"

## Demos of it going wrong ([9m28s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=568s))

The same tools meet a canvas map and find nothing at all — no elements, no names, and a grid overlay used as a last resort to force a cursor into place. Helen leaves her own audible frustration in the recording on purpose.

> "there's nothing on this map. All things are around it"

> "This is a backup system where you try and zoom in on different bits... of the screen and see if you can force your cursor to the place where you need it to be to see if you can trigger an event"

> "I could have rerecorded it sounding less frustrated, but I thought it was more authentic this way"

## Why it fails, and the divs that make it worse ([12m04s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=724s))

Inspecting the element shows no accessibility properties whatsoever, plus state abbreviations floating on top as bare text — and a 13-year-old React tutorial supplies the familiar anti-pattern underneath.

> "you can see the canvas element on the left there and there's no accessibility properties here at all"

> "It's just coloured pixels, but there's no objects with properties that the accessibility tree that can be exposed to the accessibility tree"

> "if you do stick an on click on it and style it like a button, then it won't be very helpful for people who depend on the information in the accessibility tree"

## This costs people their jobs ([13m41s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=821s))

The emotional centre of the talk is not a game at all but a real performance conversation, and a direct answer to the argument that business software gets a pass.

> "imagine if you were at work and say you get told that everyone has to use a particular piece of software, but you can't log into it for reasons and all of the information you need to do your job is in there"

> "Ironically, he was trying to get information about accessibility complaints and he could not get those. And he complained because he was worried he might lose his job because he could not use the software that he needed to do his job"

> "if it's a B2B app and it's only used in a professional context, then you don't need to make it accessible. And I guess the idea there is you think disabled people don't have jobs or don't want jobs"

## Building the spooky endless runner ([16m53s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=1013s))

Taking the BBC games guideline that every UI element must reach the accessibility tree, Helen builds her own canvas game — then layers real, selectable, tabbable HTML over the top of it.

> "the approach was at the BBC in the games guidelines, which does state that all UI elements have to be exposed to the accessibility tree"

> "I made my own little sort of auto platformer endless runner type game, but I made it a little bit more sinister because that's who I am"

> "You can actually select the text. Look, this is real. It's real text. And look, you can tab to that"

## Speech input, from Pikachu to Elite Dangerous ([20m09s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=1209s))

Voice-controlled games go back to 1998, so the Web Speech API gets a try — recording, a round trip to a server, and a text string mapped to an event. The honest result is that it is fine for menus and hopeless for jumping.

> "The first example of it I could find was from 1998, which was Hey You, Pikachu! on the N64, which used a proprietary weird Nintendo voice recognition unit that I think was used for maybe two games ever"

> "the browser will take an audio recording of what the user is saying with permission, always ask permission to record people. You can't just record people"

> "You can use the UI with the voice commands, fine, and you can technically play the game, but it's really bad. It's very, very laggy. So no one would ever want to do that"

## The SingStar realisation ([25m06s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=1506s))

Nearly giving up, Helen reframes the problem: the game has exactly one action, so it never needed to know *what* was said. Web Audio volume mapped to jump intensity turns a laggy curiosity into something playable without touching the computer.

> "What voice input is there that isn't speech? Well, there's only one action in this game... So I don't really care if the user is saying jump. I just care if they're saying anything, which is in fact how SingStar works"

> "I'm going to use the web audio API, take the user's microphone input and detect their volume and map the volume to the jump intensity so you get more fine grain control"

> "I've given my hypothetical user who doesn't exist a choice because not everyone wants to scream into their laptop, but it's an option. Give your users choices"

## Where to go next, and what not to claim ([29m19s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=1759s))

Helen is careful not to oversell the result, and points at audio cues, positional audio, blind Street Fighter players, high contrast modes and WCAG's rules on timing as the directions she would take with more time.

> "what I haven't done there is a 100% accessible game and I do not wish to claim that I have. What I've done is given just one more way of experiencing that game"

> "the sound effects are so distinct that there are professional blind Street Fighter players who play just with sound, which I think is sick"

> "There is a WCAG rule about timeouts and pressure. A endless runner is entirely about timing and pressure. That's not good for everybody"

## Better is better ([31m47s](https://www.youtube.com/watch?v=M92qsAsV_EY&t=1907s))

The closing advice puts standard tooling first and custom solutions second, then asks for the smaller, harder commitment: keep going when the technology makes inclusion inconvenient.

> "always prefer to expose the thing you are making to the accessibility tree over trying to roll your own custom solution. It will definitely be more robust and people will prefer using the tech that they're used to"

> "don't give up on including people just because it's difficult. Yeah, make inclusion your default"

> "Better is better. The more people you can bring in, the better. Nothing will ever be perfect, but don't just stop trying because it's not perfect"

---

Helen's talk is built as a deliberately slow walk to the fun part. Before any games appear, she establishes what the web already gives away for free: a BBC News article with proper semantic HTML, an accessibility tree carrying role and state to whatever device the reader happens to use, and a list of those devices long enough to make the point on its own — keyboard, touchscreen, controller, screen reader, braille display, speech recognition, switch systems, eye tracking. Then she runs the same tools at a canvas-rendered election map and gets silence. No elements, no names, no way in except a grid overlay and guesswork, with her own mounting frustration left in the recording on purpose.

The hinge of the talk is not technical. It is a colleague at a previous job who could not log into mandatory work software, fell behind, and was booked in for a chat about his declining performance — while trying to retrieve accessibility complaints. That story, and the disability employment gap behind it, is Helen's answer to the idea that internal or business tools do not need to be accessible. Our technology choices affect whether people can do their jobs and understand the world, and canvas is sitting underneath whiteboards, maps, charts and data visualisations everywhere.

The build is then a sequence of honest attempts. A vanilla canvas game works with the keyboard only because she wrote keyboard controls. An overlaid HTML UI gets the menus into the accessibility tree and makes them tabbable, but leaves gameplay untouched. Web Speech API voice commands prove good for anything untimed and atrocious for anything else. Nearly out of road, she remembers how SingStar actually worked and stops caring what the player says — Web Audio volume mapped to jump intensity, offered as a choice alongside the keyboard, produces a game you can genuinely play without touching the machine. She refuses to call the result fully accessible, prefers the accessibility tree over bespoke solutions wherever it will work, and lands on the line the talk is really about: nothing will ever be perfect, better is better, and difficulty is not a reason to stop.
