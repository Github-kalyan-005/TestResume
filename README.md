## How to Compile & Reuse

1. Apply the container: Open the Command Palette (Ctrl+Shift+P / Cmd+Shift+P) and run Codespaces: Rebuild Container.
2. Compile from the terminal:
	• Single build: Run latexmk main.tex (outputs build/main.pdf).
	• Auto-compile on save (watch mode): Run latexmk -pvc -view=none main.tex and leave the terminal open—it will recompile automatically every time you save your .tex file.
	• Clean build files: Run latexmk -C.
3. Reuse across repos: Push this .devcontainer/ folder to a GitHub repository and check "Template repository" in the repo settings, or push the built Docker image to GitHub Container Registry (ghcr.io) and reference "image": "ghcr.io/your-username/your-image:latest" in future devcontainer.json files for instant startup.
