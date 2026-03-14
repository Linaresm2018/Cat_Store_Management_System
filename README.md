# Cat Shelter Management System (C)

A command-line program written in C that simulates the management of a cat shelter.  
The system tracks cat breeds, kennel locations, and individual cats, while allowing the user to interact with the shelter through a set of queries.

This project demonstrates core **C programming concepts** including dynamic memory management, structures, pointers, and array manipulation.

---

## Features

### Breed Dictionary
The program stores a dynamically allocated list of cat breeds accepted by the shelter.  
Each cat references the breed stored in this dictionary.

### Kennel Locations
Each kennel contains:

- a location name
- a maximum capacity
- breed-specific capacity constraints
- a dynamic list of cats

### Cat Records
Each cat stores:

- Name
- Age
- Weight
- Breed
- Adoption status

Possible adoption statuses:

- ADOPTED
- PENDING
- AVAILABLE

### Dynamic Memory Management
All data structures are allocated dynamically using:

- `malloc`
- `realloc`
- `free`

Memory is properly freed when cats are adopted or when the program terminates.

---

## Supported Queries

The user interacts with the shelter using three queries.

### Query 1 — Display Cats by Breed

Displays all cats of a given breed.

Output includes:

- name
- weight
- age
- kennel location
- adoption status

If no cats of that breed exist, the program reports it.

---

### Query 2 — Update Cat Status

Updates the adoption status of a specific cat.

If the cat becomes **ADOPTED**:

- the cat is removed from the kennel
- the cat’s memory is freed from the system

---

### Query 3 — Move a Cat Between Kennels

Attempts to move a cat to another kennel location.

The move is allowed only if:

- the kennel has not reached its maximum capacity
- the breed-specific capacity constraint is not exceeded

The program reports whether the move was successful.

---

## Data Structures

The system is built using three main structures.

### Cat
Stores information about an individual cat.

```
name
age
weight
breed
status
```

### Kennel
Represents a shelter location containing multiple cats.

```
location
occupancy
cats[]
maxCapacity
```

### CatStore
Represents the entire shelter system.

```
breed capacity constraints
list of kennels
```

---

## Concepts Demonstrated

This project demonstrates several important programming concepts:

- Structures (`struct`)
- Pointers
- Dynamic memory allocation
- Manual memory management
- Array manipulation
- Modular program design
- Input parsing from the command line

---

## Compilation

Compile the program using GCC:

```bash
gcc main.c -o catshelter
```

---

## Running the Program

Run the program from the terminal:

```bash
./catshelter
```

The program will prompt the user to enter:

1. Number of accepted cat breeds
2. Breed names
3. Number of kennel locations
4. Breed capacity constraints
5. Cat information for each kennel
6. Queries to interact with the shelter

---

## Repository Structure

Example project structure:

```
.
├── main.c
├── README.md
```

---

## Author

Mauricio Linares  
COP 3502C — Programming Assignment 1  
University of Central Florida
