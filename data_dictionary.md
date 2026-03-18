# Data Dictionary and Domain Rules

## Tables and Field Meanings

### students.csv
- **Primary identifier:** `studentId`
- **Fields:** `studentId`, `lastName`, `firstName`, `email`
- **Notes:** Each row is one student person record. `studentId` and `email` are unique.

### professors.csv
- **Primary identifier:** `profId`
- **Fields:** `profId`, `lastName`, `firstName`, `email`, `office`, `universityId`
- **Notes:** Each row is one professor affiliated with exactly one university in the source data.

### universities.csv
- **Primary identifier:** `universityId`
- **Fields:** `universityId`, `universityName`, `country`
- **Notes:** Each row is one university record referenced by courses and professors. `universityId` is unique.

### courses.csv
- **Primary identifier:** (`courseId`, `universityId`)
- **Fields:** `courseId`, `universityId`, `courseName`, `gradCourse`
- **Notes:** Each row is one abstract course catalog entry (not tied to a specific year). `gradCourse` is binary (`0` or `1`).

### offerings.csv
- **Primary identifier:** `offeringId`
- **Fields:** `offeringId`, `courseId`, `universityId`, `year`, `professorId`
- **Notes:** Each row is one concrete yearly offering that references one course and one professor in the source data.

### transcript.csv
- **Composite key candidate:** (`studentId`, `offeringId`)
- **Fields:** `studentId`, `offeringId`, `grade`
- **Notes:** Each row is one enrollment outcome record. `grade` is an integer from 0 to 100.

### capstone_projects.csv
- **Primary identifier:** `projectId`
- **Fields:** `projectId`, `title`, `year`, `universityId`, `supervisorProfId`, `industryPartner`, `studentId1`, `studentId2`, `studentId3`, `studentId4`
- **Notes:** Each row is one capstone group project. A project has exactly one supervising professor, exactly one industry partner, exactly one university, and either 3 or 4 student members (`studentId4` may be empty in the case of 3-person teams).

## Domain Rules

- Every person is either a student or a professor, but not both. 
- A professor only supervises capstone projects from the same university they are affiliated with.
- Students can take part in no more than one capstone team (even across different years).
- Each completed course must have at least five students who have completed it.
- Team identity is tracked independently of project identity: each capstone project is carried out by exactly one team, and all students are members of that team.

