# Upload to GitHub and Zenodo (10 minutes)

1. GitHub: create an empty public repository named `tsallis-central-path-bounds` (no README/licence from the site). Unzip `tsallis-central-path-bounds_repo.zip`, then
   `cd tsallis-central-path-bounds && git init && git add . && git commit -m "Initial release" && git branch -M main && git remote add origin https://github.com/<USER>/tsallis-central-path-bounds.git && git push -u origin main`
   (or drag the unzipped contents into the web uploader).
2. In `README.md` and `CITATION.cff` replace `TODO` in the GitHub URL by your user/organisation; commit.
3. Zenodo: log in at zenodo.org with GitHub, open Account > GitHub, switch ON this repository.
4. GitHub: Releases > Draft a new release, tag `v1.0.0`, publish. Zenodo archives it automatically and issues a DOI (the "concept DOI" covers all versions; cite the version DOI or concept DOI consistently).
5. Replace `10.5281/zenodo.XXXXXXX` in `README.md` (badge and text) and `CITATION.cff`, and set `date-released`; commit (a later commit does not change the archived version; make a v1.0.1 release if you want the archive to carry the DOI).
6. Send me the GitHub URL and the DOI and I will insert them in the manuscript (Code availability / Declarations).
