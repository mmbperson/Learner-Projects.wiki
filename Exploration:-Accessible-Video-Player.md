# Exploration: Accessible Video Player

## The Idea
I've been wanting to understand how to offer better solutions for this for awhile.
There are a few sites that do offer some great frame options, but they are only available for their site, or at best for a costly penny. Except a lot of people doing accessibility work are not able to afford high cost items.

## Research
- 2022 I got to interact with the amazing [DCMP](https://dcmp.org/) to ask about the video player that they were using which allowed for multiple languages for captions as well as audio descriptions. Here were some of what they shared:
  - They use multiple content delivery networks (CDN) & video players
  - [Brightcove](https://www.brightcove.com/en/) (video player) supports multiple audio tracks with both HLS and DASH.
  - If hosting hundreds-to-thousands of videos, they recommend [Brightcove](https://www.brightcove.com/en/), [JWDplayer](https://jwplayer.com/), or [BitMovin](https://bitmovin.com/). They all support multiple audio tracks and handle transcoding, distribution, and players. Easiest path - You upload your video, audio, and caption tracks, then copy an embedded code and post it anywhere. Just make sure to check behind vendor players to make sure they are accessible to screenreaders.
   - For DIY, without the need or expense of a CDN, they recommend starting with [AblePlayer](https://ableplayer.github.io/ableplayer/). This is an open source project that has a community of developers behind it, and plenty of documentation to get me started.
   - [DCMP](https://dcmp.org/) has (at that time, Nov 2022) about 12k videos with AD, and they have learned a lot about accessible video distribution from the several times they've had to migrate their library.
- [AblePlayer Wordpress plug-in](https://wordpress.org/plugins/ableplayer/)

## Process

### Lessons Along The Way