pandoc -s --toc --number-sections ../docs/src/1_introduction.md ../docs/src/2_eos_reading.md ../docs/src/2_eosI.md ../docs/src/3_eosII.md ../docs/src/4_radiative.md ../docs/src/5_convection.md ../docs/src/6_nucleo.md ../docs/src/8_numerical.md ../docs/src/9_homology.md -o output.tex

\usepackage[margin=0.6in, includefoot]{geometry}

pdflatex -shell-escape output.tex
