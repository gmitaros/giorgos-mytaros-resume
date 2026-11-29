# Giorgos Mytaros — Resume

Giorgos Mytaros is an Engineering Manager and Senior Software Engineer based in Athens, Greece. His experience spans Java backend engineering, distributed systems, event-driven integrations, and AI-assisted software engineering with agents and MCP.

[View the one-page A4 resume](Giorgos_Mytaros_Resume.pdf).

## Build the PDF

Compile the LaTeX source with Tectonic and rename the output to match the tracked PDF.

```sh
tectonic main.tex
mv main.pdf Giorgos_Mytaros_Resume.pdf
```

With a TeX Live installation that includes the packages in `main.tex`, you can also build with pdfLaTeX.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -jobname=Giorgos_Mytaros_Resume main.tex
```
