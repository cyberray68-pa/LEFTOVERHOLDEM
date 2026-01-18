# Leftover Rays — Texas Hold'em Starter (Trae IDE friendly)

This is a small, working Texas Hold'em starter project:
- Node/Express server
- WebSocket realtime table state
- Client renders: table background, dealer (20-frame spritesheet), cards (grid sheet), chips
- Shared game engine (deck, hand phases, betting actions)

## Run
1) Install Node.js (18+)
2) In this folder:
```bash
npm install
npm run dev
```
3) Open:
- http://localhost:3000

## Controls
- Join table
- Start hand
- Action buttons: Fold / Call / Raise

## Assets
Replace any PNGs in `/assets` with your own if you want.
This starter uses simple grid-slicing (no TexturePacker required).

## Dealer animation
Dealer animates on every hand phase:
HAND_START -> shuffle
DEAL_HOLE -> deal loop
FLOP/TURN/RIVER -> burn + deal
SHOWDOWN -> look
PUSH_POT -> pushPot
CLEANUP -> collect

## Notes
This is a starter meant to be easy to extend:
- Add blinds posting rules
- Add side pots / all-in
- Add hand evaluator upgrades
- Add multi-table and auth
