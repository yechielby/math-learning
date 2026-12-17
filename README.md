# מרכז הלמידה

אתר סטטי (HTML בלבד, בלי build). `index.html` הוא דף הבית ומפנה לדפים שבתיקיית `pages/`.

## מבנה
```
index.html            דף הבית – רשימת כל הדפים
pages/
  math-grade4.html    מסע המספרים – מתמטיקה לכיתה ד׳
```

## הוספת דף חדש
1. שומרים את הקובץ ב־`pages/` (למשל `pages/english.html`).
2. ב־`index.html` מוסיפים אובייקט למערך `PAGES`:
   ```js
   {title:'שם הדף',desc:'תיאור קצר',emoji:'📖',color:'#2f80ed',href:'pages/english.html'}
   ```
3. `git add . && git commit -m "add english page" && git push`

## הרצה
פשוט פותחים את `index.html` בדפדפן. אפשר גם להעלות ל־GitHub Pages (Settings → Pages → Branch: main).
