# Contributing

We welcome contributions to help improve this application! Whether you're fixing a bug, adding a new feature, or improving the documentation, your help is appreciated.

## How to Contribute

1.  **Fork** the repository.
2.  Create a new branch for your feature or bugfix:
    `git checkout -b feature/my-new-feature`
3.  Make your changes and **commit** them with clear messages.
4.  **Push** your branch to your fork:
    `git push origin feature/my-new-feature`
5.  Open a **Pull Request** from your branch to the `main` branch of this repository.
6.  Describe your changes clearly in the Pull Request.

## Building from Source

To build the project locally, you will need to set up the development environment.

### Prerequisites

* [Git](https://git-scm.com/)
* [C++ Compiler](https://visualstudio.microsoft.com/vs/features/cplusplus/) (e.g., MSVC on Windows, GCC/Clang on Linux)
* [Qt Framework (Version 6.x or newer)](https://www.qt.io/download)
    * Make sure to install the `Qt 6` core libraries and `Qt Creator`.
* [CMake](https://cmake.org/download/)

### Build Steps (using Qt Creator)

1.  Clone the repository:
    `git clone https://github.com/JuneMinazuki/auto-penyata.git`
2.  Open **Qt Creator**.
3.  Go to `File > Open File or Project...`
4.  Select the `CMakeLists.txt` file from the cloned repository.
5.  Configure the project (select the appropriate Qt Kit).
6.  Click the **"Build"** (hammer) icon, then the **"Run"** (green play) icon.

### Build Steps (Command Line)

```bash
# Clone the repo
git clone https://github.com/JuneMinazuki/auto-penyata.git
cd auto-penyata

# Create a build directory
mkdir build
cd build

# Run cmake
cmake ..

# Run make (or nmake/jom on Windows)
make