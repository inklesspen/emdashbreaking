# emdashbreaking

This package uses LuaLaTeX’s node-processing callback `pre_linebreak_filter` to add the equivalent of `\allowbreak` immediately
after a U+2014 (`—`) character, unless the em-dash was immediately preceded by an opening quotation mark, or immediately followed by a
closing quotation mark.

## Usage

Simply add `\usepackage{emdashbreaking}` to the preamble of your document.
