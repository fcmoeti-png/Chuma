# GeoVision — Development Log

## Project Overview

GeoVision is a Java-based road navigation application that aims to process aerial or satellite images, identify road networks, represent those networks as graphs, and calculate shortest paths between selected locations.

The project is being developed using Java 21, JavaFX 21 and Maven.

The main objective is to build an application that can:

1. Load an aerial or satellite image.
2. Identify and extract roads from the image.
3. Represent the road network using graph data structures.
4. Allow users to select starting and destination points.
5. Calculate the shortest path using a graph-search algorithm such as A*.
6. Display the calculated route on the original image.

The project is being developed incrementally, with an emphasis on understanding the reasoning behind implementation decisions and learning transferable software development skills.

---

## Development Progress

### 1. Project Setup and Environment

**Status: Completed**

Technologies and tools selected:

- Java 21
- JavaFX 21
- Maven
- Eclipse IDE
- Git and GitHub

Work completed:

- Created the Maven project.
- Configured JavaFX dependencies in `pom.xml`.
- Configured the JavaFX Maven plugin.
- Created the main application class, `App.java`.
- Established the Java package `za.co.geovision`.
- Successfully compiled and launched the initial JavaFX application.

**Technical concepts learned:**

- Java project structure.
- Maven and dependency management.
- Maven coordinates and plugins.
- JavaFX application lifecycle.
- The relationship between `Application`, `Stage` and `Scene`.

### 2. JavaFX GUI Development

**Status: Initial interface completed**

Developed the first GeoVision interface using JavaFX layouts and controls.

The interface contains:

- A header displaying the application name.
- A left control panel.
- A central map display area.
- A right-hand route information panel.
- A bottom status bar.

Controls added:

- Load Image
- Process Image
- Select Start
- Select Destination
- Find Shortest Route
- Reset

Basic button event handlers were added to demonstrate event-driven programming.

**Technical concepts learned:**

- `BorderPane`, `VBox`, `HBox` and `StackPane`.
- JavaFX controls such as `Button`, `Label` and `Separator`.
- Spacing, padding and alignment.
- Event handling using `setOnAction()`.
- The JavaFX scene graph.
- Adding and replacing child nodes in layouts.
- Layering visual elements using `StackPane`.

### 3. File Handling and Image Selection

**Status: Initial implementation completed; further validation and improvements planned**

Introduced Java file handling and connected the Load Image button to a JavaFX file selection dialog.

Implemented and studied:

- Selecting files using `FileChooser`.
- Filtering common image extensions such as PNG and JPEG.
- Representing file locations using `File`.
- Converting file locations to URIs.
- Loading image data using JavaFX `Image`.
- Displaying images using `ImageView`.
- Preserving image proportions.
- Binding image dimensions to the map area's dimensions.
- Replacing the placeholder label with a selected image.
- Handling cancellation when the user does not select a file.
- Checking image-loading errors using `Image.isError()`.

**Important distinction learned:**

`File` represents a file's location and provides information about it. It does not automatically load the file's contents.

JavaFX `Image` loads the image data, while `ImageView` displays that image in the interface.

### 4. General File Handling

**Status: Learning exercises introduced**

Created a separate practice class, `FilePractice.java`, to explore file operations without mixing the exercises into the main application class.

Topics covered:

- Absolute and relative file paths.
- The `File` and `Path` classes.
- The `Files` utility class.
- Reading text using `Files.readString()`.
- Writing text using `Files.writeString()`.
- Appending information to existing files.
- Creating directories using `Files.createDirectories()`.
- Reading files line by line using `BufferedReader`.
- File streams and the distinction between bytes and characters.
- Exception handling using `try-catch`.
- Automatic resource management using try-with-resources.
- Understanding the program's working directory.

A practice file was used to store and retrieve sample route information.

### 5. CSV and JSON

**Status: Currently learning**

Introduced CSV and JSON as formats for storing structured information.

CSV topics introduced:

- Rows, columns and header rows.
- Reading CSV files using `Files.readAllLines()`.
- Separating values using `String.split()`.
- Converting text values into numeric types.
- Writing CSV data from Java.
- Limitations of simple CSV parsing.

JSON topics introduced:

- Objects, arrays and key-value pairs.
- Representing nested data.
- The difference between CSV and JSON.
- Jackson as a Java JSON-processing library.
- Serialization and deserialization.
- Using `ObjectMapper` to read and write JSON.

**Planned practical exercises:**

- Read road-network nodes from a CSV file.
- Read road connections and distances from another CSV file.
- Convert CSV values into appropriate Java data types.
- Generate a JSON file containing GeoVision project information.
- Read saved project information back into Java.

These exercises will prepare us to work with the graph representation of the road network.

---

## Development Principles

The project follows these principles:

1. Understand the problem before implementing a solution.
2. Separate responsibilities into appropriate classes.
3. Write code incrementally and test each feature.
4. Understand the purpose of classes, methods and data structures rather than relying on copied code.
5. Handle errors and unexpected user input.
6. Document technical decisions and important lessons.
7. Keep the application maintainable as its functionality grows.

## Next Development Tasks

1. Complete the CSV reading and writing exercises.
2. Complete the JSON exercises using Jackson.
3. Improve image validation and loading.
4. Display useful image metadata, including dimensions and file information.
5. Begin the road-image processing stage.
6. Investigate suitable approaches for generating a road mask.
7. Develop the graph representation of the extracted road network.

---

## Learning Objective

GeoVision is both a software development project and a practical learning exercise. The aim is to develop a working application while gaining a deeper understanding of Java, software architecture, data structures, algorithms, file handling, image processing and problem-solving.
