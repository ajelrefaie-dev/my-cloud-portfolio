# Architecture sketch

```text
Developer
   |
   | git push to main
   v
GitHub repository
   |
   v
GitHub Actions workflow
   |
   +--> Check: confirm index.html exists
   |
   +--> Build Pages artifact
   |
   v
GitHub Pages hosting
   |
   v
Public portfolio website
```

## Why GitHub Pages instead of a virtual machine?
This project is a static website (HTML, CSS, and a small JavaScript file). It does not need a continuously running server, database, or custom backend. GitHub Pages is therefore a simpler fit: fewer infrastructure tasks, no server patching, and deployment is integrated with the repository. A virtual machine would add configuration and maintenance that this small static site does not need.
