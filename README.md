# diceStorm

A real-time collaborative dice rolling application built with Meteor.js. Perfect for tabletop gaming sessions, RPGs, and any situation where you need shared dice rolls.

## Overview

diceStorm is a web application that allows multiple users to roll various types of dice and see each other's rolls in real-time. Built on the Meteor.js framework, it provides instant synchronization across all connected clients, making it ideal for remote tabletop gaming sessions.

## Features

- **Multiple Dice Types**: Support for d4, d6, d8, d10, d12, d20, and d100
- **Real-time Synchronization**: All rolls are instantly visible to all connected users
- **Roll History**: Persistent log of all dice rolls with timestamps
- **User Attribution**: See who rolled what dice
- **Standard Dice Notation**: Uses familiar RPG dice notation (e.g., "2d6+3")
- **Sandstorm Compatible**: Can be deployed as a Sandstorm.io grain
- **Responsive Design**: Works on desktop and mobile browsers

## Tech Stack

- **Framework**: Meteor.js 1.3.1
- **Frontend**:
  - Blaze templating engine
  - HTML5
  - CSS3
- **Backend**:
  - Node.js (via Meteor)
  - MongoDB (via Meteor)
- **Libraries**:
  - d20.js - Dice rolling library
  - jQuery
  - ReactiveDict for state management
- **Packages**:
  - meteor-base
  - blaze-html-templates
  - session
  - ecmascript
  - reactive-dict

## Getting Started

### Prerequisites

- Node.js 4.x or higher
- Meteor.js 1.3.1+

### Installation

1. Install Meteor (if not already installed):
   ```bash
   curl https://install.meteor.com/ | sh
   ```

2. Clone the repository:
   ```bash
   git clone https://github.com/frigginglorious/diceStorm.git
   ```

3. Navigate to the project directory:
   ```bash
   cd diceStorm
   ```

4. Start the application:
   ```bash
   meteor
   ```

5. Open your browser to `http://localhost:3000`

## Usage

1. **Select a Die**: Click on any die type button (4, 6, 8, 10, 12, 20, or 100)
2. **View Results**: Your roll result appears immediately in the roll history
3. **Share with Others**: Send the URL to other players - they'll see all rolls in real-time
4. **Track History**: Scroll through the roll history to see past results

### Dice Types

| Die | Use Case |
|-----|----------|
| d4 | Damage for small weapons, minor healing |
| d6 | Most common die, attribute rolls, damage |
| d8 | Medium weapon damage, healing spells |
| d10 | Damage, percentile (with d100) |
| d12 | Heavy weapon damage |
| d20 | Attack rolls, saving throws, skill checks |
| d100 | Percentile rolls |

## Project Structure

```
diceStorm/
├── both/                        # Shared client/server code
│   ├── d20.js                   # Dice rolling library
│   └── rolls.js                 # Rolls collection and methods
├── client/                      # Client-side code
│   ├── diceStorm.html           # Main template
│   ├── roller.js                # Dice roller logic
│   ├── serverCall.js            # Server communication
│   └── stylesheets/
│       └── style.css            # Application styles
├── server/                      # Server-side code
│   └── serverFun.js             # Server functions
├── .meteor/                     # Meteor configuration
│   ├── packages                 # Package dependencies
│   ├── platforms                # Target platforms
│   └── release                  # Meteor version
├── .sandstorm/                  # Sandstorm deployment config
│   ├── Vagrantfile
│   ├── build.sh
│   ├── launcher.sh
│   └── sandstorm-pkgdef.capnp
└── README.md                    # This file
```

## API

### Meteor Methods

#### `rollIt(dieType)`

Rolls a die of the specified type and stores the result.

**Parameters:**
- `dieType` (Number|String): The type of die to roll (e.g., 20 for d20)

**Returns:** Inserts roll result into the Rolls collection

### Collections

#### Rolls

Stores all dice roll records.

**Schema:**
```javascript
{
  theRoll: Number,      // The roll result
  dieType: String,      // Type of die rolled
  createdAt: Date,      // Timestamp
  owner: String,        // User ID
  username: String      // Display name
}
```

## Deployment

### Standard Meteor Deployment

```bash
meteor deploy your-app-name.meteorapp.com
```

### Sandstorm Deployment

The application includes Sandstorm configuration for deployment as a grain:

1. Install Vagrant and VirtualBox
2. Navigate to `.sandstorm` directory
3. Run `vagrant up`
4. Follow Sandstorm packaging instructions

## Development

### Running Tests

```bash
meteor test --driver-package meteortesting:mocha
```

### Adding New Dice Types

1. Add the die button in `client/diceStorm.html`
2. The d20.js library handles the actual rolling logic
3. Results are automatically stored and synchronized

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-dice-feature`)
3. Commit your changes (`git commit -m 'Add new dice feature'`)
4. Push to the branch (`git push origin feature/new-dice-feature`)
5. Open a Pull Request

## License

This project is open source and available for use and modification.

## Acknowledgments

- [d20.js](https://github.com/michaelenger/d20.js) by Michael Enger - Dice rolling library
- Meteor Development Group for the Meteor.js framework
- The tabletop gaming community for inspiration

## Related Projects

- [Sandstorm.io](https://sandstorm.io/) - Self-hostable web app platform
