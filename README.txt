ECE PYQ HUB — RBU ECE 2025–26 (HTML, CSS, JavaScript)

GET STARTED
1. Extract the ZIP folder.
2. Open the ECE-PYQ-HUB folder in VS Code.
3. Open index.html and use Live Server.
4. The page opens with Semester III selected. Use the semester dropdown to browse Semesters I–VIII.

PROJECT FILES
- index.html: page structure and content sections
- css/style.css: layout, colours, cards, responsive styles
- js/script.js: semester curriculum, elective groups, search and PDF filtering
- documents/: official RBU ECE 2025–26 scheme and syllabus PDF
- papers/semester-N/: place question-paper PDFs in the appropriate semester folder

ADDING A QUESTION PAPER
1. Copy the PDF into the relevant folder, for example:
   papers/semester-3/Digital-System-Design-2025.pdf
2. Open js/script.js and find the questionPapers object near the bottom.
3. Add the entry under the exact course code, for example:
   const questionPapers = {
     "25EE05TP0301": [
       { year: "2025", exam: "End Semester", file: "papers/semester-3/Digital-System-Design-2025.pdf" }
     ]
   };
4. Keep other course-code entries in the object when adding more papers. Save and refresh.

NOTES
- The course directory is based on the RBU ECE Programme Scheme & Syllabi effective from Academic Year 2025–26.
- Open Elective and MDM names can vary with the student's chosen course/track. The site preserves the official semester slots where the scheme does not specify a single course title.
- The official scheme's Semester VIII summary table (printed page 11) labels its elective slots PE6/PE7, but its dedicated elective list (printed page 15) and course syllabus sections indicate PE5/PE6. This version follows the dedicated elective list.
- The project currently includes 37 Semester III PYQ PDFs organised by year and Summer/Winter session. Add more papers using the steps above.
- This is the vanilla HTML/CSS/JS version. It can later be migrated to React + Vite without changing the course data model.


SEMESTER III PYQ LIBRARY ADDED
- 37 PDFs organised by year and Summer/Winter session.
- Subjects: Digital System Design (6), Analog Circuits Design (14), Signals and Systems (5), Computer Architecture and Organization (12).
- The PYQ page now includes a Year filter and year-grouped results.
- Source archive semester labels are preserved in the paper inventory and displayed when provided.

VERCEL DEPLOYMENT
- See README-VERCEL.txt for deployment instructions.
- vercel.json is configured for this static project; deploy the folder containing index.html as the project root.
