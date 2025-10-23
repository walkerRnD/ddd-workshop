# DDD Workshop

A comprehensive workshop demonstrating the progression from structured programming to Object-Oriented Programming (OOP), focusing on Domain-Driven Design principles and clean code practices.

## Overview

This repository contains a series of exercises that illustrate the transformation of procedural code into well-structured, object-oriented code following OOP best practices and SOLID principles.

## Project Structure

```
ddd-workshop/
└── 10.object_oriented_programming/
    ├── excercise01/    # Basic function with gender-based titles
    ├── excercise02/    # Added age-based logic
    ├── excercise03/    # Added HTML/CSS styling
    ├── excercise04/    # Added school type by age
    ├── excercise05/    # (Documentation with screenshots)
    ├── excercise06/    # OOP refactor: Basic Person class
    ├── excercise07/    # OOP refactor: Person with age
    ├── excercise08/    # OOP refactor: Person with styling
    └── excercise09/    # OOP refactor: Person with school service
```

## Learning Path

### Phase 1: Structured Programming (Exercises 01-04)

Progressive feature additions using procedural programming:

1. **Exercise 01**: Basic gender-based title function
   - Input: `(name, gender) => string`
   - Returns: "Mr. <name>" or "Ms. <name>"

2. **Exercise 02**: Age-dependent titles
   - Added age parameter
   - Returns: "(boy) <name>" or "(girl) <name>" for age < 20

3. **Exercise 03**: HTML styling support
   - Added HTML output with CSS classes
   - Example: `<span class='male'>Mr. Walker</span>`

4. **Exercise 04**: School type classification
   - Age-based school categorization:
     - 6-11: Elementary School
     - 12-14: Junior High School
     - 15-17: High School
     - 18+: University

### Phase 2: Object-Oriented Refactoring (Exercises 06-09)

Refactoring the procedural code into OOP following best practices:

#### Key OOP Principles Applied:

- **Magic Numbers Elimination**: Replaced with enumerations
- **Single Responsibility**: Separated validation logic
- **Encapsulation**: Data and behavior grouped in Person class
- **Separation of Concerns**: Service layer for business logic

#### Exercise 06: Basic OOP Structure
```javascript
const man = new Person('Walker', Gender.MALE);
console.log(man.getLable()); // "Mr. Walker"
```

**Features:**
- Person class with constructor
- Gender enumeration
- Separate validation module
- Title computation via getter

#### Exercise 07: Age Integration
```javascript
const person = new Person('Walker', Gender.MALE, 18);
console.log(person.getLable()); // Age-appropriate title
```

**Features:**
- Child/Adult title enumerations
- Age-based title selection
- Extended validation

#### Exercise 08: Presentation Layer
```javascript
console.log(person.getHtmlLable()); // HTML formatted output
```

**Features:**
- HTML/CSS styling support
- Multiple presentation formats
- Person style enumeration

#### Exercise 09: Service Layer
```javascript
person.showSchool = true;
console.log(person.getLable()); // Includes school type
```

**Features:**
- School type service
- Configurable display options
- Business logic separation

## Architecture Patterns

### Directory Organization
```
excercise0X/
├── enum/                    # Enumerations for constants
│   ├── gender.enum.js
│   ├── adult-title.enum.js
│   └── child-title.enum.js
├── validation/              # Validation logic
│   └── person.validation.js
├── service/                 # Business logic services
│   └── get-school-by-age.service.js
├── person.model.js          # Domain model
├── main.js                  # Application entry point
└── readMe.md               # Exercise instructions
```

### Key Design Patterns

1. **Enum Pattern**: Type-safe constants using objects
2. **Validation Pattern**: Centralized input validation
3. **Service Pattern**: Separated business logic
4. **Model Pattern**: Domain entities with behavior

## Running the Exercises

```bash
# Navigate to any exercise
cd 10.object_oriented_programming/excercise01

# Run the exercise
node main.js
```

## Key Takeaways

### Before (Structured)
- Magic numbers scattered throughout code
- Mixed concerns (validation + logic + presentation)
- Hard to test and maintain
- Procedural function calls

### After (OOP)
- Named constants via enumerations
- Separated concerns by responsibility
- Testable, maintainable modules
- Object-oriented design with encapsulation

## Technologies

- **Language**: JavaScript (Node.js)
- **Style**: ES6+ with CommonJS modules
- **Mode**: Strict mode (`'use strict'`)

## Learning Objectives

1. ✅ Understand the limitations of procedural programming
2. ✅ Learn to identify code smells (magic numbers, mixed concerns)
3. ✅ Apply OOP principles (encapsulation, SRP, DRY)
4. ✅ Organize code by responsibility
5. ✅ Create maintainable and testable code
6. ✅ Implement clean architecture patterns

## Contributing

This is an educational workshop. Feel free to:
- Add new exercises
- Improve documentation
- Add tests
- Suggest refactoring improvements

## License

Educational use only.

---

*Workshop focus: Transitioning from structured to object-oriented programming with emphasis on clean code and domain-driven design principles.*
