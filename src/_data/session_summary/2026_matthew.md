## 1996: making someone else's game work on his computer ([1m03s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=63s))

Researching the talk, Matthew finds something older than the website: a type-in magazine game that wouldn't run on his Acorn A5000, so he reverse-engineered it until it did — and his version shipped on the cover disc.

> "It used to provide these yellow pages where you could type in the programmes. This is how we had to do things back when I was a kid"

> "apparently I spent some time reverse engineering it, working out how to, to get it to shrinking all the, the graphics in some sort of very old ChangeFSI it was called"

> "even before websites and all that, I was, I was certain if there's something that doesn't work for me, I'd like might do the things that needed to, to get it to work for me"

## How a web page is supposed to work ([2m48s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=168s))

Matthew lays out the simple version — request, HTML with content in it, then everything else — and contrasts it with the filmstrip of nationalrail.co.uk, which arrives with a banner, a form, a cookie dialogue and eventually some data.

> "a browser requests a URL. The server will construct some HTML content. It will send that back to the browser and the browser will fetch everything else like you need to display the CSS images JavaScript"

> "The server constructs to make sure that it doesn't have any actual content in it. It sends that to the browser. The browser fetches everything else, the JavaScript. And then the JavaScript asks for the actual content of the page, which seems to be a silly way of doing it"

> "the thing you might not realise obviously is that to display my website, I have to fetch the information from that website. So yeah, think about me"

## Nobody is a non-JavaScript user until they are ([5m25s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=325s))

The live departure board is the comparison that matters when you're running for a train, and Matthew borrows a line from Jake Archibald to explain why the gap is not an edge case.

> "mine is loaded, which is quite important when you in a hurry to catch a train. This, this is not the content, that's just a skeleton"

> "Jake Archibald said, he was like, 'We don't have any non-JavaScript users, but no ordinary users are non-JavaScript users while they're downloading your JavaScript'"

> "the National Rail website, if you don't have JavaScript, then this is the live departure board for my local station, Pineapple Road. There isn't any content on it"

## The Odeon, and a headline nobody comes well out of ([6m18s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=378s))

A browser-sniffing cinema site locks him out in 2003, so he builds a text-only version with all the listings on it. The chain's response establishes a pattern that recurs through the talk.

> "it uses document.all and document.layers. So as a test, which obviously only ever passes in Netscape and Internet Explorer, neither of which are with us anymore"

> "when you look up cinema times, that's probably all you want to do is just get the times for the cinema"

> "They didn't like that very much in the end and they sort of like threatened to sue me and so I had to take it down, which is fine, but it did lead to these, this lovely headline in the Times, which was cinema chain forces to end a website that helped disabled"

## A slippy map with the JavaScript turned off ([8m03s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=483s))

Told that maps require JavaScript, Matthew demonstrates FixMyStreet panning, zooming, toggling pins and accepting a pothole report at an exact clicked location — on full page reloads, using an element most of the audience has forgotten.

> "lots of people say 'You need JavaScript to do a map.' And I'm like, 'Do you? I'm not sure you do'"

> "It's a full page reload obviously because there's no JavaScript involved, but it's, it's all fine. It's all working. You can zoom in, you can zoom out"

> "Input type equals image. So that is like a submit button, but it sends the coordinates where you click in the image"

## Why he started in 2001 ([10m42s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=642s))

The original National Rail board, recovered from the Internet Archive, is a frameset with JavaScript-dependent dropdowns and a clickable UK map — and because the map was an image map, its coordinates survived even though the image didn't.

> "the dropdowns all required JavaScript. It's actually a frame set. The left is a separate frame. If you remember frames, yeah great"

> "it was a client side image map, another fail thing. So which meant that even though they didn't have the map, the picture, they did have the coordinates of the map in the HTML that the web archive was stored. So I could restore, I could go through and like reconstruct what the map looked like"

> "there were no, there was no alt text on any of those things or anything. So it was, it was not great"

## Launching it on the Discord of the 90s ([12m29s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=749s))

He digs out his own launch post to uk.railway and reads the original pitch, which is essentially the same pitch 25 years later: same data, less in the way.

> "it takes the information from the national site, but removes all the JavaScript and the frames, adds some text links, alt tags for the image map, stops all this opening new windows rubbish and works for all the regional pages as well"

> "my version made it didn't look very pretty, but it works. And it was like, again, when people are looking at their trains, they just want to find out what time their train's going to be"

> "You could argue with Terry Pratchett himself about something. A simpler time"

## Static transformation: Hansard and the Post Office Inquiry ([13m21s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=801s))

The same move applied elsewhere — TheyWorkForYou in 2004, and more recently an inquiry publishing transcripts as four A6 pages crammed onto a PDF. This time the reaction to his searchable version is the opposite of the Odeon's.

> "they publish them either as a PDF made up of four A4 pages with 24 lines per page... Four A6 pages make it one A4 page as a PDF"

> "I took all of that and turned it into a searchable transcript, which is very nice. And it's got all the evidence on stuff. It's got the videos of the hearings"

> "rather than them threatening to sue me and ask me to take it down, they said, 'This is amazing. Can we link to it from our official website?'"

## Dates you can type, and URLs as the interface ([16m03s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=963s))

Two features Matthew built for himself and clearly enjoys most: a date parser that accepts whatever you throw at it, and a URL scheme so expressive that he doesn't use his own front page.

> "I don't like pop-up calendars and the things that make you click. And especially when you're going somewhere on the train, you don't know when it's going to be"

> "It works that out according to my definition of next. As I have had people email me going, 'That's not next Tuesday.' Well, I think that's next Tuesday, so that's fine"

> "Quite often people email me because the front page form breaks and I don't realise because I don't use it. I just type a URL in the browser to look at my train"

## The live tube map, and 10 million hits that weren't his ([21m24s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=1284s))

TfL's open data has no GPS, only arrival predictions, which is enough maths to approximate where every train is. The map goes viral, Wired reports that the feed had to be switched off, and Matthew would like to enter some evidence.

> "that was enough information for me to do some more maths or a bit of maths. I don't understand the math now, but at the time I obviously did. To build a live tube map"

> "Occasionally you get one where some data was missing and a tube chain would goof across London, which I quite liked"

> "I would just like to say that was not my fault because I made 13 calls and I still do to this day, 13 calls every two minutes, which if you work out, it's about 10,000 a day"

## Split tickets, and the absurdity they expose ([24m03s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=1443s))

Fares data arrives, so a split-ticket site follows — deliberately limited to flexible tickets, because the point is saving money without surrendering the ability to catch a different train.

> "it's the stupid way where if you buy two train tickets for the same train, it's cheaper than buying one ticket, which makes no sense at all, especially for maybe our European cousins who have simple per mile pricing"

> "the normal fare, if you're going to Bournville to Reading for the day would be 154.60... then buy a ticket from Banbury to Reading, it's only 46 pounds, which is stupid"

> "I never get the train I want to get. So I always just, I want tickets that are just as flexible as the ticket would be, but just saving money"

## Reducing: 12 kilobytes against 1.6 megabytes ([26m42s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=1602s))

Lighthouse's own documentation turns out to be optimistic about median payloads, and the comparison that follows needs no commentary. Matthew is generous about why: there simply isn't much there.

> "Aim to keep your total byte size below 1.6 megabytes. This target is based on the amount of data that can be theoretically downloaded on a 3G connection while still achieving a time to interactive of 10 seconds or less"

> "I went to check the HTTP Archive and the median network payload is now 2.9 megabytes or 2.7 megabytes on mobile"

> "So 1.6 megabytes, the National Rail front page in size... And the train times for the same thing is 12 kilobytes. So it doesn't matter how inefficient I am really"

## Twenty-five years without a build step ([31m07s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=1867s))

Still PHP, still jQuery in places, but the honest reason the site has survived a quarter of a century is a deliberate refusal to depend on anything he'd have to re-learn.

> "it's written in PHP, because that's what I wrote it in 25 years ago. There's no point in changing it. It works fine"

> "I just don't work on a project that when, when the build thing itself gets upgraded and then you have to spend like three months working out how to actually get everything working again"

> "I just try to avoid anything that isn't very simple and just like I can understand it when I come back to it two years later without having to worry about everything else that's changed underneath me"

## Reusing: service workers, and 6.35 million web apps ([32m55s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=1975s))

The service worker caches assets, visited pages, and now the header and footer separately so a page fetch carries only its content. Then comes the counting exercise, because every station pair is its own installable app.

> "It caches other pages after you fetch them, which is very useful again when you're stuck in a tunnel outside New Street and you can look at the pages even if you haven't got any signal"

> "it doesn't have to fetch the header and the footer when it's fetching a page now. It just actually fetches the actual content and the service worker stitches it back together"

> "I think that means a total 6.35 million progressive web apps on traintimes.org.uk. So I don't know if that's a record... of which I use three of them"

## Recycling, and two new features ([37m20s](https://www.youtube.com/watch?v=4S0RLnOtqN4&t=2240s))

CSS is inlined on a first visit and swapped for a cached stylesheet link on return, flagged by a cookie. Then, because you can't tour your own site without shipping something, he adds interleaved departure boards and a way to override National Rail's mandated change times.

> "the first time you come to train times, I inline all the CSS so that it doesn't have to block on actually being able to display anything"

> "if you come back to train times the next time, it checks if the cookie is set. And if so, it can just print out the link to the stylesheet because it knows it's being cached already"

> "you can put a vertical bar in the live departure board between two stations to show trains going to both of them at once"

---

Matthew's talk is a 25-year history of one small website, and it opens by going back further still — to a 1996 magazine game that wouldn't run on his Acorn, which he reverse-engineered until it did. That instinct is the whole talk in miniature. The Odeon's browser-sniffing site locked him out in 2003, so he rebuilt it as plain text and got threatened with a lawsuit and a headline in The Times. National Rail's 2001 departure board was a frameset of JavaScript dropdowns and an unlabelled image map, so he stripped out the frames, added text links and alt text, and announced it on a newsgroup. The Post Office Inquiry published its transcripts as four A6 pages per PDF sheet, so he made them searchable — and this time was asked to be linked from the official site rather than sued.

The second half answers the speed question, and the answers are deliberately unglamorous. The front page is 27 kilobytes cold and under 10 on a return visit, against 1.6 megabytes for National Rail's; HTTP/2 keeps it to one connection, compression takes three quarters off, jQuery was replaced with roughly a kilobyte of his own, and the service worker caches assets, pages, and now the header and footer separately so a fetch carries only content. None of it is clever, as he keeps pointing out — it is the basics, applied for 25 years without a build step beyond SCSS and Closure Compiler, in the PHP he started with, because he refuses to depend on anything he'd have to relearn two years later. Meanwhile the median web page has grown to 2.9 megabytes, so standing still has made the site progressively faster than everything around it.

What lifts it above a performance talk is who it's for. Matthew built traintimes.org.uk for himself and is cheerfully unbothered that his nearest-postbox site is useless to anyone else, yet the feedback he reads out comes from blind screen reader users for whom the official route was a minefield, and from people who find it quicker than the departure boards in the station. The journey planner's date parser takes "next Tuesday" and argues with you about what that means; the URL scheme is expressive enough that he never touches his own form. As he puts it, it is bizarre that the best way to find which trains go where is a site run by one individual with no connection to the industry — but the talk is really a demonstration that the web's backwards compatibility means you can still just do this, and that most of what makes modern sites slow is choices, not requirements.
