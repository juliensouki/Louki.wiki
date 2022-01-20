The repository is organized as follow:

    .
    ├── assets/              # Ressources used by Github wiki and the client
    ├── views/               # Error page displayed when db connection fails
    │
    ├── src/
    │   │
    │   ├── client/          # Front-end part (react)
    │   ├── server/          # Back-end part (nodeJS)
    │   ├── shared/          # Data structures shared by Front-end and Back-end (typescript)


The client is organized as follow:

    .
    ├── client/
    │   │
    │   ├── components/      # All react components
    │   ├── lang/            # Language related logic and texts
    │   ├── requests/        # API calls
    │   ├── store/           # Music player and manager logic

The server is organized as follow:

    .
    ├── server/
    │   │
    │   ├── config/          # Server configuration
    │   ├── db/              # Database related logic
    │   ├── filesReader/     # Files metadata reader
    │   ├── filesWatcher/    # Files change watcher
    │   ├── logger/          # simpleNodeLogger
    │   ├── musicLoader/     # Music player and manager logic
    │   ├── routes/          # API routes
    │   ├── upload/          # Image upload