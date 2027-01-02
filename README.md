# Distributed Systems, Spring 2027

Course website and released materials for Dr. Suresh Purini’s Distributed Systems course at IIIT Hyderabad.

- Website: https://sureshpurini.github.io/distributed-systems-spring-2027/
- Instructor: https://sureshpurini.github.io/

## Files

- `index.html`: course details, lecture list, mini projects, assessment and references.
- `style.css`: shared styling, with no framework, JavaScript or external fonts.
- `projects/mini-project-1/`: project page, brief and in-class activity in PDF and Word formats.
- `slides/`: lecture slides released after class.

## Preview locally

Run `python3 -m http.server 8000` from this directory and open http://localhost:8000/.

## Publish updates

The site is served by GitHub Pages from `main`, at the repository root. Edit the HTML or documents, commit and push.

### Release lecture slides after class

Keep draft slides outside this public repository. After a lecture is over:

1. Export and review the final PDF.
2. Add it under `slides/`, for example `slides/L1-introduction.pdf`.
3. Replace that lecture’s “After the lecture” cell in `index.html` with a relative link to the PDF.
4. Commit and push the PDF and page change together.

There is deliberately no automatic slide publication or link to the live draft presentation.

## References and acknowledgment

Based on Martin Kleppmann’s Distributed Systems lectures, with additional examples and mini projects.

- [Lecture videos](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB)
- [Lecture notes](https://www.cst.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)
- [Lecture handouts](https://www.cst.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-handout.pdf)
- [Cambridge course materials](https://www.cst.cam.ac.uk/teaching/2122/ConcDisSys/materials.html)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

External materials are linked at their original sources. Their authors retain their respective rights and license terms.
