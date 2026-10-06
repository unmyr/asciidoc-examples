BASE_DIR=..
DOC_ROOT=.

DEST_DIR=$(BASE_DIR)/dist
SRC_IMAGES_DIR=$(IMAGES_DIR)
DEST_IMAGES_DIR=$(DEST_DIR)/$(IMAGES_DIR)

include $(DOC_ROOT)/asciidoc.mk

HTML_LIST=\
mkdir_and_copy \
$(DEST_DIR)/asciidoc_block_admonition.html \
$(DEST_DIR)/asciidoc_blocks.html \
$(DEST_DIR)/asciidoc_conditionals.html \
$(DEST_DIR)/asciidoc_fonts.html \
$(DEST_DIR)/asciidoc_icons.html \
$(DEST_DIR)/asciidoc_images.html \
$(DEST_DIR)/asciidoc_listing.html \
$(DEST_DIR)/asciidoc_tables.html \
$(DEST_DIR)/asciidoc_text_formatting.html \
$(DEST_DIR)/diagram-graphviz.html \
$(DEST_DIR)/install_asciidoctor.html \
$(DEST_DIR)/syntax_highlighting.html \
$(DEST_DIR)/unicode_font_arrows.html \
$(DEST_DIR)/unicode_font_fraktur_symbols.html \
$(DEST_DIR)/unicode_font_greek_letters.html \
$(DEST_DIR)/unicode_font_rsfs.html \
$(DEST_DIR)/index.html

SUB_TARGETS=\
math \
plantuml

.PHONY: adoc mkdir_and_copy $(SUB_TARGETS)

adoc: $(HTML_LIST) $(SUB_TARGETS)

mkdir_and_copy:
	mkdir -p $(DEST_DIR)
	-test -d $(DEST_IMAGES_DIR) || mkdir -p $(DEST_IMAGES_DIR)
	-test ! -d $(SRC_IMAGES_DIR) || cp $(CP_OPTS) $(SRC_IMAGES_DIR)/* $(DEST_IMAGES_DIR)/

$(DEST_DIR)/%.html: %.adoc header.adoc
	asciidoctor --trace $(AD_OPTS_HTML5_ROUGE) -o "$@" "$<"

math:
	(cd $@ && make adoc)

plantuml:
	(cd $@ && make adoc)
