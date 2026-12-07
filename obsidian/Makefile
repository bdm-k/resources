all: my-snippet.css hotkeys.json apply

my-snippet.css: appearance.scss assets.scss
	sass --no-source-map $< $@

hotkeys.json: gen-hotkeys.sh hotkeys.template.json
	. ./$<

apply:
	cp hotkeys.json ~/notes/.obsidian/
	cp my-snippet.css ~/notes/.obsidian/snippets/
	cp latex-suite-snippets.js ~/notes/snippets.js

clean:
	rm my-snippet.css hotkeys.json

.PHONY: all apply clean
