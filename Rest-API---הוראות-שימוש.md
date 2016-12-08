תוכנת Powerlink מאפשרת התממשקות לצד שלישי בעזרת מערכת ה API. ניתן לבצע פעולות של הוספה, עדכון, מחיקה, והצגה לכל סוג רשומה.

את הפעולות ניתן לבצע בעזרת שליחה וקבלת נתונים במבנה JSON ופנייה ל API בצירוף TokenID ייחודי של המערכת שלכם אותו ניתן למצוא תחת הגדרות> ממשקי אינטרנט.

כיצד ניתן לקבל Token עבור ממשק ה API ?
לחיצה על גלגל השיניים האפור בפינה השמאלית > לחיצה על ממשקי אינטרנט בתפריט מימין >> בסוף הדף נראה את ה TokenID
*לכל משתמש במערכת ישנו TokenID יחודי.

את הקריאות נוכל לבדוק בעזרת כלי המדמה קריאות HTTP לממשק ה API , בדוגמאות שלנו נשתמש ב
Postman שהינו תוסף לדפדפן Chrome וניתן להוריד אותו בחינם מחנות Chrome בקישור הבא.
 
קריאות לממשק ניתן לבצע באמצעות קריאות HTTP בכל שפה שנרצה:
PHP
Java script
Asp
C#
וכו'

התהליך מתבצע בעזרת קריאה לכתובת URL לפי הפקודה שנרצה לבצע.

 
https://secure.powerlink.co.il/api/record/{record}
POST
Create

https://secure.powerlink.co.il/api/record/{record}/{id}
PUT
Update

https://secure.powerlink.co.il/api/record/{record}/{id}
DELETE
Delete

https://secure.powerlink.co.il/api/query
POST
Query

https://secure.powerlink.co.il/api/record/{record}/{id}
GET
Get

איך נדע מה שם המערכת של האוביקט עליו נרצה לבצע פעולות?
נלחץ על גלגל השיניים האפור בפינה השמאלית > בתפריט מצד ימין נלחץ על "הגדרת רשומות", כעת נלחץ על האוביקט ובפרטים שלו נעתיק את השם תחת השדה "שם מערכת".

שמות מערכת של אוביקטים נפוצים:
לקוחות - account
קריאות שירות - cases
משימות - task

כעת, לאחר שמצאנו את שם המערכת של האוביקט נוכל להחליף אותו בכתובת ה-URL במקום {record}, נעבור לתוכנת Postman שם נזין את כתובת ה URL.
![](http://cdn.powerlink.co.il/431c4567-98ea-4ed1-ac85-cc7cce572a37/url(1).PNG)


לכל פעולה יש מתודה שמתאימה לה, את המתודה נבחר דרך לחיצה על החץ ליד ה GET מצד שמאל.

![](http://cdn.powerlink.co.il/431c4567-98ea-4ed1-ac85-cc7cce572a37/url(1).PNG)

נכניס את כתובת ה URL ונחליף את הפרמטרים עם שמות המערכת והמזהה של הרשומה. נלחץ על "Headers" שם נזין את ה TokenID שהעתקנו מהמערכת תחת ממשקי אינטרנט. בשדה השמאלי במקום Key נרשום את ה Token, ובשדה הימיני במקום value נדביק את המזהה.

![](http://cdn.powerlink.co.il/431c4567-98ea-4ed1-ac85-cc7cce572a37/auth.PNG)

לאחר מכן נלחץ על Body, נבחר את הפורמט של השאילתה נסמן בעיגול את raw 
ונבחר JSON (application/json).

![](http://cdn.powerlink.co.il/431c4567-98ea-4ed1-ac85-cc7cce572a37/jsontype.PNG)



