KARTHIK M - RESUME AND BIO-DATA WEBSITE (plain HTML, CSS and JavaScript - no Python needed to host)

PAGES
  index.html     Home + "Download resume and bio-data" button
  resume.html    Resume (separate page)
  biodata.html   Bio-data (separate page)
  projects.html  Project boxes in a horizontal row, each with its own hover colour
  The "Download both" button (top right on every page) downloads
  downloads/Karthik_M_Resume_and_Biodata.zip containing the Resume PDF and the Bio-data PDF.

THINGS TO EDIT
  1. Projects: open projects.html in Notepad and find PROJECTS near the bottom; change title, desc, tags and color for each project (add or remove lines freely).
  2. Bio-data: in biodata.html search for "[Add" and type your date of birth, parents' names and address.
     Do the same inside extras/make_pdfs.py only if you rebuild the PDFs.

HOST FREE ON GITHUB PAGES
  1. Create a new public repository on github.com (for example: karthik-portfolio).
  2. Upload everything in this folder EXCEPT the "extras" folder (index.html must be at the top level).
  3. Repository Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
  4. After about a minute your site is live at https://<your-username>.github.io/<repository-name>/
  Netlify alternative: drag this folder onto https://app.netlify.com/drop

The "extras" folder (Python script that makes the PDFs) is optional and is NOT part of the website.

STYLING: the CSS is written inside every .html file, so the design works even if you open a page by itself.
Keep the "assets" and "downloads" folders next to the .html files so the photo, signature and download button work.
