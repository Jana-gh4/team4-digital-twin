# Digital Twin in Five Minutes

**CPIS 360 course project: Technology in Five Minutes**
**Team ID:** 4
**Live site:** https://jana-gh4.github.io/team4-digital-twin/

An interactive, bilingual (Arabic/English) website that helps beginner college students understand what a digital twin is and how it works, in about 5–6 minutes.

## Learning journey

1. **Introduction:** a classroom that is too hot when full and too cold when nearly empty.
2. **What is a digital twin?** A definition, and a comparison with a 3D model.
3. **How it works:** a six-step loop (sensors, data sync, twin update, simulation, decision, action).
4. **Try it yourself:** the core interaction. Change occupancy and outside temperature, test AC settings on the twin before applying them, then disconnect the sensors to see the twin become outdated.
5. **Campus application:** a fictional case with its benefit, limits, ethical concern, safeguard and four responsibilities.
6. **Understanding check:** one question with explanatory feedback.
7. **Conclusion:** the takeaway, the visitor evaluation link and the references.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole website in one file: page structure, styles, texts and interaction code |
| `README.md` | This description |

## How to edit the texts

All visitor-facing texts are in one block near the top of the `<script>` in `index.html`, called `T`, with an `ar:` part and an `en:` part. Edit only the words between the quotes. A citation is written as `{1,2,3}` after a sentence and becomes a link to the references automatically. The references are in the `REFS` list just below `T`.

## How to run or restore

- **Online:** the site is published with GitHub Pages from the `main` branch (root folder).
- **Offline:** download `index.html` and open it in any browser. It needs no installation or server. Fonts load from Google Fonts; without internet the browser's default font is used and everything still works.
- **Earlier versions:** every change is kept in this repository's commit history.

## Simulation notice

This is a simplified educational simulation. All data and values are illustrative, not real measurements. The model is not connected to real sensors or university systems. The temperature formula, comfort range (22–25°C) and energy indicator were designed by the team for teaching. The campus case is fictional and is not a service, policy or approval of King Abdulaziz University.

## References

1. NIST. (2025). *Security and Trust Considerations for Digital Twin Technology.* NIST IR 8356. https://doi.org/10.6028/NIST.IR.8356
2. National Academies of Sciences, Engineering, and Medicine. (2024). *Foundational Research Gaps and Future Directions for Digital Twins.* https://www.ncbi.nlm.nih.gov/books/NBK605499/
3. IBM. *What is a digital twin?* https://www.ibm.com/think/topics/digital-twin

## AI use

AI tools assisted with drafting, translation and coding. The team reviewed all content, verified the sources and tested the site. Full details are in the team's design/evidence record.
