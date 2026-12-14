ACADEMIC PROFILE WEBSITE

STRUCTURE
root/
  index.html
  style.css
  assets/images/profile-placeholder.svg
  teaching/
    course1/
      course1.html
      materials/
      (add lecture PDFs/PPTX here)
    course2/
      course2.html
      materials/
      (add lecture PDFs/PPTX here)

CUSTOMISATION
1. Replace all <<PLACEHOLDER TEXT>> items in index.html and course pages.
2. Replace assets/images/profile-placeholder.svg with your own photograph.
   If you use a JPG, update the image src in index.html accordingly.
3. Add course-specific lecture files to each course's materials folder.
4. Update the material links in the course HTML files to match your filenames.
5. Add or remove course rows in index.html as needed.

GITHUB PAGES
Upload the contents of this folder to the root of a GitHub repository.
Go to Settings > Pages, choose Deploy from a branch, select main and /(root),
then save. No build process is required.

All pages are static HTML and CSS. Google Fonts are loaded externally; system
font fallbacks are included. The materials folders are initially empty because
actual lecture files need to be supplied by you.
