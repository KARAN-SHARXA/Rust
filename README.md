# 🦀 Rust December Challenge 2026

Welcome to my **31 Days of Rust Challenge!**

I started this challenge in December 2026 to learn Rust from scratch, practice coding daily, understand its concepts, and build small projects.

---

## 📅 Day 1: Introduction to Rust

### 🎯 Today's Learning Goals

- Understand Rust programming language.
- Check Rust installation.
- Create and run a Rust project.
- Learn variables and mutability.
- Understand different data types.
- Write and execute basic Rust programs.

---

## 1. Rust Installation & Version Check

First, I checked whether Rust was successfully installed on my system.

**Commands:**

```powershell
rustc --version
cargo --version
rustup --version
```

**What are these commands?**

| Command | Description |
|---|---|
| `rustc --version` | Checks Rust compiler version |
| `cargo --version` | Checks Cargo version |
| `rustup --version` | Checks Rust toolchain manager version |

---

## 2. Creating a Rust Project

I created my first Rust project using Cargo.

```powershell
cargo new day1
cd day1
code .
```

**Command Explanation:**

- `cargo new day1` creates a new Rust project.
- `cd day1` enters the project directory.
- `code .` opens the project in VS Code.

### Project Structure

```text
day1/
│
├── Cargo.toml
│
└── src/
    └── main.rs
```

- `Cargo.toml`: Contains project configuration and dependencies.
- `src/main.rs`: Main Rust source code file.

---

## 3. First Rust Program

**Code:**

```rust
fn main() {
    println!("Hello, Rust!");
    println!("Welcome to December Challenge 2026");
    println!("Day 1: Let's learn Rust!");
}
```

**Output:**

```text
Hello, Rust!
Welcome to December Challenge 2026
Day 1: Let's learn Rust!
```

### Code Explanation

- `fn` is used to define a function.
- `main()` is the entry point of a Rust program.
- `{ }` defines the function body.
- `println!()` prints output to the terminal.
- `!` indicates that `println!` is a macro.
- `;` terminates a statement.

### Running the Program

```powershell
cargo run
```

This command compiles and executes the Rust program.

---

## 4. Variables in Rust

A variable is used to store data.

In Rust, we declare variables using the `let` keyword.

**Syntax:**

```rust
let variable_name = value;
```

**Example:**

```rust
fn main() {
    let age = 21;
    let name = "Karan";

    println!("{}", age);
    println!("{}", name);
}
```

**Output:**

```text
21
Karan
```

---

## 5. Mutability in Rust

By default, Rust variables are immutable.

This means their values cannot be changed after declaration.

### Immutable Variable

```rust
fn main() {
    let age = 21;

    println!("{}", age);
}
```

Trying to change `age` after declaration will generate a compilation error.

### Mutable Variable

We use the `mut` keyword to make a variable mutable.

```rust
fn main() {
    let mut age = 21;

    age = 22;

    println!("{}", age);
}
```

**Output:**

```text
22
```

**Important:**

| Keyword | Meaning |
|---|---|
| `let` | Immutable variable |
| `let mut` | Mutable variable |

---

## 6. Data Types in Rust

Rust has two major categories of data types:

### A. Scalar Data Types

Scalar types represent a single value.

**1. Integer**

Stores whole numbers.

Examples: `10`, `20`, `-50`

| Type | Description |
|---|---|
| `i8` | 8-bit signed integer |
| `i16` | 16-bit signed integer |
| `i32` | 32-bit signed integer |
| `i64` | 64-bit signed integer |
| `u8` | 8-bit unsigned integer |
| `u32` | 32-bit unsigned integer |
| `u64` | 64-bit unsigned integer |

- `i` means signed integer (positive and negative).
- `u` means unsigned integer (zero and positive).

**2. Float**

Stores decimal numbers.

- `f32`
- `f64`

Example:

```rust
fn main() {
    let price: f32 = 99.5;
    let percentage: f64 = 85.75;

    println!("{}", price);
    println!("{}", percentage);
}
```

**3. Boolean**

Stores only two values: `true` and `false`.

```rust
fn main() {
    let is_student: bool = true;

    println!("{}", is_student);
}
```

**4. Character**

Stores a single Unicode character.

```rust
fn main() {
    let grade: char = 'A';

    println!("{}", grade);
}
```

### B. Compound Data Types

Compound types group multiple values together.

**1. Array**

Stores multiple values of the same data type.

```rust
fn main() {
    let marks = [80, 85, 90, 95];

    println!("{}", marks[0]);
}
```

Output:

```text
80
```

Array indexing starts from `0`.

**2. Tuple**

Stores multiple values of different data types.

```rust
fn main() {
    let student = ("Karan", 21, 85.5);

    println!("{}", student.0);
    println!("{}", student.1);
    println!("{}", student.2);
}
```

Output:

```text
Karan
21
85.5
```

---

## 7. String in Rust

Rust has two commonly used string types:

**String Slice (`&str`)**

```rust
let name: &str = "Karan";
```

**String (`String`)**

```rust
let city: String = String::from("Ludhiana");
```

Both store text, but they have different ownership and memory-management behavior.

---

## 8. My Day 1 Practice Code

Today I practiced variables, mutability, and different data types.

```rust
fn main() {
    let mut numbera: u8 = 5;
    let status: bool = true;
    let stringa: &str = "Hello, Rust!";

    numbera = 10;

    println!("Hello, world!");
    println!("The value of numbera is: {}", numbera);
    println!("The value of status is: {}", status);
    println!("The value of stringa is: {}", stringa);
}
```

**Output:**

```text
Hello, world!
The value of numbera is: 10
The value of status is: true
The value of stringa is: Hello, Rust!
```

### What I learned from this code:

1. `let` declares a variable.
2. `mut` allows us to modify a variable.
3. `u8` stores unsigned integer values.
4. `bool` stores true or false.
5. `&str` stores a string slice.
6. `{}` is used as a placeholder in `println!`.
7. A variable's type cannot be changed during normal reassignment.

---

## 9. Important Rust Commands Learned

| Command | Purpose |
|---|---|
| `rustc --version` | Check Rust compiler |
| `cargo --version` | Check Cargo version |
| `rustup --version` | Check Rustup version |
| `cargo new project_name` | Create new project |
| `cd project_name` | Enter project folder |
| `code .` | Open VS Code |
| `cargo run` | Compile and run project |
| `cargo check` | Check code for compilation errors |
| `cargo build` | Compile project |
| `cargo build --release` | Build optimized release version |

---

## 10. Day 1 Summary

### Concepts Covered

- Rust introduction
- Rust installation verification
- Cargo basics
- Project creation
- `main()` function
- `println!()` macro
- Variables
- Immutable and mutable variables
- Integer types
- Floating-point types
- Boolean
- Character
- String and string slice
- Arrays and tuples

### Progress Tracker

- [x] Rust installation checked
- [x] First Rust project created
- [x] First Rust program executed
- [x] Variables learned
- [x] Mutability learned
- [x] Data types learned
- [x] Practice code executed

---

## 🚀 Next: Day 2

Topics planned:

- Arithmetic Operators
- Comparison Operators
- Logical Operators
- Assignment Operators
- Practical coding exercises

---

**My December Goal:** Learn Rust every day, write clean code, solve problems, and build projects.

*One Month. One Language. 31 Days of Rust!* 🦀
