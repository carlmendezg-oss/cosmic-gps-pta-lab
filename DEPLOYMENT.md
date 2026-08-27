# Deployment and preservation

## Recommended public stack

### 1. GitHub repository — canonical source
Keep `index.html`, `README.md`, `LICENSE` and `CITATION.cff` in the repository root.

### 2. GitHub Pages — canonical live app
Because the application is static HTML/CSS/JavaScript, GitHub Pages can serve it directly.

Typical setup:
1. Push this folder to a public GitHub repository.
2. Repository → **Settings → Pages**.
3. Choose **Deploy from a branch**.
4. Select the default branch and `/ (root)`.
5. The repository `index.html` becomes the public application.

### 3. Zenodo — citable, versioned archive
Connect the GitHub repository to Zenodo, enable the repository, then create a GitHub Release such as `v0.2.0`.
Zenodo can ingest the release and assign a DOI. Keep `CITATION.cff` in the repository.

Recommended release title:
`Cosmic GPS / PTA Network Lab v0.2.0`

### 4. Hugging Face Spaces — discovery mirror
A static HTML Space is a useful secondary mirror because it requires no compute.

Use the files under `huggingface-space/`.

### 5. OSF — optional research-lifecycle record
OSF is useful if the project later grows into a broader research program with frozen registrations, protocols, datasets, notebooks or teaching studies. It is not necessary for the live application itself.

## Suggested repository name

`cosmic-gps-pta-lab`

## Suggested one-line description

`Interactive 67-pulsar laboratory for cosmic navigation geometry and PTA spatial correlations.`

## Suggested topics

`pulsars`, `nanograv`, `pta`, `xnav`, `navigation`, `hellings-downs`, `gravitational-waves`, `astronomy`, `scientific-visualization`

## Versioning

Use semantic versions:
- `v0.2.0` — first public bilingual-to-English community architecture
- `v0.3.0` — real NG15 frequency-resolved case-study module
- `v1.0.0` — validated public release with tests, documentation and stable API/data format
