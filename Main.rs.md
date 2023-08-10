### `main.rs` 

This file contains the primary function to start and run a server. It sets up the necessary configurations, logging mechanisms, and initiates the server's main event loop.

---

#### **Modules and Dependencies**

- **Server Module**: `mod server;`
- **Server Struct**: `use crate::server::server::Server;`
- **Logging Utilities**: `use flexi_logger::{FileSpec, Logger, WriteMode\};`
- **Logging Macro**: `use log::info;`

---

#### **Main Function**

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> { ... }
```

- **Purpose**: Starts the server and initializes logging.
  
- **Details**:
  - **Logger Initialization**: Uses `flexi_logger` to set up logging. The logger writes logs to a file and uses a buffer before flushing. Logging is set at the 'info' level with some specific modules at the 'trace' level.
  - **Server Address**: The default IP is set to `0.0.0.0` and the port is `1935`.
  - **Server Initialization**: Creates a new instance of the `Server` struct with the address derived from the provided IP and port.
  - **Logging**: Prints a message to the console about the server's starting address and logs the server's start using the \`info\` macro.
  - **Running the Server**: The server runs asynchronously awaiting its completion.

---

### Tips for Developers:

1. To change the default IP and port for the server, modify the values of `ip` and `port` in the main function.
2. For detailed logs regarding specific modules, adjust the log levels in the Logger initialization.
