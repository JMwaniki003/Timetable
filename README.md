# School Timetable Project
This project is an implementation of a fixed-layout school timetable for the 2024/2025 academic year. It was created using HTML for the structure and CSS for styling, as outlined in the assignment brief. The timetable's layout was meticulously recreated using HTML tables, leveraging colspan and rowspan to properly merge cells for breaks, lunch, and subjects that span multiple periods.
 The main goal was to produce a clean, well-structured, and accessible timetable that accurately reflects the provided design.
## Accessibility Considerations
 Accessibility was a key focus during the development of this project to ensure it is usable by a wide range of users, including those who rely on screen readers. The following measures were taken:
Semantic HTML: The timetable is structured using semantic HTML elements such as <table>, <thead>, <tbody>, <th>, and <td>. This provides a logical structure that screen readers can interpret correctly.
# Table Headers: 
<th> tags were used for all headers (both for days and time slots) to clearly define row and column headers. The scope="col" and scope="row" attributes were added to explicitly associate each header with its corresponding data cells, which significantly improves screen reader navigation.
## Alt Text:
 A descriptive alt text has been included for the timetable preview image (timetable_preview.png) to describe its content for users who cannot see the image
