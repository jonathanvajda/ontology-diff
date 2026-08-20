# Ontology Diff

A browser-only ontology comparison tool. It compares RDF triples rather than
source lines, highlights additions, removals, and high-confidence literal
modifications, and exports HTML, YAML, CSV, or replayable SPARQL Update.

Serve the repository root over HTTP and open `index.html`:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`. Turtle, N-Triples, JSON-LD, and RDF/XML are
supported. Files remain local to the browser; quad and named-graph inputs are
not supported.

Run the focused diff-engine tests with `npm test`.
