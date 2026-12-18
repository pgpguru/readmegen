# Professional README Generator

This command-line application asks questions about your project. Then it writes a complete `README.md` file from your answers.

> **Context:** I made this project in 2021 as homework for the Columbia Engineering Full Stack Web Development Boot Camp (Unit 09). The boot camp supplied the assignment and some starter code. I do not maintain this project. For my current work, see [pgpguru.github.io](https://pgpguru.github.io/).

![Example of the generator in a terminal](demo/code.PNG)

## Functions

- Asks for the title, description, installation, usage, license, contribution and test information.
- Adds a license badge and a table of contents.
- Writes the result to a new `README.md` file. An example is in [`sample/README.md`](sample/README.md).

## Technology

| Part | Technology |
| --- | --- |
| Runtime | Node.js |
| Questions | Inquirer 7 |
| Files | Node.js `fs` module |

## Install

1. Install [Node.js](https://nodejs.org/) 16. This project uses packages from 2021. Later Node.js versions can show errors.
2. Clone the repository:
   ```bash
   git clone https://github.com/pgpguru/readmegen.git
   ```
3. Go to the project folder:
   ```bash
   cd readmegen
   ```
4. Install the dependencies:
   ```bash
   npm install
   ```

## Use the application

1. Start the application:
   ```bash
   npm start
   ```
2. Answer each question in the terminal.
3. Open the new `README.md` file in the project folder.

