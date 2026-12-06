# Reproduce and validate this project

Run `python scripts/check_source.py` from the repository root. CI validates Python syntax, XML structure, committed input headers, and R syntax where applicable. These checks do not certify analytical results, fit models, or call paid APIs.

Install Orange3 and its Text add-on, open each `.ows` workflow, and select a legitimate corpus in the input widget. XML validity does not guarantee a corpus connection or installed widget compatibility.
