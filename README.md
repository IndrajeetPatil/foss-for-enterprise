# FOSS for Enterprise

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/foss-for-enterprise/actions/workflows/build-presentation-python.yaml/badge.svg)](https://github.com/IndrajeetPatil/foss-for-enterprise/actions/workflows/build-presentation-python.yaml)

This presentation provides a comprehensive overview of Free and Open Source Software (FOSS) for enterprise use, focusing on **inbound FOSS** (using open-source software in your products; outbound FOSS is out of scope):

- **FOSS Movement**: Free Software Foundation vs. Open Source Initiative
- **Software Licences**: Understanding reciprocal (copyleft) vs. permissive licences
- **Legal Aspects**: When licences matter and what triggers obligations
- **Enterprise Risks**: Licence compliance, security vulnerabilities, and sustainability concerns
- **Case Studies**: Real-world examples including Equifax, Log4Shell, Heartbleed, licence violations, and sustainability failures
- **Automated Tools**: Using Trivy and Black Duck for FOSS management
- **Worth it?**: Why FOSS is essential for modern software development

The slides can be seen here:<br>
<https://www.indrapatil.com/foss-for-enterprise/>

<a href="https://www.indrapatil.com/foss-for-enterprise/" target="_blank" rel="noopener noreferrer">
<img src="media/dependency.webp" alt="FOSS for Enterprise - Dependency" width="500"/>
</a>

## Running locally

Install [uv](https://docs.astral.sh/uv/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

The dependency illustration in the title slide is from [xkcd #2347: Dependency](https://xkcd.com/2347/) by Randall Munroe, licensed under [Creative Commons Attribution-NonCommercial 2.5 License](https://creativecommons.org/licenses/by-nc/2.5/). Other third-party images, book covers, and logos remain the property of their respective owners and are included for commentary and attribution.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party images, book covers, and logos keep their own licences and terms.

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/foss-for-enterprise/issues).
