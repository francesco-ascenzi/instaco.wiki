Instaco execution follows these steps:

1. Start the application with `npm run build:start` or run the compiled `dist/index.js` after building.
2. The CLI loads configuration from `settings.json`.
3. The app prompts the user to confirm current settings.
4. It scans the configured input directory for JSON files.
5. Each file is automatically detected as either a followers export or a followings export.
6. The user confirms the discovered files before processing.
7. The tool imports followings and followers data into SQLite tables:
   - `new_followers` for the newly imported followers export
   - `followings` for the imported followings export
8. It generates a previous follower state report using `prev_followers_<date>.txt`.
9. It swaps the `followers` table with `new_followers` so the latest follower set becomes the base state.
10. It generates an unfollow report using `unfollowed_me_<date>.txt`.
11. The user can choose to restart the process or exit.

Key service files involved in workflow:

- `src/services/main.ts` - main CLI loop, config confirmation, file discovery, import and export flow
- `src/services/files.ts` - file detection and export generation
- `src/services/importer.ts` - batch import of parsed JSON data into the database
- `src/services/tables.ts` - table cleanup and swap operations