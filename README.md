focused on Week 6 deliverables, including:

README.md (done — I gave you that)

index.html — your portfolio homepage to show your content

style.css — to style that homepage

Any other supporting files you want included

Here’s what I’ll do for you right now:
1. Create a Week 6 folder structure with:
mathematica
Copy
Edit
week-6-portfolio/
├── README.md          (the Week 6 README I already gave you)
├── index.html         (simple portfolio homepage for Week 6)
├── style.css          (basic CSS styling)
├── resume-revision-explanation.docx  (placeholder Word doc)
├── jobad-statefarm.docx               (placeholder Word doc)
├── screening-checklist.docx           (placeholder Word doc)
2. index.html (a simple clean homepage you can open in a browser and preview in CodeSwing):
html
Copy
Edit
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Terry Knowles - Week 6 Career Portfolio</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Terry Knowles – Week 6 Career Portfolio</h1>
    <p>DeVry University | CARD205 / CARD405</p>
  </header>

  <nav>
    <ul>
      <li><a href="resume-revision-explanation.docx" download>Resume Revision Explanation (DOCX)</a></li>
      <li><a href="jobad-statefarm.docx" download>Complete Job Ad (DOCX)</a></li>
      <li><a href="screening-checklist.docx" download>Resume Screening Checklist (DOCX)</a></li>
      <li><a href="README.md" target="_blank">Project README</a></li>
    </ul>
  </nav>

  <section>
    <h2>About This Portfolio</h2>
    <p>This portfolio contains my Week 6 assignment documents focusing on refining my targeted resume, submitting the job ad, and developing a screening checklist for candidate evaluation.</p>
  </section>

  <footer>
    <p>“Turn challenges into tools and ideas into working systems.” – Terry Knowles</p>
  </footer>
</body>
</html>
3. style.css (simple styling for the index page):
css
Copy
Edit
body {
  font-family: Arial, sans-serif;
  max-width: 700px;
  margin: 2rem auto;
  padding: 0 1rem;
  background-color: #f5faff;
  color: #222;
}

header {
  text-align: center;
  margin-bottom: 2rem;
}

nav ul {
  list-style: none;
  padding: 0;
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 2rem;
}

nav ul li a {
  text-decoration: none;
  color: #0066cc;
  font-weight: bold;
}

nav ul li a:hover {
  text-decoration: underline;
}

section h2 {
  color: #004a99;
}

footer {
  margin-top: 3rem;
  text-align: center;
  font-style: italic;
  color: #555;
}
How to use this in CodeSwing:
Create a folder week-6-portfolio

Add these 5 files:

README.md (from previous message)

index.html (above)

style.css (above)

resume-revision-explanation.docx (empty placeholder)

jobad-statefarm.docx (empty placeholder)

screening-checklist.docx (empty placeholder)

Open the folder in CodeSwing

You can edit the README.md there, and edit your Word docs outside CodeSwing or replace them

Preview the index.html in your browser or in CodeSwing’s preview panel

If you want, I can also zip this whole folder for you and upload it so you don’t have to create files manually.

