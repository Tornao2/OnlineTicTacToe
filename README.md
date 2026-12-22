# Online Tic-Tac-Toe

A multiplayer Tic-Tac-Toe game developed in Java with a JavaFX graphical interface. The application uses a client-server architecture and allows two players to play against each other on separate computers connected to the same local network.

## Features

- **User Accounts** - user registration and login.
- **Multiplayer Gameplay** - playing Tic-Tac-Toe between two computers over a local network.
- **Player Invitations** - finding available players and sending game invitations.
- **In-Game Chat** - exchanging messages during gameplay.
- **Rematches** - starting another game with the same opponent.
- **Player Statistics** - tracking wins, draws and losses.
- **Match History** - viewing previous games and results.
- **Player Ranking** - displaying the best players.

## Technologies

- Java 22
- JavaFX
- TCP Sockets
- Maven
- Jackson
- JUnit 5
- Mockito
- SLF4J

## Architecture

The application follows a client-server architecture. The server handles player connections and game-related communication, while clients provide the graphical interface and allow players to interact with the game.

Communication between clients and the server is handled using TCP sockets.

## Project Structure

The project is divided into client-side and server-side components, with separate classes responsible for user authentication, game logic, communication, chat, statistics and match history.
