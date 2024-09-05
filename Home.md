Welcome to the DataCamp_Associate-Data-Analyst-in-SQL-track wiki!
-- Start coding here...
-- Finding the number of international students and their average scores by length of stay, in descending order of length of stay
SELECT stay,
	COUNT (*) AS count_int,
	ROUND (AVG(todep), 2) AS average_phq,
	ROUND (AVG(tosc), 2) AS average_scs,
	ROUND (AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC
;


![output](https://github.com/user-attachments/assets/d263cd92-7b82-42da-808d-40f1180b4362)

