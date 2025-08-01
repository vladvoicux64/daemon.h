# `daemon.h` – Minimalist Header-Only Daemon Library

This header-only C library provides a clean interface for creating **new-style UNIX daemons**, handling process lifecycle, logging, configuration management, and optional `systemd` integration.

## Features

* **Event loop and lifecycle control** for daemons
* **Logging API** with multiple log levels (ERROR, INFO, DEBUG)
* **Optional integration with `systemd`** via `sd_notify`
* **Signal handling**: supports `SIGTERM` for shutdown and `SIGHUP` for live configuration reloads
* **Configuration file parsing** with a customizable handler
* **No external dependencies** beyond glibc and optionally `libsystemd`

## Getting Started

Include `daemon.h` in your project — no linking or building required.

```c
#include "daemon.h"
```

## Usage

1. **Create a `daemon_config_t` structure** with your desired configuration:

   * Set log level
   * Define working directory
   * Set `umask` value
   * Provide the application logic as a callback
   * Optionally, provide a path to a config file

2. **Initialize the daemon:**

```c
initialize_daemon(&config);
```

3. **(Optional)** If using a config file:

   * Use `parse_config_file()` with a key-value handler

```c
parse_config_file(config.config_file, my_kv_handler, user_data);
```

4. **(Optional)** Register a reload handler to handle `SIGHUP`:

```c
register_config_handler(my_reload_handler);
```

5. **Run the daemon:**

```c
daemon_run(&config);
```

6. **(Optional)** For `systemd` integration, use:

```c
daemon_notify_status("STATUS=Starting up...");
```

7. **Use utility functions to control logic:**

* `daemon_should_reload()` returns `true` if a configuration reload was requested (`SIGHUP`)
* `daemon_is_running()` returns `false` after receiving `SIGTERM` — you should gracefully shut down resources

---

## Example

```c
#include "daemon.h"
#include <unistd.h>
#include <stdio.h>

// Application logic callback
void app_logic_callback(void *user_data) {
    static int counter = 0;
    log_info("App logic running, counter: %d", counter);
    
    // Simulate some work
    sleep(1);
    
    counter++;
}

int main(int argc, char *argv[]) {
    // Initialize the daemon configuration
    daemon_config_t config = {
        .log_level = LOG_LEVEL_DEBUG,      // Detailed logs
        .working_directory = "/tmp",       // Working directory
        .umask_value = 027,                // Restrictive umask
        .config_file = "/tmp/daemon.conf", // Config file path (optional)
        .run_callback = app_logic_callback,// App logic callback
        .user_data = NULL                  // Optional user data
    };

    // Initialize the daemon
    if (initialize_daemon(&config) != 0) {
        log_error("Failed to initialize daemon");
        return 1;
    }

    // Run the daemon
    log_info("Daemon is running...");
    return daemon_run(&config);
}
```

---

## Notes

* `daemon.h` does **not daemonize via fork**, to comply with new-style systemd units.
* Integration with `systemd` is automatic if `NOTIFY_SOCKET` is set.
* PID file creation is left to the user if needed (trivially addable).
