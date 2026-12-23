# Brainblox

**The first PQ AI game.** A world forged from a real AI, shattered into 130,010 pieces and post-quantum sealed on Solana.

Play: [brainblox.world](https://brainblox.world) · Leaderboard: [brainblox.world/leaderboard](https://brainblox.world/leaderboard) · Code: [README](https://github.com/anontzi/brainblox#readme)

[![Watch the video](https://brainblox.world/media/brainblox-trailer.jpg)](https://brainblox.world/media/brainblox-trailer.mp4)

## What it is
Brainblox takes Qwen3.5-0.8B, a real 533 MB AI model, and stores the whole file on Solana. Every piece is signed with ML-DSA-44, a post-quantum signature standard from NIST. In the game, every byte of that model becomes a block, and the guide you chat with is the same model, running on your own computer with no internet.

## On chain
| | Solana Edgenet | Solana devnet |
|---|---|---|
| Pieces | 130,010 of 4,096 bytes | 380,370 of 1,400 bytes (uploading) |
| Who checks ML-DSA-44 | the network itself (v2 transactions) | our program, on chain |
| Proof | [first transaction](https://explorer.solana.com/tx/dcf3d3f35a5cad2c57b6f0c13e0e33e446f4e1030b4e7e8a32b0a3cd143a48c5?cluster=custom&customUrl=https%3A%2F%2Fedgenet.solana.com), all ids in `txs.json` | [program](https://explorer.solana.com/address/9vKvdtRyiFhMDwqxPxv3hQu34MSnxrfPk2pGGuDaB8VL?cluster=devnet) |

File sha256: `bd258782e35f7f458f8aced1adc053e6e92e89bc735ba3be89d38a06121dc517`

## How to play
- **In the browser:** open brainblox.world and press *Run in this browser*. It rebuilds the model from Edgenet, checks it, then asks you to turn the internet off.
- **On your computer, with chat:** `curl -fsSL https://brainblox.world/play.sh | bash` (macOS or Linux, Node.js 20+).

## In the game
![The crew: Toly, Mert, Alon, Cat and Dog](https://brainblox.world/crew.png)
- **Explore:** walk, run, jump, fly over a million bytes. Point at a block to see which transaction it came from.
- **Missions:** find a chunk, hunt glitches, fix the brain, hunt a byte, train the AI, fly. Each one earns XP signed with your ML-DSA-44 key.
- **Sync:** send your XP to Edgenet in one post-quantum transaction and appear on the leaderboard.
- **The bunker:** build a swap offline, sign it with ML-DSA-44, and NEAR Intents delivers it once you are back online. Solana, Ethereum, Base, BNB Chain and Robinhood Chain. No Brainblox fee, and nobody holds your coins.

## Controls
| Key | Action |
|---|---|
| WASD, mouse | move and look |
| Shift | run |
| Space | jump, twice to fly |
| V | first or third person |
| C | choose character |
| T | chat |
| J | tasks |
| Click or F | shoot |
| E | use (bunker door, terminals) |
| R / E / X | repair mode |

## Your key
Your ML-DSA-44 key is made in the browser and never leaves it. Write down the 24 words; they bring the key back on another device. They are not a Solana wallet phrase.