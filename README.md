# 🎮 Pokémon Battle Game

A fun and interactive **Pokémon Battle Game** built using **HTML**, **CSS**, and **JavaScript**, powered by the **PokéAPI**.  
Players can fetch random Pokémon and battle based on their **experience points (XP)** — higher XP wins the round!

---

## 🚀 Features

✅ **Random Pokémon Generator** – Each player gets a random Pokémon every round.  
✅ **Live Battle System** – The Pokémon with higher base experience wins.  
✅ **Dynamic Scoreboard** – Automatically updates the scores of both players.  
✅ **PokéAPI Integration** – Fetches real Pokémon data like name, abilities, and image.  
✅ **Responsive UI** – Simple yet visually appealing interface for smooth gameplay.

---

## 🧩 Project Structure
📦 Pokemon-Game
├── index.html # HTML structure for the game interface
├── style.css # Styling for layout, colors, and card design
├── index.js # Game logic and API integration
└── README.md # Project documentation


---

## 💻 Technologies Used

| Technology | Purpose |
|-------------|----------|
| **HTML5** | Structure and UI layout |
| **CSS3** | Styling for game elements |
| **JavaScript (ES6)** | Core game logic and dynamic updates |
| **PokéAPI** | External API for Pokémon data |

---

## 🌐 API Used

**PokéAPI** – [https://pokeapi.co/api/v2/pokemon/](https://pokeapi.co/api/v2/pokemon/)  
- Provides Pokémon information such as:
  - Name  
  - Image (Dream World sprite)  
  - Abilities  
  - Base Experience  

---

## ⚙️ Game Flow

1. Two players — **John** and **Alice** — are initialized with scores starting at 0.  
2. When the user clicks the **“Fight”** button:
   - Two random Pokémon are fetched from the PokéAPI.  
   - Each player is assigned one Pokémon.  
3. The game compares both Pokémon’s **base experience (XP)**:
   - The player with **higher XP** wins the round.  
   - The winner’s score increases by 1.  
4. The updated score is displayed dynamically on the screen.

---

## 🧠 JavaScript Breakdown

| Function | Description |
|-----------|-------------|
| `getPokemon()` | Fetches a random Pokémon from the PokéAPI. |
| `displayPlayer1(response)` | Displays Player 1’s Pokémon details (name, image, XP, abilities). |
| `displayPlayer2(response)` | Displays Player 2’s Pokémon details (name, image, XP, abilities). |
| `initiate()` | Fetches and displays both players’ Pokémon. |
| Event Listener (`fight` button) | Starts the round, compares XP, and updates scores. |

---

## 🖼️ UI Overview

**Components:**
- 🧑‍🎮 **Player 1 Card** – Pokémon name, XP, abilities, and image.  
- 👩‍🎮 **Player 2 Card** – Same details for the opponent.  
- ⚔️ **Fight Button** – Triggers a new battle.  
- 🏆 **Scoreboard** – Displays live score updates.

---

## 🧾 Example Battle Result

Player 1: Pikachu (Base XP: 112)
Player 2: Bulbasaur (Base XP: 64)

🔥 Result: Player 1 Wins!
🏆 Score: John - 1 | Alice - 0


---

## 📦 Installation & Usage

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/pokemon-battle-game.git


