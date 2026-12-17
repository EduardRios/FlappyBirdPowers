# Flappy Bird Powers

A Flappy Bird clone for mobile with random power-ups, built with React Native and Expo.

## How to play

Hold the screen to fly up and let go to fall. Pass through the gaps to score, and touch a power-up to activate it for five seconds.

| Power-up | Effect |
|---|---|
| Shrink | Makes the bird smaller |
| Invisible Walls | Hides the pipes and lets you fly through them |
| Reverse Gravity | Pushes the bird upward |

## Run it

You need Node.js and the [Expo Go](https://expo.dev/go) app or an emulator.

```bash
git clone https://github.com/EduardRios/FlappyBirdPowers.git
cd FlappyBirdPowers
npm install
npm start
```

## How it's built

The game loop, movement and collisions are in `App.js`. Each power-up is an object with a start and an end action, defined in `Powers.js`, so adding a new one takes a few lines.
