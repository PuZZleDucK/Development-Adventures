---
layout: post
title: "OpenGame jam entry"
date: 2026-12-17 22:43:57 +1100
permalink: /opengame-jam-entry/
title-image: /assets/images/opengame-jam/astra-6-3/Street-Coder-Ada-card-384.avif
title-image-alt: "Street Coder"
title-image-wide: true
show-title-icon: true
---

## The Setup
This is a bit of a journal / record of my entry for the [OpenGame jam](https://opengame.io/jam) and cross submission to the [Chroma Awards](https://chromaawards.com) if I don't get around to creating something unique for it.

## Ideas and Ideation
I've had agentes working on a game for a while and I know I can't use that game but there is one technique of animating artwork from it I wanted to reuse for this project. I've also had a few little games in by list of prompts i use to benchmark new models, which I also used as inspiration for the game idea I came up with.

## Prototyping
I started by creating several prototypes of games to find a good base to start with, here are some examples from earlier games. Click or tap a screenshot to enlarge it.

Code or Die - double dragon side scroller:

<div class="screenshot-grid" role="group" aria-label="Code or Die: Stack Alley">
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-or-die2/34.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-or-die2/34.webp' | relative_url }}" alt="Fork and the other selectable fighters on the rooftop roster screen." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — Fork and the other selectable fighters on the rooftop roster screen.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-or-die2/35.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-or-die2/35.webp' | relative_url }}" alt="Fork deploys into Stack Alley and meets the first hostile rig." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — Fork deploys into Stack Alley and meets the first hostile rig.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-or-die2/37.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-or-die2/37.webp' | relative_url }}" alt="Fork phases through a rival, leaving afterimages and a burst of hit sparks." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — Fork phases through a rival, leaving afterimages and a burst of hit sparks.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-or-die2/39.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-or-die2/39.webp' | relative_url }}" alt="A second rig fires a packet while the alley tutorial prompts an evasion." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — A second rig fires a packet while the alley tutorial prompts an evasion.</figcaption>
</figure>
</div>

Another code or die prototype on ultra mode:

<div class="screenshot-grid" role="group" aria-label="Code or Die: Socket Market">
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-ultra/42.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-ultra/42.webp' | relative_url }}" alt="Val Volt on the fighter bay&#39;s turntable with her shock-brawler stats." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — Val Volt on the fighter bay&#39;s turntable with her shock-brawler stats.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-ultra/44.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-ultra/44.webp' | relative_url }}" alt="Val Volt drops into Socket Market for the first encounter." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — Val Volt drops into Socket Market for the first encounter.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-ultra/46.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-ultra/46.webp' | relative_url }}" alt="Val extends the chain to four hits with a heavy follow-up." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — Val extends the chain to four hits with a heavy follow-up.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/code-ultra/47.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/code-ultra/47.webp' | relative_url }}" alt="A directional evade carries Val past the two street enemies." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Code or Die — A directional evade carries Val past the two street enemies.</figcaption>
</figure>
</div>

And then I settled on a code themed street fighter like game and prototyped up a few versions of that:

<div class="screenshot-grid" role="group" aria-label="Street Coder: first prototype">
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra/50.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra/50.webp' | relative_url }}" alt="The rooftop title menu offers Arcade Run, Bonus Rush, Training Lab and the Command List." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — The rooftop title menu offers Arcade Run, Bonus Rush, Training Lab and the Command List.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra/51.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra/51.webp' | relative_url }}" alt="Player Select shows Ada Lovelace, her London base and her opening rival Margaret Hamilton." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Player Select shows Ada Lovelace, her London base and her opening rival Margaret Hamilton.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra/53.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra/53.webp' | relative_url }}" alt="Ada launches Bernoulli Loop across the rooftop at Hamilton." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Ada launches Bernoulli Loop across the rooftop at Hamilton.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra/56.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra/56.webp' | relative_url }}" alt="After diagnosing the first rack, Ada starts a cache rebuild while watching its heat gauge." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — After diagnosing the first rack, Ada starts a cache rebuild while watching its heat gauge.</figcaption>
</figure>
</div>

Second version:

<div class="screenshot-grid" role="group" aria-label="Street Coder: second prototype">
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra2/59.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra2/59.webp' | relative_url }}" alt="Operator Select introduces Grace Hopper&#39;s punch cards and batch compiler." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Operator Select introduces Grace Hopper&#39;s punch cards and batch compiler.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra2/60.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra2/60.webp' | relative_url }}" alt="Hopper faces Ritchie in the first World Circuit matchup at Murray Hill." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Hopper faces Ritchie in the first World Circuit matchup at Murray Hill.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra2/61.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra2/61.webp' | relative_url }}" alt="The opening duel teaches movement in a server room overlooking the skyline." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — The opening duel teaches movement in a server room overlooking the skyline.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra2/64.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra2/64.webp' | relative_url }}" alt="The Hot Swap bonus turns server repair into a timed fibre-routing puzzle." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — The Hot Swap bonus turns server repair into a timed fibre-routing puzzle.</figcaption>
</figure>
</div>

Third version actually had some nice visuals and interesting ideas:

<div class="screenshot-grid" role="group" aria-label="Street Coder: third prototype">
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra3/66.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra3/66.webp' | relative_url }}" alt="The title screen opens Arcade Run, Move Lab, Bonus Stages and the Score Table." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — The title screen opens Arcade Run, Move Lab, Bonus Stages and the Score Table.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra3/67.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra3/67.webp' | relative_url }}" alt="Ada&#39;s fighter select includes a live reel for her warp-peg kit." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Ada&#39;s fighter select includes a live reel for her warp-peg kit.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra3/68.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra3/68.webp' | relative_url }}" alt="Ada meets Grace Hopper in the opening Compiler Bay matchup." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Ada meets Grace Hopper in the opening Compiler Bay matchup.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra3/70.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra3/70.webp' | relative_url }}" alt="Ada stretches thread to a warp peg as Hopper loads an arc instruction." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Ada stretches thread to a warp peg as Hopper loads an arc instruction.</figcaption>
</figure>
</div>

Fourth version got me excited with the graphics it had generated for the menu, but then the in game artwork was a bit of a let down:

<div class="screenshot-grid" role="group" aria-label="Street Coder: fourth prototype">
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/74.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/74.webp' | relative_url }}" alt="The main menu introduces the Arcade Circuit, Bonus Laboratory and Character Showcase." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — The main menu introduces the Arcade Circuit, Bonus Laboratory and Character Showcase.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/75.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/75.webp' | relative_url }}" alt="Six fighters fill the roster, with Ada&#39;s card-sequencer kit highlighted." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Six fighters fill the roster, with Ada&#39;s card-sequencer kit highlighted.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/76.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/76.webp' | relative_url }}" alt="Ada and Guido square off on the versus screen for Kowloon Exchange." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Ada and Guido square off on the versus screen for Kowloon Exchange.</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/in-game-characters.png' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/in-game-characters.png' | relative_url }}" alt="Ada uses Card Fan on a training robot." width="1376" height="706" loading="lazy" decoding="async"></a>
  <figcaption>Street Coder — Ada uses Card Fan on a training robot.</figcaption>
</figure>
</div>

Well this version was quite exciting as this is exactly the kind of issue the technique I wanted to showcase can address quite well, so I began building and working on developing that version.

## The Secret Sauce
The current technique for generating side view game animations is to generate character reference images with GPT image as it is very good at keeping characters consistent, these can be from any angle and style.

Then using the reference images as inputs to generate keyframe or anchor images for animations, say for example a side view of a character in a boxing stance, another in a defensive stance, another throwing a punch, another mid air, and so on all with a chroma green background so they can be made transparent later.

Then using H3 video generation I can generate videos of the characters animations by using the anchor images as starting and ending frames. For example we can generate the idle animation by supplying the defensive stance as both the starting and ending frame. Then we can generate the jumping animation by using the defensive stance as the starting anchor and the mid air as the ending anchor, and generate a second video with the mid air anchor as the start and the defencive stance as the end, and then stitching them together. Then continuing to generate videos to fill out all the transitions and animations required for a character.

Then the final step is to take each frame of the animation and remove the chroma to make a transparent sprite I can use for the game.

I built a tool into the game to help visualize and review all of these, here is the anchor map for one of the characters with the selected arrow showing the current animation preview on the right:

<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/anchor-map.png' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/anchor-map.png' | relative_url }}" alt="Anchor map for Guido." width="1409" height="651" loading="lazy" decoding="async"></a>
  <figcaption>Anchor map for Guido</figcaption>
</figure>

Using this technique ended up with some decent character graphics, but still a bit of work to do getting the characters props and special effects up to snuff. Here are a couple of examples of the outcome of the character graphics updates, in them you can see I've spent some time getting Adas cards to fit in and suite her new visual style, while Guido is still using the older graphics for his snakes which look quite out of place now:

<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/updated-characters1.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/updated-characters1.webp' | relative_url }}" alt="Ada updated graphics." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Ada updated graphics</figcaption>
</figure>
<figure class="post-screenshots">
  <a href="{{ '/assets/images/opengame-jam/street-coder-ultra4/updated-characters2.webp' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/street-coder-ultra4/updated-characters2.webp' | relative_url }}" alt="Ada and Guido updated graphics." width="1280" height="800" loading="lazy" decoding="async"></a>
  <figcaption>Ada and Guido updated graphics</figcaption>
</figure>

Here is a preview of one of the fights:

{% assign fight_preview = '/assets/images/opengame-jam/astra-6-3/Street-Coder-Grace-vs-Ada-640.gif' | relative_url %}
{% assign fight_video = '/assets/images/opengame-jam/astra-6-3/Street-Coder-Grace-vs-Ada.mp4' | relative_url %}
<figure class="post-screenshots jam-clip jam-fight">
  <a class="fight-play" href="{{ fight_video }}" aria-label="Play Grace Hopper versus Ada Lovelace, 27 seconds">
    <img src="{{ fight_preview }}" width="640" height="360" loading="lazy" alt="Grace Hopper and Ada Lovelace face off at sunset on the Kowloon Exchange rooftop.">
    <span>▶&ensp;Play fight &nbsp;·&nbsp; 0:27</span>
  </a>
  <video hidden controls playsinline preload="none" width="640" height="360" aria-label="Grace Hopper versus Ada Lovelace" src="{{ fight_video }}"></video>
  <figcaption>Grace Hopper vs Ada Lovelace &nbsp;·&nbsp; <a href="{{ fight_video }}" target="_blank" rel="noopener">Open MP4 ↗</a></figcaption>
</figure>
<script>
(() => {
  const play = document.querySelector('.jam-fight .fight-play');
  const video = document.querySelector('.jam-fight video');
  if (!video.canPlayType('video/mp4')) return;
  {% if site.show_drafts %}
  // WEBrick can answer a mid-stream range request with 304 instead of 206.
  // Only if a seek fails on the draft server, retry with a complete local copy.
  video.addEventListener('error', async () => {
    if (!video.seeking) return;
    const position = video.currentTime;
    try {
      const response = await fetch(video.src, {cache: 'no-store'});
      if (!response.ok) return;
      video.src = URL.createObjectURL(await response.blob());
      video.currentTime = position;
      await video.play();
    } catch {
      // Native controls and the direct link remain available.
    }
  }, {once: true});
  {% endif %}
  if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
    play.hidden = true;
    video.poster = play.querySelector('img').src;
    video.hidden = false;
    return;
  }
  play.addEventListener('click', event => {
    if (event.button || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
    event.preventDefault();
    play.hidden = true;
    video.hidden = false;
    video.focus({preventScroll: true});
    video.play().catch(() => {
      // Leave native controls available if the browser asks for another tap.
      if (video.error) {
        video.hidden = true;
        play.hidden = false;
        play.focus({preventScroll: true});
      }
    });
  });
})();
</script>

## Then came Astra 6.3

Astra 6.3 was doing some amazing work on my test prompts so I figured I'd have to give it a go on this project. Unfortunatly the svg capabilities, as amazing as they are, were still not great on realistic human characters:


However astra 6.3 was great at understanding the animation techniques and also better at applying them and reworking as necesarry. So after working for about 30 hours streight it had come up with some decent animations and the main issue with it's attempt was most of the characters looking like they were having a nice lay down rather than getting knocked out when they were ko'd:

<figure class="post-screenshots jam-clip">
  <a href="{{ '/assets/images/opengame-jam/astra-6-3/Street-Coder-Hamilton-KO.mp4' | relative_url }}"><img src="{{ '/assets/images/opengame-jam/astra-6-3/Street-Coder-Hamilton-KO-512.gif' | relative_url }}" width="512" height="288" loading="lazy" alt="Margaret Hamilton’s knockout animation in a fight with Dennis Ritchie."></a>
  <figcaption><a href="{{ '/assets/images/opengame-jam/astra-6-3/Street-Coder-Hamilton-KO.mp4' | relative_url }}">Watch the knockout at full size</a> (4 seconds)</figcaption>
</figure>

## Better Audio
While the game and sound effects were ok the robotic voices really detracted from the gameplay so I signed up for a divinci account to generate eleven labs spoken audio and had Astra generate better bits.


## The final game

Probably still going to be doing some tweaking over the coming days but I've published the game and you can check it out and play it now:

Please vote or comment on the open game platform if you enjoyed the game.

<figure class="post-screenshots jam-clip jam-preview">
  <video controls muted playsinline preload="none" width="384" height="216" aria-label="Six-second silent preview of Ada Lovelace starting a fight"
    poster="{{ '/assets/images/opengame-jam/astra-6-3/Street-Coder-Ada-card-384.avif' | relative_url }}"
    src="{{ '/assets/images/opengame-jam/astra-6-3/Street-Coder-Ada-Hover-6s.mp4' | relative_url }}">
    <a href="{{ '/assets/images/opengame-jam/astra-6-3/Street-Coder-Ada-Hover-6s.mp4' | relative_url }}">Watch the six-second gameplay preview</a>
  </video>
  <figcaption><a href="https://opengame.io/g/3x5cjyaa6v">Play Street Coder on OpenGame</a></figcaption>
</figure>
<script>
  document.querySelector('.jam-preview video').addEventListener('pointerenter', event => {
    if (event.pointerType === 'mouse' && matchMedia('(prefers-reduced-motion: no-preference)').matches) {
      event.currentTarget.play().catch(() => {});
    }
  });
</script>

- [Full demo video on youtube](https://youtu.be/8N8ZYgC66RI)
- [Game Jam page](https://opengame.io/g/3x5cjyaa6v)
- [Play on GitHub Pages](https://puzzleduck.github.io/Street-Coder/)
- [Source on GitHub](https://github.com/PuZZleDucK/Street-Coder)

{% include screenshot-viewer.html %}
