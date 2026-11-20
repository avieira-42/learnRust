- cargo new <project_name> builds a directory and also a
    git repository, UNLESS the command is used within a git
    repository

- The Cargo.toml file is what defines the directory as
    a cargo project

- cargo build compiles the project

- cargo run compiles and runs the project

- cargo check checks if the code compiles, without creating
    an executable.
    This is faster than compiling.

- cargo build --release compiles with optimizations and 
    creates the executable in target/release.
    This takes longer to compile.
    This benchmarks the project.

