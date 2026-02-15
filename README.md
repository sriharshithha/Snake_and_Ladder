import random

# Snakes and ladders positions
snakes = {
    16: 6,
    48: 30,
    62: 19,
    64: 60,
    93: 68,
    95: 24,
    97: 76,
    98: 78
}

ladders = {
    1: 38,
    4: 14,
    9: 31,
    21: 42,
    28: 84,
    36: 44,
    51: 67,
    71: 91,
    80: 100
}

def roll_dice():
    return random.randint(1, 6)

def move_player(player, position):
    dice = roll_dice()
    print(f"{player} rolled a {dice}")

    if position + dice > 100:
        print(f"{player} needs exact number to reach 100")
        return position

    position += dice

    if position in snakes:
        print(f"🐍 Oops! Snake bite! Going down from {position} to {snakes[position]}")
        position = snakes[position]

    elif position in ladders:
        print(f"🪜 Yay! Ladder climb! Going up from {position} to {ladders[position]}")
        position = ladders[position]

    return position

def play_game():
    player1_pos = 0
    player2_pos = 0

    while True:
        input("\nPlayer 1 press Enter to roll dice...")
        player1_pos = move_player("Player 1", player1_pos)
        print(f"Player 1 position: {player1_pos}")

        if player1_pos == 100:
            print("🎉 Player 1 wins!")
            break

        input("\nPlayer 2 press Enter to roll dice...")
        player2_pos = move_player("Player 2", player2_pos)
        print(f"Player 2 position: {player2_pos}")

        if player2_pos == 100:
            print("🎉 Player 2 wins!")
            break

if __name__ == "__main__":
    print("🎲 Welcome to Snake and Ladder Game 🎲")
    play_game()
