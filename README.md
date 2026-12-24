# מתמטיקה – מרכז למידה

אתר סטטי (HTML בלבד, בלי build). `index.html` הוא דף הבית ומפנה לדפים שבתיקיית `pages/`.

## מבנה
```
index.html            דף הבית – רשימת כל נושאי המתמטיקה
pages/
  math-grade4.html    מסע המספרים – מתמטיקה לכיתה ד׳ (כולל אחוזים)
  straight-line.html  הקו הישר – שיפוע וציור גרף, כיתה ח׳ (כולל מצב מצגת)
  fractions.html      עולם השברים – מה זה שבר, קריאה, וארבע הפעולות
  directed-numbers.html  מספרים מכוונים – כפל וחילוק, כללי סימנים
```

## הוספת דף חדש
1. שומרים את הקובץ ב־`pages/` (למשל `pages/fractions.html`).
2. ב־`index.html` מוסיפים אובייקט למערך `PAGES`:
   ```js
   {title:'שם הנושא',desc:'תיאור קצר',emoji:'🍕',color:'#2f80ed',href:'pages/fractions.html'}
   ```
3. `git add . && git commit -m "add fractions page" && git push`

## הרצה
פשוט פותחים את `index.html` בדפדפן. אפשר גם להעלות ל־GitHub Pages (Settings → Pages → Branch: main).
