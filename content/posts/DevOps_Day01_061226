+++
title = "Learnings of the Day 06/12"
date = '2026-12-06'
draft = 'false'
tags = ["git", "github", "wsl2", "cmake", "cpp", "docker", "devops"]
categories = ["DevOps_Lab_Learnings"]
+++

# Part 1: Git & GitHub Fundamentals

## 1. What does `-M` mean in `git branch -M`?

**Answer:**

`-M` is shorthand for `--move --force`.

It renames the current branch (for example, `master` → `main`) and overwrites any existing branch with that target name without stopping for confirmation.

Remember to push the new branch to update the remote repository:

```bash
git push -u origin main
```

## 2. Why did `git push` fail with `Password authentication is not supported` and then `403 Permission denied`?

**Answer:**

GitHub requires a Personal Access Token (PAT) or SSH key instead of your account password for Git over HTTPS.

When you first generated a Fine-grained PAT:

- It authenticated your GitHub login (`Cyber-Aju`).
- However, it lacked the necessary repository permissions, resulting in a `403 Permission denied` error.

Granting repository access to `aws-devops-local-lab` and setting:

- Repository access: `Only select repositories`
- Repository: `aws-devops-local-lab`
- Permissions: `Contents → Read and write`

resolved the issue.

## 3. Classic Tokens vs. Fine-Grained Tokens — Differences, Permissions & Use Cases

**Answer:**

### Fine-Grained Personal Access Tokens (Recommended Default)

- Scoped to specific repositories or a single repository.
- Support granular read/write permissions.
- Permissions include Contents, Issues, Pull Requests, Actions, Workflows, Secrets/Variables, and Administration.
- Enforce expiration dates.
- Follow the principle of least privilege.

### Classic Personal Access Tokens

- Use broad permission scopes such as `repo`.
- A scope like `repo` can grant extensive access across your public and private repositories.
- Do not split permissions into individual capabilities like Contents vs. Issues.
- Useful for legacy tools or APIs that do not support fine-grained tokens.

**Conclusion:** Prefer Fine-Grained PATs because they provide better security and more precise access control.

## 4. Key GitHub Repository Areas for Software Engineers

**Answer:**

| Feature | Purpose |
|---|---|
| Issues | Track bugs, tasks, and feature requests before or during development. |
| Pull Requests (PRs) | Propose merging a feature/fix branch into `main` with line-by-line code review and automated status checks. |
| Workflows (GitHub Actions) | Automate tests, builds, and deployments using YAML pipelines. |
| Secrets | Store encrypted credentials such as API keys and cloud tokens. |
| Variables | Store non-sensitive configuration such as `AWS_REGION` and environment names. |
| Administration | Manage repository settings, collaborator permissions, and branch protection rules. |

### GitHub Actions

Workflow files are stored inside:

```text
.github/
└── workflows/
    ├── build.yml
    └── deploy.yml
```

They can execute automatically on events such as:

- `push`
- `pull_request`
- Scheduled events
- Manual workflow dispatch

### Branch Protection

Branch protection rules help enforce development standards, such as:

- Requiring Pull Request reviews.
- Requiring automated checks to pass.
- Preventing direct pushes to `main`.

## 5. What are GitHub Gists and how can you use them effectively?

**Answer:**

A GitHub Gist (`gist.github.com`) is a lightweight Git repository designed for sharing individual code snippets, scripts, logs, and reference notes.

Unlike regular repositories, Gists are designed for small collections of files rather than full project structures.

### Important Characteristics

- Support Git version history.
- Can contain multiple files.
- Do not provide the full repository workflow of Issues, Pull Requests, or GitHub Actions.
- Can be public or secret (unlisted).

**Security rule:** Secret Gists are not private. Anyone with the link can view them. Never store tokens, passwords, or `.env` secrets in Gists.

### Practical Use Cases

- Store reusable command cheat sheets (`docker-commands.md`).
- Share clean error logs when troubleshooting.
- Maintain reusable scripts.
- Fetch raw setup scripts using `curl`.
- Create Gists directly from WSL2 using GitHub CLI:

```bash
gh gist create docker-commands.md
```

---

# Part 2: WSL2 Environment & CMake Build System

## 6. How to fix a forgotten WSL2 sudo password & can C++ tools run inside Docker?

**Answer:**

### Reset a forgotten WSL2 password

Open Windows PowerShell and execute:

```powershell
wsl -d Ubuntu -u root -- passwd aju_bytes
```

This starts Ubuntu as the root user and allows you to reset the password for `aju_bytes`.

### Can C++ tools run inside Docker?

Yes!

Installing `g++`, `cmake`, and `cpp-httplib` inside a Dockerfile makes your build environment reproducible across:

- Different development machines.
- CI/CD pipelines.
- Production build environments.

You can keep Git on your host WSL2 environment while using Docker as an isolated C++ build environment.

## 7. What is CMake? Purpose, Advantages, Disadvantages & Alternatives

**Answer:**

CMake is a **meta-build system**.

Instead of manually writing platform-specific Makefiles or Visual Studio project files, you describe your project, targets, and dependencies inside `CMakeLists.txt`.

CMake then generates native build files for your operating system and compiler.

### How CMake works

```text
       Source Code
            |
            v
     CMakeLists.txt
            |
            v
      CMake Configure
            |
            v
      Build Generator
            |
      +-----+------+
      |            |
      v            v
    Makefile     Ninja
      |            |
      +------+-----+
             |
             v
       C++ Compiler
             |
             v
       Executable
```

### Advantages

1. Cross-platform portability.
2. Supports different compilers and operating systems.
3. Clean out-of-source builds using a separate `build/` directory.
4. Target-based dependency management.
5. Supports dependency management through `FetchContent`.
6. Widely adopted by C++ projects and IDEs.

### Disadvantages

1. Verbose DSL syntax.
2. Confusion between legacy and modern CMake commands.
3. Host-dependent configuration can make builds less reproducible compared with hermetic build systems.

### Alternatives

| Tool | Purpose |
|---|---|
| Bazel | Large multi-language monorepos, hermetic builds, and remote caching. |
| Meson | Modern syntax and fast C/C++ builds. |
| Ninja | Fast, low-level build backend often used with CMake or Meson. |
| GNU Make | Traditional build automation tool. |

**Important:** Ninja is primarily a build backend, whereas CMake is a meta-build system. They are not direct equivalents.

## 8. Important CMake Commands, Debugging Value & Why `-j1` vs. `-j2`

**Answer:**

### Configure the project

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

- `-S .` → Source directory.
- `-B build` → Build directory.
- `CMAKE_BUILD_TYPE=Release` → Optimized build configuration.

For debugging:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
```

Debug builds generally include debugging symbols and disable some optimizations.

### Build the project

```bash
cmake --build build -j2
```

- `--build build` → Builds the configured project.
- `-j2` → Runs two build jobs in parallel.

### Enable verbose output

```bash
cmake --build build --verbose
```

This displays the underlying compiler commands and flags.

### Why is this useful for debugging?

- Control Debug vs. Release compiler settings.
- Inspect compiler flags.
- Enable warnings such as `-Wall`, `-Wextra`, and `-Wpedantic`.
- Preserve debugging symbols.
- Identify compilation errors more easily.

### Difference between `-j1` and `-j2`

| Command | Meaning |
|---|---|
| `-j1` | Runs one build job at a time (serial execution). |
| `-j2` | Runs up to two build jobs in parallel. |

**When to use:**

- `-j1`: Useful when RAM is limited or you want simpler sequential build output.
- `-j2`: Provides better compilation speed while keeping resource usage relatively moderate.

---

# Part 3: C++ Networking & Language Concepts

## 9. Why `const char*` with `std::getenv(...)` instead of `std::string`, and what does `char*` mean?

**Answer:**

### What is `char*`?

`char*` is a pointer that stores the memory address of a C-style character array.

A C-style string is a sequence of characters terminated by a null character (`'\0'`).

Example:

```cpp
char name[] = "Ajmal";
char* ptr = name;
```

Here, `ptr` stores the address of the first character in `name`.

### What is `const char*`?

`const char*` means a pointer to characters that should not be modified through that pointer.

```cpp
const char* name = "Ajmal";
```

You can read the characters, but you cannot modify them through `name`.

### Why use `std::getenv()`?

`std::getenv()` retrieves an environment variable.

Example:

```cpp
#include <cstdlib>
#include <iostream>
#include <string>

int main() {
    const char* port_env = std::getenv("APP_PORT");

    std::string port = port_env ? port_env : "8080";

    std::cout << "Port: " << port << std::endl;

    return 0;
}
```

**Important:** `std::getenv()` returns `nullptr` if the environment variable does not exist.

Passing `nullptr` directly into a `std::string` constructor is invalid and can cause undefined behavior.

Therefore, check for `nullptr` before constructing the string.

## 10. How to pass `APP_SERVER_NAME` via Dockerfile ENV and `docker run -e`

**Answer:**

### Dockerfile

```dockerfile
ENV APP_SERVER_NAME=app-server
```

This sets the default environment variable inside the image.

### Runtime override

```bash
docker run -e APP_SERVER_NAME=app-server-1 devops-cpp-app:1.0
```

The runtime value overrides the default Dockerfile value.

### Why is this useful?

You can run multiple containers using the same image but give each container a different identity.

Example:

```bash
docker run -d \
  --name app-server-1 \
  -e APP_SERVER_NAME=app-server-1 \
  -p 8081:8080 \
  devops-cpp-app:1.0
```

```bash
docker run -d \
  --name app-server-2 \
  -e APP_SERVER_NAME=app-server-2 \
  -p 8082:8080 \
  devops-cpp-app:1.0
```

Both containers use the same image but have different environment variables and host ports.

## 11. What does `std::stoi` mean and why is it important?

**Answer:**

`std::stoi` means **String to Integer**.

It converts numeric text into an integer.

Example:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string port_str = "8080";

    int port = std::stoi(port_str);

    std::cout << port << std::endl;

    return 0;
}
```

Output:

```text
8080
```

### Why is it important?

Environment variables are retrieved as strings.

However, networking operations often require numeric values, such as:

- Server ports.
- Connection timeouts.
- Retry counts.
- Configuration limits.

### Error handling

`std::stoi()` can throw exceptions:

- `std::invalid_argument` → Input does not contain a valid integer.
- `std::out_of_range` → Converted value is outside the range of `int`.

Example:

```cpp
try {
    int port = std::stoi(port_str);
}
catch (const std::invalid_argument& e) {
    std::cerr << "Invalid port value\n";
}
catch (const std::out_of_range& e) {
    std::cerr << "Port value out of range\n";
}
```

For external configuration, always validate the resulting port range as well.

## 12. What does `std::cerr` mean?

**Answer:**

`std::cerr` means **Character Error**.

It is an output stream used for error messages and diagnostic information.

Example:

```cpp
#include <iostream>

int main() {
    std::cout << "Application started\n";

    std::cerr << "Error: Invalid configuration\n";

    return 0;
}
```

### Difference between `std::cout` and `std::cerr`

| Feature | `std::cout` | `std::cerr` |
|---|---|---|
| Purpose | Normal output | Error messages |
| Stream | stdout | stderr |
| Buffering | Usually buffered | Unbuffered by default |
| Use case | Application output | Diagnostics and errors |

**Why is this useful?**

Separating normal application output from error messages makes logging and troubleshooting easier.

For example, you can redirect them separately:

```bash
./devops_app > output.log 2> error.log
```

## 13. Why bind the server to `0.0.0.0` instead of `127.0.0.1`?

**Answer:**

This is an important networking concept when running applications inside Docker.

### `127.0.0.1` — Localhost

- Refers to the loopback interface.
- Accepts connections only from within the same network namespace.
- Other containers and the Docker host cannot directly reach a service listening only on this address through normal port publishing.

### `0.0.0.0` — All IPv4 interfaces

- Tells the application to listen on all available IPv4 network interfaces.
- Allows Docker port publishing and reverse proxies such as Nginx to reach the application.

Example:

```cpp
server.listen("0.0.0.0", 8080);
```

Docker command:

```bash
docker run -p 8081:8080 devops-cpp-app:1.0
```

### How the connection works

```text
      Browser
         |
         v
  localhost:8081
         |
         v
   Docker Port Mapping
         |
         v
  Container Port 8080
         |
         v
  Application Listening
       on 0.0.0.0
```

**Remember:**

`127.0.0.1` means localhost inside the container, while `0.0.0.0` allows the application to accept connections through its container network interfaces.

---

# Part 4: Docker Architecture, Multi-Stage Builds & Commands

## 14. Dockerfile, `FROM debian:bookworm-slim`, Multi-Stage Builds & `USER 10001:10001`

**Answer:**

### What is a Dockerfile?

A Dockerfile is a text file containing instructions for building a Docker image.

It defines:

- Base image.
- Required packages.
- Application source code.
- Build instructions.
- Environment variables.
- Default startup command.
- Runtime user.

### What is `FROM debian:bookworm-slim`?

```dockerfile
FROM debian:bookworm-slim
```

It uses Debian 12 (Bookworm) Slim as the base image.

The Slim variant excludes many unnecessary packages and files, helping reduce image size.

Benefits:

- Smaller image.
- Reduced attack surface.
- Fewer unnecessary dependencies.

### What are Multi-Stage Builds?

Multi-stage builds allow us to use multiple stages in one Dockerfile.

For example:

**Stage 1: Builder**

- Install `build-essential`.
- Install CMake.
- Install Git.
- Compile the C++ application.
- Generate the executable.

**Stage 2: Runtime**

- Start with a minimal Debian image.
- Copy only the compiled executable.
- Run the application without carrying the build tools into the final image.

### Multi-Stage Build Architecture

```text
       Dockerfile
            |
            v
    +------------------+
    | Builder Stage    |
    |                  |
    | CMake            |
    | g++              |
    | Git              |
    | Source Code      |
    +------------------+
            |
            v
      Compile C++
            |
            v
      devops_app
            |
            v
    +------------------+
    | Runtime Stage    |
    |                  |
    | Debian Slim      |
    | Application      |
    | Runtime Libraries|
    +------------------+
            |
            v
       Final Image
```

Example:

```dockerfile
# Stage 1: Builder
FROM debian:bookworm AS builder

RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY . .

RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

RUN cmake --build build -j2


# Stage 2: Runtime
FROM debian:bookworm-slim

WORKDIR /app

COPY --from=builder /app/build/devops_app /app/devops_app

USER 10001:10001

EXPOSE 8080

CMD ["/app/devops_app"]
```

### What does `USER 10001:10001` mean?

```dockerfile
USER 10001:10001
```

It instructs Docker to run the application as:

- UID `10001` → User ID.
- GID `10001` → Group ID.

By default, many containers run as root (UID 0).

Running as a non-root user improves security by limiting the privileges available to the application.

**Important:** Ensure the application has permission to access its required files and directories.

## 15. Breakdown of `docker run` Flags & Essential Docker Commands

**Answer:**

Consider this command:

```bash
docker run -d \
  --name app-server-1 \
  -e APP_SERVER_NAME=app-server-1 \
  -p 8081:8080 \
  devops-cpp-app:1.0
```

### Breakdown of Docker Flags

| Flag / Argument | Meaning |
|---|---|
| `docker run` | Creates and starts a container. |
| `-d` | Runs the container in detached mode (background). |
| `--name` | Assigns a readable container name. |
| `-e` | Injects an environment variable. |
| `-p 8081:8080` | Maps host port 8081 to container port 8080. |
| `devops-cpp-app:1.0` | Specifies the image name and tag. |

### Understanding Port Mapping

```text
      HOST MACHINE
      Port 8081
          |
          v
    +-------------+
    |    Docker   |
    | Port Mapping|
    +-------------+
          |
          v
      CONTAINER
      Port 8080
          |
          v
     C++ Application
```

When you access:

```text
http://localhost:8081
```

Docker forwards the connection to port `8080` inside the container.

### How Docker Works Internally

Docker uses several Linux kernel features:

**1. Namespaces — Isolation**

Namespaces isolate container resources, including:

- Process IDs.
- Network interfaces.
- Mount points.
- Hostnames.
- Inter-process communication.

**2. cgroups — Resource Management**

Control Groups manage and limit container resource consumption, including:

- CPU.
- Memory.
- I/O.

**3. Layered Image Filesystem**

Docker images are built from multiple filesystem layers.

Each Dockerfile instruction that creates filesystem changes can contribute a layer to the resulting image.

Layers are reused and cached where possible, reducing unnecessary downloads and rebuilds.

**4. Containers**

A container is a running instance of an image with its own writable container layer and isolated runtime environment.

Containers share the host Linux kernel instead of booting separate guest operating systems.

### Essential Docker Commands

| Command | Purpose |
|---|---|
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers, including stopped ones. |
| `docker images` | List downloaded/built images. |
| `docker pull nginx` | Download an image from a registry. |
| `docker build -t app:1.0 .` | Build an image from a Dockerfile. |
| `docker run` | Create and start a container. |
| `docker logs -f <name>` | Follow container logs. |
| `docker exec -it <name> sh` | Open an interactive shell inside a container. |
| `docker inspect <name>` | Display detailed container information. |
| `docker stop <name>` | Stop a running container. |
| `docker start <name>` | Start an existing stopped container. |
| `docker rm <name>` | Remove a stopped container. |
| `docker rmi <image>` | Remove an image. |
| `docker network create <name>` | Create a Docker network. |

### Important Docker Concepts to Remember

| Concept | Purpose |
|---|---|
| Image | Read-only template used to create containers. |
| Container | Running or stopped instance of an image. |
| Registry | Stores and distributes Docker images (e.g., Docker Hub). |
| Network | Enables communication between containers and external systems. |
| Volume | Provides persistent storage that survives container removal. |
| Dockerfile | Instructions used to build an image. |
| Docker Engine | Builds and manages images, containers, networks, and volumes. |

**Image vs. Container:**

An image is like a blueprint, whereas a container is an instance created from that blueprint.

For example, one image can be used to create multiple containers with different names, ports, and environment variables.

--- 

# Key Takeaways

Today's learning covered four major areas:

1. **Git & GitHub:** Branch management, PAT authentication, repository permissions, Pull Requests, GitHub Actions, and Gists.
2. **WSL2 & CMake:** Linux development environment, CMake configuration, build systems, and compiler debugging.
3. **C++ Networking:** Environment variables, pointers, string conversion, error handling, and server binding.
4. **Docker:** Dockerfiles, multi-stage builds, non-root containers, port mapping, namespaces, cgroups, and essential commands.

**Next learning focus:** Docker Images vs. Containers in depth, Docker Networks, Docker Volumes, and how multiple C++ application containers communicate through Nginx.
