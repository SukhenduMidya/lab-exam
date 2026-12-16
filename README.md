# LAB EXAM

A static GitHub Pages website for laboratory manuals and individual experiment PDFs.

## Included
- `index.html` — homepage with the three lab buttons.
- `Lab-Manual.pdf` — complete 81-page Network Fundamentals and Practical Applications Lab manual.
- `experiments/exp-1.pdf`, `experiments/exp-2.pdf`, ... — one PDF per experiment.
- `experiments.json` — experiment titles and file paths.

The Linux Lab and VAPT Lab buttons are placeholders until their manuals are added.

## Publish on GitHub Pages
1. Create a **public** GitHub repository, for example `lab-exam`.
2. Upload all files and folders from this project (not just the ZIP file).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site. The website URL will look like:
   `https://YOUR-USERNAME.github.io/lab-exam/`

## Direct PDF links
- Complete manual: `https://YOUR-USERNAME.github.io/lab-exam/Lab-Manual.pdf`
- First experiment: `https://YOUR-USERNAME.github.io/lab-exam/experiments/exp-1.pdf`
- Second experiment: `https://YOUR-USERNAME.github.io/lab-exam/experiments/exp-2.pdf`

Replace `YOUR-USERNAME` with your GitHub username.

## Note
The individual PDFs are split at the experiment headings found in the supplied manual. The source manual includes an academic-use disclaimer; check the department's permission requirements before making the repository public.
