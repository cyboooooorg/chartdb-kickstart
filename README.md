# ChartDB Kickstart

This is a personnal tool to quickly start a local instance of [ChartDB](https://github.com/chartdb/chartdb) for development and testing purposes.

## Usage

The project uses [Task](https://taskfile.dev/) to manage common operations. Here are the available commands:

### Starting the Application

```bash
task            # Start in detached mode (default)
task up         # Start in detached mode
task start      # Start containers
```

### Viewing Logs

```bash
task logs       # Follow application logs (Ctrl+C to exit)
```

### Stopping the Application

```bash
task stop       # Stop containers
task down       # Stop and remove containers
```

### Cleanup

```bash
task erase      # Complete cleanup: remove containers, volumes, and images
```
