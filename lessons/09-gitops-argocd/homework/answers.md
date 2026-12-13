# שיעור 9 — תשובות

## 1. למה ה-pipeline ב-GitHub לא יכול להריץ `helm upgrade` על ה-cluster שלכן?

ה-pipeline רץ על שרת של GitHub, וה-cluster רץ ב-Docker Desktop על המחשב שלי. ל-cluster אין כתובת באינטרנט, ולכן GitHub לא יכול להגיע אליו מבחוץ ולהריץ עליו helm upgrade. ה-cluster יכול רק לצאת החוצה, ולכן משתמשים ב-Argo CD, שיושב בתוך ה-cluster ומושך את השינויים מ-Git.

## 2. מה ההבדל בין Sync status ל-Health status? תני דוגמה למצב שהוא Synced וגם Degraded.
Sync status בודק אם מה שרץ ב-cluster זהה למה שכתוב ב-Git (Synced או OutOfSync). Health status בודק אם מה שרץ באמת עובד, למשל שכל ה-pods עלו (Healthy או Degraded). דוגמה ל-Synced וגם Degraded: כתבו ב-Git תגית של image עם שגיאת הקלדה. Argo CD סנכרן, ולכן ה-cluster זהה ל-Git, אבל ה-image לא קיים וה-pod לא מצליח לעלות.


## 3. למה `helm list -n shop` ריק, למרות ש-ShopList רץ?

הפקודה helm list מציגה רק את מה שהותקן עם helm install. Argo CD לא מריץ helm install. הוא משתמש ב-Helm רק כדי לייצר קבצי YAML מה-chart (helm template), ומתקין אותם בעצמו. לכן ל-Helm אין רישום של ההתקנה, והרשימה ריקה.

## 4. בד4 הרצת `kubectl scale`, וזה חזר. מה היה קורה בלי `selfHeal`?

בלי selfHeal, אחרי kubectl scale ה-cluster היה נשאר עם 4 pods של stats, וב-Git עדיין היה כתוב 2. Argo CD היה רואה את ההבדל ומסמן OutOfSync, אבל לא היה מחזיר את ה-cluster למה שכתוב ב-Git. כלומר היה נוצר סחף (drift): ה-cluster התרחק מ-Git, והשינוי ביד היה נשאר עד הסנכרון הב

## 5. למה חוזרים אחורה עם `git revert`, ולא עם `helm rollback` או הכפתור ב-Argo CD?

git revert יוצר commit חדש שמבטל את השינוי הקודם, כך שההיסטוריה נשמרת ורואים מה בוטל ומתי. Argo CD רואה את ה-commit החדש ומסנכרן את ה-cluster לגרסה הקודמת. לא משתמשים ב-helm rollback או בכפתור ב-Argo CD, כי הם מחזירים רק את ה-cluster, וב-Git עדיין כתובה הגרסה החדשה. selfHeal היה רואה את ההבדל ומחזיר את הגרסה החדשה מ-Git, כי Git הוא האמת.

## 6. ה-job של deploy עושה push לריפו. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?
ה-pipeline רץ בכל push ל-main, וה-job של deploy בעצמו עושה push ל-main, ולכן לכאורה היה יכול להפעיל את ה-pipeline שוב ושוב בלולאה. זה לא קורה כי ה-job עושה push עם GITHUB_TOKEN, ו-GitHub לא מפעיל pipeline חדש על push שנעשה עם GITHUB_TOKEN. כך ה-pipeline רץ פעם אחת לכל push שלי, ונעצר.


## 7. למה ה-job של deploy צריך `needs: build`? מה היה קורה בלעדיו?

needs: build מוודא שה-job של deploy ירוץ רק אחרי ששלושת ה-images נבנו ונשלחו ל-ghcr. בלעדיו, deploy היה רץ במקביל ל-build, והיה כותב ב-Git תגית חדשה לפני שה-image קיים. Argo CD היה מסנכרן, וה-cluster היה מנסה להוריד image שעוד לא קיים ונתקע ב-ImagePullBackOff. ואם build היה נכשל, התגית הייתה מצביעה על image שלא ייווצר בכלל.

## 8. מישהי בצוות שואלת: "מה רץ עכשיו ב-cluster?". איך תעני, בלי `kubectl`?
"מה שכתוב ב-Git זה מה שרץ. תסתכלי על התגית ב-values-registry.yaml, או על ה-commit האחרון של 'Deploy' ב-git log. באתר של Argo CD רואים שזה Synced."
