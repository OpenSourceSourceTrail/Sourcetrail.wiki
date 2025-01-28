### Sourcetrail Project Roadmap

#### **1. Improve Code Quality** `wip`
   - **Objective**: Achieve zero warnings, increase code coverage to 80%, and ensure compliance with static analysis tools.
   - **Tasks**:
     - **Zero Warnings**: Refactor the codebase to eliminate compiler warnings in all supported platforms.
     - **Code Coverage**: Increase unit test coverage to 80%, focusing on core logic and high-risk areas. Use tools like gcovr for coverage reports.
     - **Static Analysis**: Ensure no issues are found with `clang-tidy`, `cppcheck`, and PVS-Studio by running them regularly in the CI pipeline. `done`
     - **GUI Tests**: Implement automated GUI tests to ensure the stability of the user interface (using tools like Squish or Qt’s testing framework).
     - **Milestones**:
       - Zero critical warnings and 60% code coverage.
       - Zero warnings, 80% code coverage, and compliance with `clang-tidy`, `cppcheck`, and PVS-Studio.

#### **2. Migrate to C++17** `done`
   - **Objective**: Upgrade the codebase to C++17 for better language features and modern code practices.
   - **Tasks**:
     - Refactor existing code to leverage C++17 features such as `std::optional`, structured bindings, and `if constexpr`.
     - Update build configurations and ensure compatibility across compilers that support C++17.
     - Test and validate performance improvements and refactorings.
     - **Milestones**:
       - Initial migration of key modules to C++17.
       - Full migration to C++17 across the entire codebase.

#### **3. Implement Three-Tier Architecture**
   - **Objective**: Enforce a clean separation of concerns by moving to a three-tier architecture: Presentation (GUI), Logic, and Data.
   - **Tasks**:
     - Refactor the codebase into layers: GUI (presentation), Business Logic (processing), and Data Storage (SQLite or another database).
     - Ensure proper communication between layers using interfaces and decoupling.
     - Write integration tests to validate data flow between layers.
     - **Milestones**:
       - Initial separation of GUI and logic.
       - ### Full three-tier architecture implementation.

#### **4. Modern CMake 3.28 Support and Conan 2 Integration**  `done`
   - **Objective**: Modernize the build system to fully support CMake 3.28 and integrate Conan 2 for dependency management.
   - **Tasks**:
     - Refactor the CMake setup to use modern CMake practices (target-based dependencies, imported targets, etc.).
     - Replace legacy manual dependency management with Conan 2.
     - Create developer documentation to onboard contributors to the new CMake and Conan system.
     - **Milestones**:
       - Transition the build system to CMake 3.28.
       - Full Conan 2 integration with third-party dependencies.

#### **5. Remove Catch2, TinyXML, and SQLite3**
   - **Objective**: Replace Catch2, TinyXML, and SQLite3 with modern alternatives to reduce dependencies and improve code maintainability.
   - **Tasks**:
     - Replace **Catch2** with another unit testing framework like GoogleTest.
     - Replace **TinyXML** with a more modern XML/JSON parsing library (e.g., nlohmann/json for JSON).
     - Replace **SQLite3** with a modern, well-supported alternative if needed or wrap it behind an abstraction layer.
     - **Milestones**:
       - Complete replacement of Catch2. `done`
       - Transition from TinyXML and SQLite3.

#### **6. Migrate to Clang 15** `done`
   - **Objective**: Migrate the project to fully utilize the features and optimizations provided by Clang 15.
   - **Tasks**:
     - Ensure full compatibility of the codebase with Clang 15.
     - Update any Clang-specific compiler flags and configurations.
     - Use Clang’s modern diagnostics and performance improvements.
     - **Milestones**:
       - Initial tests with Clang 15.
       - Full migration to Clang 15.

#### **7. Migrate to Qt 5.15** `done`
   - **Objective**: Upgrade the GUI framework from an older Qt version to Qt 5.15 to leverage modern features and long-term support.
   - **Tasks**:
     - Refactor the GUI code to ensure compatibility with Qt 5.15.
     - Update and replace any deprecated Qt 5.15 APIs.
     - Ensure performance optimizations are maintained or improved during the transition.
     - **Milestones**:
       - Initial migration and testing.
       - Full migration to Qt 5.15.

#### **8. Add Docker Image for Development (Ubuntu 20.04)** `done`
   - **Objective**: Provide a Docker image based on Ubuntu 20.04 for simplified development setup and CI consistency.
   - **Tasks**:
     - Create a Dockerfile that includes all necessary dependencies (Clang 15, Qt 5.15, CMake, Conan 2, etc.).
     - Automate the build and deployment of the Docker image using GitHub Actions.
     - Provide documentation for developers to easily use the Docker environment.
     - **Milestones**:
       - Dockerfile creation and initial testing.
       - Docker image integration in CI.

#### **9. Migrate to GitHub Actions** `wip`
   - **Objective**: Move the CI/CD pipeline to GitHub Actions for better integration, scalability, and community contributions.
   - **Tasks**:
     - Set up GitHub Actions for running unit tests, GUI tests, and static analysis (clang-tidy, cppcheck, PVS-Studio).
     - Add caching mechanisms for dependencies like Conan to speed up builds. `done`
     - Implement multi-platform testing (Windows, Linux, macOS) using matrix builds. `missing macOS only`
     - **Milestones**:
       - Initial setup and migration.
       - Full transition from the existing CI system to GitHub Actions.

#### **10. Create a Release Pipeline Using Qt Installer Framework**
   - **Objective**: Automate the release process with a pipeline that generates installers for all supported platforms.
   - **Tasks**:
     - Set up Qt Installer Framework to create platform-specific installers (Windows, Linux, macOS).
     - Automate the release pipeline using GitHub Actions.
     - Integrate versioning and changelog updates into the release process.
     - **Milestones**:
       - Initial release pipeline setup and testing.
       - Fully automated release pipeline.