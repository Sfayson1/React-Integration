# React Integration – Tic-Tac-Toe

## Project Overview

This project was completed as part of a React guided practice assignment. The purpose of the project was to learn how React components, properties (props), state, and event handling can be used to create an interactive web application.

The application is a Tic-Tac-Toe game that allows two players to alternate between X and O. The application keeps track of the state of the game and determines when a player has won.

## Technologies Used

- React
- JavaScript
- JSX
- CSS
- Node.js
- npm

## Features

The completed application includes:

- A reusable Square component
- A 3 × 3 Tic-Tac-Toe game board
- Data passed between components using props
- React state management using useState
- Click event handling
- Alternating turns between X and O
- Prevention of changes to occupied squares
- Automatic winner detection
- Display of the next player
- Display of the winning player

## React Concepts Practiced

### Components

The game board is built using reusable React components. Each individual square is represented by a Square component.

## Props

Properties are used to pass information from the Board component to each Square component. The value prop determines whether a square displays X, O, or nothing.

## State

The application uses the useState Hook to keep track of:

- The values stored in the nine squares
- Whether X or O should play next

## Event Handling

Each square receives an onSquareClick function. When a player clicks an available square, the application updates the game state and displays the appropriate X or O.

## Winner Detection

The `calculateWinner()` function checks the possible winning combinations after each move. When three matching values appear in a winning combination, the application displays the winner and prevents additional moves.

## Running the Application

### Install the project dependencies

```bash
npm install
```

Start the React development server:

```bash
npm start
```

Open the application in a browser at:

```bash
http://localhost:3000
```

## Screenshots

The screenshots for this guided practice are saved in the same repository as the README.md file.

### Tic-Tac-Toe Board

![numbered squares](screenshot2.png)

### Interactive Board

![squares are now clickable](screenshot3.png)

### Player X Wins

![Winner is x](screenshot5.png)

### Player O Wins

![Winner is o](screenshot6.png)

### Draw Game

![draw game](screenshot4.png)

## Author

Sherika Fayson
