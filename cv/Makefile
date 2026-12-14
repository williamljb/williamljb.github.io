# Build the CV and publish it to the site root (the website links to /CV_Junbang_Liang.pdf).
# Needs one of: tectonic (brew install tectonic) or a TeX Live install with latexmk.
ENGINE ?= $(shell command -v tectonic >/dev/null 2>&1 && echo tectonic || echo latexmk)

../CV_Junbang_Liang.pdf: CV_Junbang_Liang.tex
ifeq ($(ENGINE),tectonic)
	tectonic CV_Junbang_Liang.tex
else
	latexmk -pdf -interaction=nonstopmode CV_Junbang_Liang.tex
endif
	cp CV_Junbang_Liang.pdf ../CV_Junbang_Liang.pdf

.PHONY: clean
clean:
	rm -f *.aux *.log *.out *.fls *.fdb_latexmk *.synctex.gz *.xdv CV_Junbang_Liang.pdf
