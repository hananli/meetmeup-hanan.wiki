המשך יומן פרויקט סמסטר ב' 

april 21
פגישה לגבי התקדמות , התמקדות בפיתוח עיצוב המערכת והכנות אחרונות לקראת תחרות האפליקציות , עברנו על צורת ההגשה של האפליקציה ופרזנטציה לצוות השופטים

May 14

סיכום תחרות האפליקציות , הסקת מסקנות ומקצה שיפורים נוסף , בפגישה זו התמקדנו בנקודות לשיפור וחיזוק המוצר , התממשקות אל מול היומן של גוגל ושיפור באגים

29 May

בפגישה זו עברנו על עדכון אוטומטי של האפליקציה , במידה והמשתמש נמצא בדף הבית ואירוע נוצר איך אנחנו מעדכנים אוטומטית את האפליקציה שתקבל התראות מהמשתמשים ללא צורך ברענון של האפליקציה

4 June

הסבר אחרון לשלב ההגשה , התמקדנו בטופס יצירת אירוע ואיך אפשר לייעל אותו 

כמו כן דנו איך אפשר לשפר ולייעל את פעילות השרת

9 june

בפגישה זו ערכנו בדיקות מקיפות לאפליקציה וביצענו יחד את שלב בדיקות התוכנה

19 June

עברנו על ההערות מהפגישה הקודמת וקיבלתי הנחיות להכנת דו"ח סופי

23 June

בפגישה זו הגשתי למרצה את טיוטאת הדוח וקיבלתי הערות לשיפורים להגשת הדו"ח

במהלך הפגישה האחרונה עם המרצה התבקשתי להסביר מספר שאלות להלן:



1.Why did you choose to use GCM? Why not
sockets?
Ans.
GCM Used socket programming, and also its good option for this type of functionality.
2.Please explain to me how the GCMIntentService
class is working.
Ans. Inside LoginActivity.java there is a method-
public void getDeviceGcmId()
by which we can get gcm id when it is called GCMRegistrar.register(mContext, SENDER_ID);
GCMIntentService class's constructor executs and
then
protected void onRegistered(Context context,
String registrationId) called.
Here registration with gcm id is completed.
When
server send's notification to that user
protected void onMessage(Context context, Intent
intent)
get called and by the private void
generateNotification(Context context, String msg) we can generate a
notification which we can see on NotificationBar
3.How do you get the user location? By GPS ?by
local network? Where is the source code for that? How did you implement those
changes?
Ans. Inside helper package we
have a class GPSTracker.java we are
using this for getting Lat Long of the user.
It is calling from the class
MeetApplication.java available in activity package.MeetApplication class is an
application class which will be execute first whenever application get launch.
By the public Location getLocation() we are getting user's
location,from gps or network provider, first go for gps other wise go for
network provider.
We have setted permission in
AndroidManifest.xml
<uses-permission
android:name="android.permission.INTERNET" />
<uses-permission
android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission
android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission
android:name="android.permission.ACCESS_FINE_LOCATION" />
4.What are the Facebook API that I used Ans.  We have added
FacebookSDK in project, which you have already along with source code folder
and we are using it inside login activity.
5.Please show me how do you send data to the
server? What are the call back?
Ans. Call back's are life cycle methods of any
activity ,fragment of any sdk which we used.
For example in side activity
onCreateView(),onStart(),onResume,onDestroy() these are lifecycle methods which
executes automatically.
6.Please let me know who do you work with the
server - how do you save a new event, where do you save it?
Ans. Right now I'm using a free server,
after completion of the project i will shift to a different server. inside data
base we have a EVENTS TABLE in which I'm saving events data. using fields are:
event_id    integer primary key,Auto increment
event_owner_id   integer foureign key
event_title             varchar           not
null
event_description            varchar           not null
event_latitude      double            not null
event_longitude   double            not null
event_date            date     not null
event_time            date     not null
max_participant   integer           optional
min_participant   integer           1//if not
selecting
event_type            integer            not
null
collect_money_from_particaipant          integer            
not null
7.If the user is already logged in with his
Facebook account - where this information is cached
When user logged in successfully, I will saved data
in "Shared preference”
In LoginActivity.java  there is an inner class name
public class
LoginListener {
public void
onSuccess(String msg,String userid) {
//in the createUserPreference() we are user's data
local to the device.
Utill.createUserPreference(user,mContext);
}
