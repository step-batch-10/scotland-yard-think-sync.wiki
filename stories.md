<div align="center">

# 🎩 Scotland Yard Game Stories

</div>

---

## 🏠 Main Page (Lobby)

### 🔐 Log In

```
As a player,
I want to log into the game using a unique username,
So that I can host or join a game.
```

- If the username is **new**, start a fresh session.
- If the username already exists, **rejoin** the ongoing session.

---

## 🎲 Host Game

### 🛠️ Create Game Room

```
As a player,
I want to host a game,
So that I can play with my friends.
```

- Once logged in, clicking **Host Game** creates a private room.
- Display a unique **Room ID**.

### 📤 Share Room ID

```
As the host,
I want to share the room ID,
So that others can join my session.
```

- Optional: Set player count and rules before starting.

---

## 🔗 Join Game

### 🚪 Join via Room ID

```
As a player,
I want to join a game using a Room ID,
So that I can get into a session quickly.
```

- If the Room ID is **valid**, join the game.
- If the Room ID is **invalid**, show an error message.
- If the room is **full**, inform the player and allow re-entry.

---

## 🎭 Assign Roles

```
As a player,
I want to know my role,
So that I can plan my strategy.
```

- One player is randomly assigned as **Mr. X**.
- Others become **Detectives**.
- Notify all players of their roles.

```
As a player,
I want to be notified of all the roles after they are assigned,
So that I know who is playing as which character.
```

---

## 🎫 Distribute Tickets

```
As a player,
I want to receive tickets based on my role,
So that I can play the game.
```

- **Mr. X** gets: Taxi, Bus, Underground, Secret, Double Move.
- **Detectives** get: Taxi, Bus, Underground.

---

## 📍 Starting Positions

```
As a player,
I want to be assigned a starting position,
So I can begin the game.
```

- Random or strategic assignment of starting points.

---

## 🎮 Game Interface & Interactions

### 🔦 Turn Indicator

```
As a player,
I want to know whose turn it is,
So that I don't miss mine
And I can know the current player,
```

- Highlight the active player's pawn and notify them.

### ✨ Move Highlights

```
As a player,
I want to see all possible destinations from my position,
So that I can select my destination.
```

### 🎫 Ticket Selection

```
As a player,
I want to see all the valid tickets,
So that I can choose a ticket after selecting a destination.
```

### 👥 View Players

```
As a player,
I want to see all player's info,
So that I can strategize accordingly.
```

### 🕵️ Mr. X’s Reveal

```
As a detective,
I want to see Mr. X’s location on reveal turns,
So that I can track him.
```

- Reveal Mr. X’s position at designated turns.

### 💬 [Optional] In-Game Chat

```
As a player,
I want to communicate with others in-game,
So that we can coordinate and chat.
```

---

### 🎫 Player Move

```
As Mr. X,
I want to use standard transport tickets,
So that I can move around the map.
```

---

## 🕵️ Mr. X’s Moves

### 🎫 Secret Ticket

```
As Mr. X,
I want to use a secret ticket,
So that I can hide my transport method.
```

### 🚀 Double Move

```
As Mr. X,
I want to use a 2x ticket,
So that I can travel twice in single turn.
```

---

## 🌟 Game End Conditions

### 🎯 Mr. X Caught

```
As a player,
I want to be notified when Mr. X is caught,
So that I can know the detectives has won.
```

### ⏱️ 24 Rounds Passed

```
As a player,
I want to know when 24 rounds are over,
So that I can know Mr. X has won.
```

### ❌ Detectives Trapped

```
As a player,
I want to know when detectives can't move,
So that I can know Mr. X has won.
```

---

## 🎉 Game Conclusion

### 📜 Reveal Mr. X’s Travel Log

```
As a detective,
I want to see Mr. X's travel logs,
So that I can know where he travelled throughout the game.
```

### 🏆 Show Winner

```
As a player,
I want to see who won the game,
So that I can know the result.
```

- Optional: Show ticket usage and other stats.

---

## 🔁 Play Again [Optional]

- Option to return to the lobby or replay with the same group.
- Roles can be reshuffled or kept.

---

## ⚡ Quick Match [Optional]

- Instantly pair players in an available room.
- If none available, create a new one and wait.

---
