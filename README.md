# Slides

![Beta](https://img.shields.io/badge/Release%20Status-Beta-red)
![Tag](https://img.shields.io/github/v/tag/cmdlinezero/clz-slides?label=Tag)
[![License: GNU](https://img.shields.io/badge/License-GNU-blue.svg)](/LICENSE)
![Go](https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go&logoColor=white)
![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20MacOS-green)

A terminal-based slideshow that renders Markdown content directly in your terminal. 

It is designed to process steps defined in Hugo-style `shortcodes` and supports usability features like `fenced code blocks`, Mermaid diagrams, and vertical scrolling.

## Features

*   **Markdown Rendering**: Supports Headings, Paragraphs, and Lists using the `goldmark` library.
*   **Fenced Code Blocks**: Renders code with language labels and syntax-specific coloring (green borders).
*   **Mermaid Diagram Support**: Detects `mermaid` code blocks for specialized terminal display.
*   **Vertical Scrolling**: Handles long content slides using `j`/`k` or Arrow keys.
*   **Hugo Step Integration**: Parses content wrapped in `{{< step label="..." >}}` shortcodes.

## Key Shortcuts

| Key | Action |
| :--- | :--- |
| `Right` / `l` / `Down` | Next Slide[cite: 2] |
| `Left` / `h` / `Up` | Previous Slide[cite: 2] |
| `j` | Scroll Down[cite: 2, 5] |
| `k` | Scroll Up[cite: 2, 5] |
| `g` / `G` | Go to First / Last Slide[cite: 2] |
| `q` / `Esc` | Quit[cite: 2] |

## File Structure

*   **cmd/root.go**: Entry point for the Cobra CLI.
*   **cmd/serve.go**: Main application loop and `Tcell` event handling.
*   **internal/parser.go**: Logic for extracting steps from input files.
*   **internal/markdown.go**: AST-based markdown parsing using `goldmark`.
*   **internal/render.go**: The TUI rendering engine built on `tcell`.
*   **internal/controller.go**: Manages state, including slide indexing and scroll offsets.

## Usage

To run a slideshow:
```bash
go run main.go serve your-slides.md
```

## Content Format

Your Markdown file should define steps as follows:

---
{{< step label="Introduction" >}}
  # Slide One 
  This is a paragraph in my terminal slideshow.
  
  * Item 1
  * Item 2

{{< /step >}}

---
{{< step label="Code Example" >}}

  # Slide Two 
  Check out this Go code:
  
  ```go
  func main() {
      fmt.Println("Hello, Terminal!")
  }
  
  ```

{{< /step >}}


## Implementation Details

The project utilizes an **AST Walker** to ensure that nested Markdown elements are correctly captured. 

It handles content height dynamically; if a slide is too long for your terminal window, you can scroll through the content without losing the fixed header and footer.
