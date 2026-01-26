# ☕ Java 13: The Complete Guide

Release Date: September 2019 Type: Non-LTS (Feature Release) Focus: Refining Preview features (Switch, Text Blocks) and modernizing legacy internal APIs.

## Text Blocks (Preview) 📄
JEP 355 The solution to the "Wall of Escapes" when writing multi-line strings like JSON, SQL, or HTML.

### Comparison
Pre-Java 13 (The "Concatenation" Way) You had to manually escape special characters and use + to join lines.

```java
String json = "{\n" +
              "   \"name\": \"Gemini\",\n" +
              "   \"type\": \"AI\"\n" +
              "}";
```

Java 13 (The Text Block Way) Uses triple quotes """ to preserve format and eliminate most escapes.

```java
String json = """
              {
                  "name": "Gemini",
                  "type": "AI"
              }
              """;

```

### Concept: Incidental Whitespace ✨
The compiler automatically strips indentation that is used for code formatting, keeping only the relative indentation of the text itself. It determines this by drawing a vertical line based on the position of the closing """.



2. Switch Expressions Refined (yield) 🔀
JEP 354 Refining the switch expression introduced in Java 12.

The Change
In Java 12, there was ambiguity if you needed a multi-line block inside a switch case. Java 13 introduced yield to clearly signal "return this value from the block."

Java 13 Syntax

```java
String result = switch (input) {
    case "A" -> "Simple"; // Single line (Implicit yield)
    case "B" -> {
        // Multi-line block
        System.out.println("Processing...");
        yield "Complex"; // Explicit yield
    }
};
```


##  Under the Hood: Reimplementing Legacy Sockets 🔌
JEP 353 A complete rewrite of the java.net.Socket and java.net.ServerSocket implementation.


Feature	|Pre-Java 13 (PlainSocketImpl)	| Java 13 (NioSocketImpl) | 
|-|-|-|
Origin |	Legacy JDK 1.0 (1995)	| Modern Java NIO | 
Concurrency | 	Thread Pinning: Blocks the underlying OS thread while waiting for I/O. |	Non-Blocking: Plays nicely with thread schedulers. |
Maintenance | 	Complex mix of Java & C code. Hard to debug.| 	Clean, mostly Java code. Easier to maintain. |
Future Proofing	 | Incompatible with Virtual Threads (Project Loom). | 	Foundation for Project Loom (Virtual Threads). |



## The "Coffee Shop" Mechanism (Project Loom Foundation)

This change enabled the JVM to "park" threads cheaply instead of blocking expensive OS resources.


```mermaid
sequenceDiagram
    participant VT as Virtual Thread
    participant OS as OS Thread (Barista)
    participant Net as Network (Coffee Machine)

    Note over VT, Net: Old Way (Pre-Java 13)
    VT->>OS: Request Data
    OS->>Net: Wait for Packet...
    Note right of OS: BLOCKED (Cannot do other work)
    Net-->>OS: Data Arrives
    OS-->>VT: Return Data

    Note over VT, Net: New Way (Java 13+)
    VT->>OS: Request Data
    OS->>Net: Register Interest
    OS-->>VT: "Park" (Wait here)
    Note right of OS: FREE (Takes next customer)
    Net-->>OS: Data Arrives
    OS->>VT: "Unpark" (Resume)
    VT-->>VT: Continue Processing
```


4. Under the Hood: ZGC Uncommit Memory 🗑️
JEP 351 An upgrade to the Z Garbage Collector allowing it to be a "good citizen" in cloud environments.

Comparison
Pre-Java 13

Behavior: ZGC would request memory from the OS to grow the heap but rarely (or never) gave it back.

Result: High memory footprint even when the app was idle.

Java 13

Behavior: ZGC identifies unused memory pages after a set delay and returns them to the OS.

Result: Lower cloud costs and better resource sharing.


```mermaid
xychart-beta
    title "Heap Memory Usage vs. Time (App goes Idle)"
    x-axis ["Start", "Peak Load", "Idle (1 min)", "Idle (10 mins)"]
    y-axis "Memory (GB)" 0 --> 10
    line [2, 9, 9, 9] "Pre-Java 13 (Hoarding)"
    line [2, 9, 9, 3] "Java 13 (Uncommitting)"
```

