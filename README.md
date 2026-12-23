# Topps Total: the card table

A two-player version of the baseball game printed on the backs of the 2004 and 2005 Topps Total cards, plus a new 2027 set made from the 2026 season. Each player sits at their own screen.

**Play:** open the website, choose "Open a table online", and send the other player the link.

## How it works

1. Draft nine batters and one pitcher each from 2,213 cards (734 from 2004, 576 from 2005, 903 in the new 2027 set). Optional: one wildcard each.
2. Set your batting order.
3. The pitcher rolls a 20-sided die. 1 to 10 are themselves, 11 counts as 1, 12 as 2, and so on up to 20, which counts as 10.
4. That number picks a row on both cards. Red beats yellow, yellow beats green, green beats red. On the same color, the batter wins.

## The card pictures

**There are no card pictures in this repository, and please don't add any.** One player chooses their own zip files of card scans on the start page. The pictures are kept in that browser and sent straight to the other player while they play.

File names the page understands:

- `2005-Topps-Total-001-Rafael-Furcal-back.jpg`
- `050 - Albert Pujols - Back.jpg`

Without pictures the game still works, with plain typeset cards.

## The 2027 set

Everybody with at least 130 plate appearances or 130 batters faced in 2026 has a card. The charts follow the pattern of the printed 2005 cards: each season is measured against the league, then given as many hits, walks and outs as the printed charts give a season like it. The design is original.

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
| `pics.js` | Opens the zip files, using [fflate](https://github.com/101arrowz/fflate) (MIT) |
| `die.js` | The 20-sided die |

Fonts: Barlow and Barlow Condensed (SIL Open Font License).

Made for two friends. Not made by or connected to The Topps Company or Major League Baseball. Names belong to their owners.
