FROM ://microsoft.com

# Install TeX Live packages (including LuaTeX, XeTeX, and extra fonts/icons)
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
    texlive-latex-recommended \
    texlive-latex-extra \
    texlive-fonts-recommended \
    texlive-fonts-extra \
    texlive-science \
    texlive-luatex \
    texlive-xetex \
    latexmk \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Set global defaults so running `latexmk` needs zero flags
RUN printf '$pdf_mode = 1;\n$postscript_mode = 0;\n$dvi_mode = 0;\n$out_dir = "build";\n' > /etc/LatexMk
