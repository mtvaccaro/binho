# Biñho

Biñho is a Brazilian tabletop flick-football game, rebuilt for the browser as real-time multiplayer. Two players take turns shooting one ball at each other's goal, banking it off the walls and pegs. First to three wins.

**Play it: [binho.vercel.app](https://binho.vercel.app)**. Start a game and send the room link to a friend.

<p align="center">
  <img src="docs/title.jpg" width="620" alt="Biñho title screen">
  &nbsp;
  <img src="docs/match.jpg" width="230" alt="A live match: scoreboard, pitch with pegs, and whose shot it is">
</p>

## What I was going for

- **The feel of the physical board.** A pitch ringed with pegs to bank shots off, and aiming by dragging back from anywhere on the field, like pulling a finger back to flick.
- **No accounts, no lobby.** Starting a game creates a four-letter room code in the URL. Your opponent opens the link, types a name, and you're playing.
- **One source of truth for the ball.** The server runs the physics loop and broadcasts the ball's position, so both players always see the same shot, even on slow connections.
- **A broadcast look.** A custom display face, a scoreboard bar, and a turn banner aim to make a two-person game feel like a match.

## Stack

- Client: React 19 and Vite, deployed on Vercel. Collision and vector math are hand-written in `client/src/physics.js`.
- Server: Node, Express and Socket.IO, deployed on Railway. It handles rooms, turns, scoring, restarts and disconnects.

## Run it locally

```bash
cd server && npm install && node index.js   # port 3000
cd client && npm install && npm run dev      # connects to localhost:3000
```
