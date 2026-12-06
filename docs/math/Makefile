BASE_DIR=../..
DOC_ROOT=..

DEST_DIR=$(BASE_DIR)/dist
DEST_SUBDIR=$(DEST_DIR)/math
SRC_IMAGES_DIR=$(IMAGES_DIR)
DEST_IMAGES_DIR=$(DEST_SUBDIR)/$(IMAGES_DIR)

include $(DOC_ROOT)/asciidoc.mk

HTML_LIST=\
$(DEST_SUBDIR)/stem_latexmath_accents.html \
$(DEST_SUBDIR)/stem_latexmath_arrows.html \
$(DEST_SUBDIR)/stem_latexmath_delimiters.html \
$(DEST_SUBDIR)/stem_latexmath_demo.html \
$(DEST_SUBDIR)/stem_latexmath_differential_geometry.html \
$(DEST_SUBDIR)/stem_latexmath_font_chars.html \
$(DEST_SUBDIR)/stem_latexmath_font_symbols.html \
$(DEST_SUBDIR)/stem_latexmath_spacing.html \
$(DEST_SUBDIR)/stem_math_compare_functions.html \
$(DEST_SUBDIR)/index.html

SUB_TARGETS=

.PHONY: adoc $(SUB_TARGETS)

adoc: mkdir_and_copy $(HTML_LIST) $(SUB_TARGETS)

mkdir_and_copy:
	mkdir -p $(DEST_SUBDIR)
	test ! -d $(SRC_IMAGES_DIR) || test -d $(DEST_IMAGES_DIR) || mkdir $(DEST_IMAGES_DIR)
	test ! -d $(SRC_IMAGES_DIR) || cp $(CP_OPTS) $(SRC_IMAGES_DIR)/* $(DEST_IMAGES_DIR)/

$(DEST_SUBDIR)/%.html: %.adoc $(DOC_ROOT)/attrs.adoc header.adoc
	asciidoctor --trace $(AD_OPTS_HTML5_STEM) -o "$@" "$<"
