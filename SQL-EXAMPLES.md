EXAMPLE 1:

Rank | National Park | State | Established | Famous For
|-----|-----|-----|-----|-----|
1 | Eravikulam | Kerala | 1978 | Nilgiri Tahr and Neelakurinji blooms
2 | Jim Corbett | Uttarakhand | 1936 | Bengal Tigers and the Ramganga River
3 | Kaziranga | Assam | 1974 | Great One-horned Rhinoceros
4 | Ranthambore | Rajasthan | 1980 | Tigers and ancient lakeside ruins
5 | Bandhavgarh | Madhya Pradesh | 1968 | White Tigers and high tiger density
6 | Gir Forest | Gujarat | 1975 | Asiatic Lions
7 | Hemis | Ladakh | 1981 | Snow Leopards
8 | Kanha | Madhya Pradesh | 1955 | Barasingha (Swamp Deer)
9 | Sundarbans | West Bengal | 1984 | Mangrove Tigers and Royal Bengal Tiger
10 | Nagarhole | Karnataka | 1988 | Asian Elephants and Black Panthers
---

| SCENARIO | CODE |
|-----|-----|
See the whole table of parks |`SELECT * FROM TopParks;`
See the park name & state | `SELECT NationalPark, State FROM TopParks;`
Find the park from Kerala | `SELECT * FROM TopParks WHERE State = 'Kerala';`
Sort by the oldest park first | `SELECT NationalPark, Established` <br> `FROM TopParks` <br> `ORDER BY Established ASC;`
Add a new park | `INSERT INTO TopParks (Rank, NationalPark, State, Established, FamousFor)` <br> `VALUES (11, 'Periyar', 'Kerala', 1982, 'Wild Elephants and Boating');`
Update a park's details | `UPDATE TopParks` <br> `SET FamousFor = 'Snow Leopards and High Altitude Trekking'` <br> `WHERE NationalPark = 'Hemis';`
Remove a park | `DELETE FROM TopParks` <br> `WHERE NationalPark = 'Nagarhole';`
Count the number of parks in Assam | `SELECT COUNT(*)` <br> `FROM TopParks` <br> `WHERE State = 'Assam';`
---
---

EXAMPLE 2:

PaintingID | Title | Artist | Year | Room
|-----|-----|-----|-----|-----|
101 | Mona Lisa | Leonardo da Vinci | 1506 | 711
102 | The Wedding Feast | Veronese | 1563 | 711
103 | Liberty Leading | Delacroix | 1830 | 700
---

| SCENARIO | CODE |
|-----|-----|
Get all paintings |`SELECT * FROM paintings;`
Get specific columns (Title & Artist) | `SELECT Title, Artist FROM paintings;`
Filter all paintings in room 711 | `SELECT Title FROM paintings WHERE Room = 711;`
Add a new painting | `INSERT INTO paintings (PaintingID, Title, Artist, Year, Room)` <br> `VALUES (104, 'The Lacemaker', 'Vermeer', 1670, 800);`
Move a painting to a new room | `UPDATE paintings` <br> `SET Room = 712` <br> `WHERE Title = 'Mona Lisa';`
Remove a painting | `DELETE FROM paintings` <br> `WHERE PaintingID = 103;`
Arrange the paintings from oldest | `SELECT * FROM paintings` <br> `ORDER BY Year ASC;`
Find all paintings by Leonardo | `SELECT * FROM paintings` <br> `WHERE Artist LIKE 'Leonardo%';`

