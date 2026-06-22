# SQL-3
SELECT * FROM talabalar ORDER BY ball ASC;

SELECT * FROM talabalar ORDER BY yosh DESC NULLS LAST;

SELECT yonalish, ball, ism, familya
FROM talabalar
ORDER BY yonalish ASC, ball DESC ;

SELECT DISTINCT yonalish  FROM talabalar;
SELECT count(DISTINCT yonalish) AS jami_yonalishlar_soni FROM talabalar;

SELECT * FROM talabalar ORDER BY ball DESC LIMIT 3 OFFSET 0;
SELECT * FROM talabalar ORDER BY ball DESC LIMIT 3 OFFSET 3;
SELECT * FROM talabalar ORDER BY ball DESC LIMIT 3 OFFSET 6;
