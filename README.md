# Topps Total: the card table

A two-player version of the baseball game printed on the backs of the 2004 and 2005 Topps Total cards, plus a new 2027 set made from the 2026 season. Each player sits at their own screen.

**Play:** open the website, choose "Open a table online", and send the other player the link.

## How it works

1. Draft nine batters and one pitcher each from 2,212 cards (734 from 2004, 576 from 2005, 902 in the new 2027 set). Optional: one wildcard each.
2. Set your batting order.
3. The pitcher rolls a 20-sided die. 1 to 10 are themselves, 11 counts as 1, 12 as 2, and so on up to 20, which counts as 10.
4. That number picks a row on both cards. Red beats yellow, yellow beats green, green beats red. On the same color, the batter wins.

## The card pictures

The 2004 and 2005 cards are in the `cards` folder, front and back, one folder per year:

- `cards/2004/2004-Topps-Total-050-Albert-Pujols-back.jpg`
- `cards/2005/2005-Topps-Total-001-Rafael-Furcal-front.jpg`

The game shows them on its own. Nobody has to load anything. If a picture is ever missing, that card shows as a plain typeset card.

## The 2027 set

Everybody with at least 130 plate appearances or 130 batters faced in 2026 has a card. The charts follow the pattern of the printed 2005 cards: each season is measured against the league, then given as many hits, walks and outs as the printed charts give a season like it. The design is original.

- Nobody in the 2027 set has more than two home runs or more than seven ways to reach base.
- Players who lost a month or more to injury in 2026 (Aaron Judge, Corey Seager, Garrett Crochet and others) have charts that lean on their careers.
- Shohei Ohtani is one card with two charts, batting on the left and pitching on the right. Draft him with both places open and he fills both, so that player makes one fewer pick. If one place is already filled, he takes the other.

Player photos aren't included. Click a card and choose "Add a photo", or load a folder of pictures named after the players (`Paul Skenes.jpg`). They stay in your browser and go to the other player during a game.

Statistics: the information used here was obtained free of charge from and is copyrighted by Retrosheet. Interested parties may contact Retrosheet at "www.retrosheet.org".

## What's in here

| File | What it does |
| --- | --- |
| `index.html`, `style.css`, `app.js` | The page |
| `rules.js` | The rules. Both screens work out the game from the same list of moves |
| `sets.js` | Every card's chart, read from the card backs |
| `set27.js` | The 2027 set |
| `net.js` | Connects the two browsers, using [PeerJS](https://peerjs.com) (MIT) and its public server to find each other |
| `relay.js` | The backup route. If the browsers can't connect directly, scrambled moves go through two public MQTT relays |
| `pics.js` | Finds the card pictures, and opens photos or zips somebody adds, using [fflate](https://github.com/101arrowz/fflate) (MIT) |
| `die.js` | The 20-sided die |

Fonts: Barlow and Barlow Condensed (SIL Open Font License).

Made for two friends. Not made by or connected to The Topps Company or Major League Baseball. Names belong to their owners.
