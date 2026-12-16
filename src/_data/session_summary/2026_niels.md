## The talk that changed shape ([0m10s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=10s))

Niels opens by admitting the talk was meant to be a straight tour of the CSS behind DOOM, then explains why the story of how it came about earns equal billing — and puts on safety goggles before starting.

> "this talk was supposed to be about how I recreated DOOM in CSS and I wanted to go over some of the details of CSS and the features that I used. We're still going to do that. But I also wanted to share a bit about how my process worked"

> "it started out as something completely different. And I think it's just as interesting as the nitty gritty CSS code"

> "I get obsessed and this story starts with an obsession of mine that is making a laser clock"

## A laser clock, an oscilloscope, and 1979 ([1m48s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=108s))

A decade-old Seb Lee-Delisle talk about recreating *Asteroids* on laser projectors sends Niels looking for a cheaper vector display, and he lands on lab equipment instead.

> "I don't know anything about laser projectors, but I wanted to connect it to the web"

> "that original game used a special display system called the QuadraScan, which uses a CRT, but it doesn't use pixels, it's vectors"

> "It feels like you wandered into the lab of a mad scientist with all of those buttons"

## Turning a clock into a waveform ([4m25s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=265s))

An analogue clock is a circle and three lines, so it can be traced as X and Y coordinates and fed to the scope's deflection plates as two signals — which turns out to be high-school maths after all.

> "To me, a clock is a simple analogue dial, a circle and three lines. And on the web we can use SVG for that"

> "Turns out my math professor was right. I was going to need math later in life"

> "We can just make a waveform directly from the X and the Y coordinates of the circumference of the circle. And we can make any shape with that, squares, triangles, even clocks"

## Sampling the DOM thirty times a second ([6m03s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=363s))

The trick that makes the whole thing a *web* project: put the SVG in the live DOM, read coordinates back out with `getTotalLength` and `getPointAtLength`, and the CSS animations come along for the ride.

> "we start with our SVG and enter it into the DOM with all the CSS transforms and animations applied, and we can getTotalLength and getPointAtLength to get the raw coordinates"

> "because SVG exists in the DOM, we just get the CSS animations for free because every time we sample the shapes, we get the current state of the animation"

> "The only thing we need to do is give web audio our coordinates and it will create an audio wave for us"

## The oscilloscope explodes ([7m39s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=459s))

The clock renders beautifully on the scope for about as long as it takes to say so, and the aftermath explains both the safety goggles and the suitcase.

> "Set it to X, Y mode and there it is, the clock. And at this point, the oscilloscope decided to explode"

> "I was too busy finding the power plug and my phone to film it. And at the same time, there was smoke rising up in the air and sparks and flying everywhere"

> "my office smelled like shit for days, but I was fine. I did not get electrocuted and the scope was dead"

## Live on stage: Asteroids, the dino, and DOOM on a scope ([10m11s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=611s))

With a replacement scope wheeled through airport security, Niels drives the clock, the original *Asteroids*, the Chrome offline dino and finally DOOM itself across a green phosphor screen.

> "if I have a clock running and I can basically show any CSS that I want, so why stop with the clock?"

> "I've never been alive this long, but it's the pressure of being on stage"

> "You could put DOOM on it. You can put DOOM on anything. So why not put DOOM on an oscilloscope?"

## One spare day in Brighton ([12m52s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=772s))

CSS DOOM is born on a free afternoon between conferences, from the realisation that the game data already knows where every surface is — and it goes from a social media post to doors, pickups and enemies within a week.

> "Earlier this year, I was in Brighton for a Web Day Out and I had an extra day and I had nothing planned"

> "We know where the walls are, where the floors and the ceilings are. So we could project those walls with CSS 3D transforms and add some textures"

> "I made a little video and posted it on social media and went to Barvantino on New Road and I had a drink and then my phone blew up"

## Every wall is a div, and CSS does the maths ([14m31s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=871s))

The division of labour is the heart of the project: JavaScript lifts raw coordinates out of the WAD file into custom properties, and CSS trigonometry functions work out every width and angle from there.

> "JavaScript should only do what only JavaScript can do. And CSS can do this"

> "there's a small layer of JavaScript that does basically nothing more than create DOM elements and set classes and custom properties"

> "Thanks to relatively new CSS trigonometry functions, we can just calculate the width and angle that we need. No need for JavaScript to pre-calculate everything"

## Why DOOM fits CSS so well ([16m11s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=971s))

The reason thousands of flat divs can stand in for a 3D world is that DOOM was never really 3D — and where rooms refuse to be rectangles, `clip-path` and the new `shape()` function take over.

> "DOOM isn't actually fully 3D. It's two and a half D. It's a flat map with heights. Not a full 3D scene, and that's also why it fits so well with CSS"

> "none of the rooms by definition are squares. None of them are. And divs are very much squares"

> "the shape function is relatively new and it uses a more human readable format, which is amazing"

## Light, textures and the moving world ([18m35s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=1115s))

Static light levels from the game file become an inherited custom property and a `brightness()` filter, `@property` makes those levels animatable, and the renderer never moves a camera — it moves the entire world around a stationary player.

> "All the lighting of the scene is just a filter on every element"

> "CSS does not know what the light custom property is and how to transition between values. And for that, we have @property to tell CSS it's a number"

> "there is no camera in CSS that we can move around. In fact, we move the worlds. So we don't move through the world. The world moves around us like it should"

## Sprites, billboarding and fire-and-forget fireballs ([25m55s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=1555s))

Sprite sheets animate through stepped background positions, while fireballs get handed to CSS as a one-off animation with a start, an end and a duration — using standalone translate properties so the flight path and the billboard rotation don't fight each other.

> "we're using stepped animations, which in case of this helmet, we are stepping over four possible positions, and it's not a smooth transition"

> "we just let CSS run that animation. And it's incredibly effective because we don't need to update the position from the game loop. CSS does it for free"

> "If we were to use the transform property, we could not have an independently run animation and have the billboarding effect. They need to be independent of each other"

## Paused animations, anchor positioning, and a real button ([29m13s](https://www.youtube.com/watch?v=n7d3AjmDmJU&t=1753s))

Two last details — a weapon bob that is always animating but usually paused, and a gun anchored to a status bar that wraps on small screens — before the closing joke lands a serious point.

> "the solution was to always have the animation, but set the play state to pause... And whenever the player is moving, we just set it to playing, to running, and it will just continue from where last stopped"

> "It's probably not something that the spec authors thought about when they created anchor positioning, but I'll take it"

> "This is a button as it should be. And if I can do that in DOOM, what excuse do you have? A div is not a button"

---

Niels sets out to talk about recreating DOOM in CSS and instead tells the story of an obsession that got there sideways. It starts with a Seb Lee-Delisle talk about lasers, detours through the vector display of 1979's *Asteroids*, and settles on an oscilloscope as the cheapest way to steer an electron beam from a web page. An SVG clock goes into the DOM, `getPointAtLength` samples it thirty times a second, Web Audio turns those coordinates into two channels of sound, and a headphone cable carries CSS animations to the X and Y plates of a piece of 1980s lab equipment. It works for a few glorious seconds before the scope detonates in a shower of sparks — hence the safety goggles, and hence the replacement that travelled to Brighton through airport X-ray.

The second half is the engineering. On a spare day in Brighton, Niels realises the DOOM WAD file already contains the geometry, and builds a renderer in which every wall, floor, ceiling, barrel, imp and fireball is a 3D-transformed `div`. JavaScript is kept on a short leash: it extracts raw coordinates, sets classes and custom properties, and runs the game loop ported from the original source. Everything else is CSS doing what it is now genuinely good at — trigonometry functions sizing and rotating walls, `clip-path` and `shape()` carving non-rectangular sectors, `brightness()` filters standing in for the game's static lighting, `@property` making those light levels animatable, stepped animations driving sprite sheets, and standalone translate properties letting a fireball fly and billboard at once. The camera problem is solved by not having a camera: the world rotates and translates around a player who never moves, which makes spectator mode a single extra rule.

It is, as Niels cheerfully concedes, thousands of divs and no use to anybody — "probably less than a React app, but still." The closing slide turns that on its head. Amid a scene built entirely from divs, the one genuine `<button>` element is a deliberate rebuke: if DOOM-in-CSS can get its semantics right, the rest of us have run out of excuses. The takeaway is less about DOOM than about CSS having quietly become powerful enough that the impractical is now merely unnecessary.
