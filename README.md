# PokeProtocol: P2P UDP Battle System

**PokeProtocol** is a networked, turn-based battle simulation engine implementing a custom Application Layer protocol over UDP. 

Designed to demonstrate network programming concepts learned from our CSNETWK class. Project connects unreliable transport layers and synchronized game states. It implements a custom reliability layer (ARQ) to ensure message delivery, ordering, and state consistency without relying on TCP.

## Features

### Networking & Protocol
* **Custom Reliability Layer:** Implements Stop-and-Wait ARQ logic over UDP, featuring sequence numbers, acknowledgments (ACKs), and automatic retransmission handling.
* **State Synchronization:** Deterministic state machines on both peers ensure game logic remains perfectly synced.
* **Conflict Resolution:** Automatic discrepancy detection and resolution protocols (Resolution Requests) to prevent state desynchronization.

### Gameplay Modes
* **Host & Joiner:** Classic 1v1 peer-to-peer battling.
* **Spectator Mode:** Allows third parties to connect to a host and watch the battle and chat in real-time without influencing game state.
* **Interactive CLI:** Rich command-line interface with pagination, input validation, and ASCII art.

### Extras
* **In-Game Chat:** Asynchronous messaging overlay supporting text and Base64-encoded stickers.
* **Complex Mechanics:** Includes type effectiveness (Super Effective/Not Very Effective), dual-types, and special stat boosts.

## Project Structure

```text
.
├── data/                      # CSV data for Pokemon stats and moves
├── docs/                      # Protocol definitions (RFC) and guides
├── scripts/
│   ├── interactive_battle.py  # Main entry point for CLI gameplay
│   └── example_battle.py      # Hardcoded example for quick testing
├── src/
│   ├── battle.py              # State machine and logic implementation
│   ├── game_data.py           # Data loaders for CSV parsing
│   ├── messages.py            # Protocol message serialization/deserialization
│   └── peer.py                # Core networking and reliability layer
└── tests/                     # Automated test suite
```

## Project Workflow & Logic

The system operates on a strictly defined **RFC PokeProtocol** specification. Below is the complete lifecycle of a battle session.


### 1. Handshake & Setup

#### Connection

* UDP is connectionless, so a logical connection is established via a:

  * `HANDSHAKE_REQUEST`
  * `HANDSHAKE_RESPONSE`
    flow.

#### Seeding

* The **Host** generates a random seed during the handshake.
* Both peers use this seed for their **Random Number Generators (RNG)**.
* This guarantees deterministic damage calculations on both sides.

#### Setup

* Peers exchange `BATTLE_SETUP` messages containing:

  * Pokémon choices
  * Stat distributions
 
    
### 2. The Battle State Machine

The game progresses through strict phases to ensure **atomicity** and synchronization.

#### States

1. **WAITING_FOR_MOVE**

   * The Host (Turn 1) or the current attacker selects a move.

2. **ANNOUNCEMENT**

   * Sender transmits `ATTACK_ANNOUNCE`.
   * Receiver validates the move and responds with `DEFENSE_ANNOUNCE`.

3. **PROCESSING_TURN**

   * Both clients independently calculate damage using:

     * The shared RNG seed
     * The agreed damage formula

4. **REPORTING**

   * Both clients exchange `CALCULATION_REPORT` messages containing:

     * Calculated damage
     * Remaining HP

5. **VALIDATION**

   * If calculations match:

     * Peers exchange `CALCULATION_CONFIRM`.
   * If calculations differ:

     * A `RESOLUTION_REQUEST` is triggered to enforce the authoritative state.

6. **TURN FLIP**

   * The state machine flips the active turn to the opposing player.


### 3. Reliability Layer

Because UDP does not guarantee delivery, a **ReliabilityLayer** wraps all critical messages.

#### Features

* **Sequence Numbers**

  * Every message is tagged with a monotonically increasing ID.

* **Retries**

  * If an ACK is not received within **500ms**, the message is retransmitted.
  * Retries are limited to **3 attempts**.

* **Deduplication**

  * The receiver tracks processed sequence numbers.
  * Duplicate packets caused by latency or retransmission are safely ignored.


<br>

## How to Run
No external dependencies are required. The project uses the standard Python library.

### 1. Start the Host
The host initiates the game server.

```bash
python scripts/interactive_battle.py host
# Follow prompts to set port (default 8888) and select Pokemon
```

### 2. Start the Joiner
The joiner connects to the host's IP address.

```bash
python scripts/interactive_battle.py joiner
# Enter Host IP (use 127.0.0.1 for local) and Host Port
```

### 3. (Optional) Start a Spectator
Spectators can join at any time.

```bash
python scripts/interactive_battle.py spectator
```


