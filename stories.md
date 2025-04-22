<div align="center">

# 🎩 Scotland Yard Game Stories

</div>

---

## 🏠 Main Lobby

### 🔐 Log In

```
As a player,
I want to log into the game using a unique username,
So that I can host or join a game.
```

- If the player is **not logged in**, prompt them to log in.

---

## 🎲 Host Game

### 🛠️ Create Game Room

```
As a player,
I want to host a game,
So that I can play with my friends.
```

- Allow the player to create a game room.

### 📤 Share Room ID

```
As a host,
I want to share the room ID,
So that others can join the game session.
```

- Share the room ID with other players to join.

---

## 🔗 Join Game

### 🚪 Join via Room ID

```
As a player,
I want to join an existing game session using a room ID,
So that I can quickly get into a game without creating a new one.
```

- Join a game using a valid room ID.

---

## 🎭 Assign Roles

```
As a player,
I want to know my role,
So that I can strategize how to play the game.
```

- Randomly assign one player as **Mr. X**.
- Assign remaining players as **Detectives**.

```
As a player,
I want to be notified of all the roles after they are assigned,
So that I know who is playing as which character.
```

- Notify all players of their roles.

---

## 🎫 Distribute Tickets

```
As a player,
I want to receive the tickets based on my assigned role,
So I can have resources to play.
```

- Distribute appropriate tickets based on role:
  - **Mr. X**: Taxi, Bus, Underground, Secret, Double Move.
  - **Detectives**: Taxi, Bus, Underground.

---

## 📍 Assign Starting Positions

```
As a player,
I want to be assigned a starting position,
So that I can start playing.
```

- Assign random or strategic starting positions to each player.

---

## 🎮 Player Interaction (Game Page)

### 🔦 Turn Indicator

```
As a player,
I want to be notified of the current player's turn,
So that I don’t miss the opportunity to make my move,
And know whose turn it is.
```

- Highlight the current player's pawn.

### ✨ Move Highlights

```
As a player,
I want all the possible destinations to be highlighted from my position,
So that I can select the destination to move.
```

### 🎫 Ticket Selection

```
As a player,
I want to see the possible tickets,
So that I can select the ticket for the selected destination.
```

### 👥 View Players

```
As a player,
I want to be able to view all the players' info,
So that I can plan the strategy.
```

### 🕵️ Mr. X’s Reveal

```
As a detective,
I want to see the position of Mr. X,
So that I can catch him.
```

- Show Mr. X’s location only on reveal turns.

---

## 🕶️ Mr. X’s Move

### 🎫 Standard, Secret & Double Moves

```
As Mr. X,
I want to use secret ticket,
So that I can hide what transport I used.
```

```
As Mr. X,
I want to use 2x ticket,
So that I can travel twice in a single turn.
```

- Allow Mr. X to use standard, secret, or double move tickets.

---

## 🌟 Game End Conditions

### 🎯 Mr. X Caught

```
As a player,
I want to be notified that Mr. X is caught,
So that I can know the detectives won.
```

### ⏱️ 24 Rounds Passed

```
As a player,
I want to see 24 Mr. X rounds completed,
So that I can know Mr. X won.
```

### ❌ Detectives Trapped

```
As a player,
I want to see when no detectives can move,
So that I can know Mr. X won.
```

---

## 🎉 Game Conclusion

### 📜 Reveal Mr. X’s Travel Log

```
As a player,
I want to see Mr. X's travel logs,
So that I can know where all he moved.
```

### 🏆 Show Winner

```
As a player,
I want to see the winner banner,
So that I can know who won.
```

---

## 💬 Game Chat [Optional]

```
As a player,
I want to communicate with other players in the game,
So that we can coordinate and chat while playing.
```

---

## 🔁 Play Again [Optional]

```
As a player,
I want an option to play again with the same group after the game ends,
So that we can enjoy multiple rounds without rejoining manually.
```

- Return to the lobby if not continuing.
- Optional: To play again with the same group.
- Optional: Roles can be reshuffled or kept as is.

---

## ⚡ Quick Match [Optional]

```
As a player,
I want to quickly find a game session without needing a room ID,
So that I can start playing right away.
```

- Automatically pair players in an available room.
- If none exists, create a new one and wait for others.

---

## 👥 Number of Players [Optional]

```
As a host,
I want to choose the number of players before starting the game,
So that I can control how many people can join the session.
```

---

## 🎫 Ticket Usage Statistics [Optional]

```
As a player,
I want to see how many tickets each player used,
So that I can analyze gameplay and strategy after the game ends.
```

![Footer](images/footer.png)
