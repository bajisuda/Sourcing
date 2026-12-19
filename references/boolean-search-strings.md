# Boolean Search Strings for Indian Tech Talent

## LinkedIn Search Strings

### Backend Java / Spring Boot
```
(("Java Developer" OR "Java Engineer" OR "Java Backend" OR "Spring Boot Developer" OR "Spring Developer") 
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR"))
AND ("2023".."2025" OR "fresher" OR "junior" OR "3 years" OR "5 years")
AND NOT ("manager" OR "lead" OR "principal" OR "director")
```

### Backend Python / Django / FastAPI
```
(("Python Developer" OR "Python Engineer" OR "Backend Developer" OR "Django Developer" OR "FastAPI Developer")
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR"))
AND ("3 years".."8 years" OR "Mid-Level" OR "Senior")
AND NOT ("manager" OR "lead" OR "principal")
```

### Frontend React
```
(("React Developer" OR "React Engineer" OR "Frontend Developer" OR "JavaScript Developer")
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR")
AND ("3 years".."7 years")
AND NOT ("manager" OR "lead" OR "principal")
```

### Full Stack MERN / MEAN
```
(("Full Stack Developer" OR "MERN Developer" OR "MEAN Developer" OR "React Node Developer" OR "Node.js Developer")
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR")
AND ("3 years".."6 years")
AND NOT ("manager" OR "lead" OR "principal")
```

### DevOps / Cloud
```
(("DevOps Engineer" OR "Site Reliability Engineer" OR "SRE" OR "Cloud Engineer" OR "AWS Engineer" OR "Kubernetes Engineer")
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR")
AND ("5 years".."12 years")
AND NOT ("manager" OR "lead" OR "director")
```

### Data Scientist / ML
```
(("Data Scientist" OR "ML Engineer" OR "AI Engineer" OR "Machine Learning Engineer" OR "Data Analyst")
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR")
AND ("3 years".."10 years")
AND ("Python" OR "R" OR "SQL" OR "TensorFlow" OR "PyTorch" OR "scikit-learn")
AND NOT ("manager" OR "lead" OR "principal")
```

### Mobile (iOS / Android)
```
(("iOS Developer" OR "iPhone Developer" OR "Swift Developer" OR "Mobile Developer" OR "Android Developer" OR "Kotlin Developer")
AND ("Bangalore" OR "Bengaluru" OR "Hyderabad" OR "Pune" OR "Mumbai" OR "Delhi" OR "NCR")
AND ("3 years".."8 years")
AND NOT ("manager" OR "lead" OR "principal")
```

## Naukri.com Search Strings

### Generic backend
```
Java Developer OR Java Engineer OR Spring Boot Developer
Location: Bangalore|Hyderabad|Pune|Mumbai|Delhi
Experience: 1-5 years
```

### Generic frontend
```
React Developer OR Angular Developer OR Vue Developer OR JavaScript Developer
Location: Bangalore|Hyderabad|Pune|Mumbai|Delhi
Experience: 1-5 years
```

### DevOps
```
DevOps OR SRE OR Site Reliability Engineer OR Cloud Engineer
Location: Bangalore|Hyderabad|Pune|Mumbai|Delhi
Experience: 3-8 years
```

## Instahyre / other portals

Similar patterns — use skill keywords + location names + years experience ranges.

## Search Tips for Indian Market

1. **Use native spellings**: "Bangalore" and "Bengaluru" both work; some prefer one over the other.
2. **Include "Fresher"**: Indian grads often mark themselves as "fresher" even with internships.
3. **Year ranges matter**: Specify `"3 years".."8 years"` — portals parse these.
4. **NOT exclude "manager"**: Indian titles sometimes conflate "lead" with senior IC — be careful.
5. **Language proficiency**: Many engineers list "English" or "Hindi" — can include `AND ("English" OR "Hindi")` if relevant.
6. **Certifications**: Some list AWS/Azure certs — can add `AND ("AWS" OR "Azure" OR "GCP" OR "CKA" OR "CKAD")`.
7. **Referrals**: Many say "referred by employee" — can use `AND ("referral" OR "employee referral")` if hiring through referral program.

## City Aliases to Include
- Bangalore = Bengaluru
- Delhi NCR = Delhi|National Capital Region
- Hyderabad = Secunderabad (sometimes)
- Pune = Pune/Mundhwa (sometimes)
- Mumbai = Bombay (old, rarely used now)