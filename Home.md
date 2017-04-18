Welcome to the Hotel wiki!
db v.0.1

db.users

db.hollidays - info about unworked days

db.events - info about type of event user take (dayoff/sick leave etc.)
_______________________________________________________________________
db.hollidays: {
* year: number
* months [{
* * month: number
* * hollidays: [Date, Date,...]
* * totalWorkingDays} , {...}, {...}, ...]
