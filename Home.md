## Overview

Instaco is a Node.js-based tool that processes exported Instagram data, imports it into a local SQLite database, and generates reports about account relationships.

It helps users identify:
- Accounts that do not follow you back
- Users who previously followed you but later unfollowed you

The goal of the project is to provide a simple offline analysis of Instagram follow relationships using exported data.

## Features

- Imports Instagram exported data files
- Stores processed data in a local SQLite database
- Tracks follower and following relationships
- Detects:
  - Non-followers
  - Unfollowers over time
- Generates a text report with results