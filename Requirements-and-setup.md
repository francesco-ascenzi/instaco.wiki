## Requirements

- Node.js 24.10.0 or newer
- npm or compatible package manager
- A local file system with access to:
  - `settings.json` for configuration
  - JSON export files in the configured input directory
  - SQLite database file path defined in the config

## Setup

Open a terminal and type:

```
git clone https://github.com/francesco-ascenzi/instaco.git
cd instaco
npm install
```

Then build and run the project with:

```
npm run build:start
```

After the first time you can simply do:

```
npm start
```