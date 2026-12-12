# ingeniousmoron.github.io
## Software Engineering ePortfolio
### Introduction

Hello! My name is Cielo Neal (She/Her) and I am an SNHU alumni. I started my journey as a programmer through the SNHU Computer Science program and this GitHub Page serves as my portfolio of growth and final project for the CS-499 course.

## *Table of Content*
1. [Professional Self-Assessment](https://github.com/ingeniousmoron/ingeniousmoron.github.io#professional-self-assessment)
2. [Code Review](https://github.com/ingeniousmoron/ingeniousmoron.github.io#code-review)
3. [Software Design and Engineering](https://github.com/ingeniousmoron/ingeniousmoron.github.io#software-design-and-engineering)
4. [Algorithms and Data Structure](https://github.com/ingeniousmoron/ingeniousmoron.github.io#algorithms-and-data-structures)
5. [Databases](https://github.com/ingeniousmoron/ingeniousmoron.github.io#databases)

### Professional Self-Assessment

SNHU's computer science program was a difficult journey for me, as I had never delved into programming in earnest before. Everything was new to me and I had several moments where I feared I was behind my peers. However, I learned to find the learning process in itself fulfilling. I still feel like I have a lot to learn, but I've grown to find data structures particularly fascinating, as well as planning out how to cluster ideas into Object-Oriented Principles.

Admittedly, the artifacts I chose to showcase here weren't my favorites, but the ones I thought could use the most improvement. With that in mind, I found completing these artifacts to be extremely difficult, because I didn't enjoy the process as much as I might've if I picked artifacts I liked more. That being said, in pushing through with artifacts that I didn't enjoy working on, I hope I showcased my ability to work through difficult problems, just like I would in the professional world. Not every project can be a passion project, and that's important to reconcile.

During my CS-250 Software Development Lifecycle course, I had the opportunity to collaborate with my classmates, taking on the role of developer. I had to take direction given by our product owner and follow SCRUM protocols as directed by the scrum master to create quality code as efficiently as possible. I also had to collaborate with our team tester, so that each bit of code produced by a sprint was already working, complete code. This experience taught me both about collaboration and how to communicate properly to all involved parties. Proper communication was vital to the final product turning out, especially since our group was entirely online.

Meanwhile I fell in love with learning about data structures in CS-300 DSA: Analysis and Design. I was tasked with creating a similar program, a college course organization tool, using different data structures and then deciding which version would be most suited for the final product. I ended up deciding to use a binary search tree, which also became one of my favorite data structures. This course primarily made me familiar with vector sorting, linked lists, hash tables, and binary search trees, but also gave me the tools to understand and analyze the efficiency of different sorting algorithms, which I will use in the future to organize data.

I first learned about databases in DAD-220 Intro to Struct Database Environments. It introduced me to mySQL and gave me the foundational knowledge I needed to progress to SQL-lite and NoSQL databases later. I found crafting efficient queries given the search criteria quite enjoyable and found that building databases to suit business needs to be rather intuitive. I hope this is reflected in my enhancement work showcased in this repository.

Finally, CS-305 Software Security introduced me to secure coding practices. Admittedly, this is one of my weaker skills in some ways, but I plan to continue growing every day. In my enhancements, I had to fix some security issues with the original code and I'm sure there's still some holes, but I will endeavor to fail forward and learn more and more how to keep my software safe from bad faith actors.

In this portfolio, I've highlighted two of my previous projects, an inventory app from CS-360 and a task, contact, and appointment manager from CS-320, because I felt these had some of the best room to improve. The inventory management app will showcase my improvements in software engineering and databases and the CS-320 program will show how I've grown with utilizing algorithmic structures.

### Code Review

Code Review found on [YouTube](https://youtu.be/Lbxz-EvesI8?si=5X_ykU-7pXdYpGho)

### Software Design and Engineering

For this enhancement, I chose to update my inventory app from CS-360. In my original version of the app, I had an SMS feature that was intended to notify users of when any item in the inventory fell to zero. However, the settings to turn it on never did anything besides collect the user's phone number and save that they hit the toggle.

```
public class Settings extends AppCompatActivity {

    Switch smsToggle;
    EditText phoneNumber;
    Button saveSettings;
    TextWatcher textWatcher = new TextWatcher() {
        @Override
        public void afterTextChanged(Editable s) {

        }

        @Override
        public void beforeTextChanged(CharSequence s, int start, int count, int after) {

        }

        @Override
        public void onTextChanged(CharSequence s, int start, int before, int count) {
            String phoneNumberString = phoneNumber.getText().toString();

            saveSettings.setEnabled((phoneNumberString.length() == 10 && smsToggle.isChecked()) || !smsToggle.isChecked());
            PhoneNumberUtils.formatNumber(phoneNumberString, "US");
        }
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        SMS settings = getSettings();

        Toolbar toolbar = findViewById(R.id.toolbarSettings);
        setSupportActionBar(toolbar);

        saveSettings = findViewById(R.id.settingsButton);
        smsToggle = findViewById(R.id.smsSwitch);
        phoneNumber.addTextChangedListener(textWatcher);
        phoneNumber = findViewById(R.id.editTextPhone);

        phoneNumber.setText(String.valueOf(settings.getPhoneNumber()));
        smsToggle.setChecked(settings.isToggle());

        saveSettings.setOnClickListener(v -> {
            String phoneNumberString = phoneNumber.getText().toString();
            boolean smsToggleState = smsToggle.isChecked();
            saveSettings(phoneNumberString, smsToggleState);
            finish();
        });
        //delete if builds dont work
        saveSettings.setEnabled(false);
    }

    private void saveSettings(String phoneNum, boolean smsTog) {
        SharedPreferences sharedPrefs = getSharedPreferences("CS360InventoryApp", Context.MODE_PRIVATE);

        SharedPreferences.Editor editor = sharedPrefs.edit();

        editor.putString("PHONE_NUMBER", phoneNum);
        editor.putBoolean("SMS_TOGGLE", smsTog);
        editor.apply();
    }

    private SMS getSettings() {
        SMS savedSettings = new SMS();

        SharedPreferences sharedPrefs = getSharedPreferences("CS360InventoryApp", Context.MODE_PRIVATE);

        savedSettings.setPhoneNumber(sharedPrefs.getString("PHONE_NUMBER", ""));
        savedSettings.setToggle(sharedPrefs.getBoolean("SMS_TOGGLE", false));

        return savedSettings;
    }
}
```

In my improvement, I removed the text bar entirely and changed the intended SMS feature to a notification stream. Beyond that, I have the inventory class interact directly with actually creating the notification once an item reaches one or lower. Currently, this notifies a user of a change they've made, but ideally this would be applicable for all devices connected to the same inventory database.

```
 private void upsertItem(Item item) {
        ExecutorService executorService = Executors.newSingleThreadExecutor();
        Handler handler = new Handler(Looper.getMainLooper());

        executorService.execute(()-> {

            String message =
                    String.format(item.getId() == 0 ? "%s was added." : "%s was updated.", item.getItemName());

            if (item.getId() == 0) {
                long id = InventoryDatabaseHelper.getInstance(Inventory.this).add(item);
                item.setId(id);
                items.add(item);
            } else {
                InventoryDatabaseHelper.getInstance(Inventory.this).update(item);

                items.forEach(i -> {
                    if (i.getId() == item.getId()) {
                        i.setItemName(item.getItemName());
                        i.setItemUnit(item.getItemUnit());
                        i.setQuantity(item.getQuantity());

                        if (i.getQuantity() <= 1) {
                            sendNotification(i.getItemName());
                        }
                    }
                });
            }
            handler.post(()-> {
                adapter.notifyDataSetChanged();
                Toast.makeText(Inventory.this, message, Toast.LENGTH_LONG).show();
            });
        });

    }
```
Updating this artifact was extremely difficult and I ran into many challenges, biggest of all being that I had to restart my initial refactoring of the code. Deciding to move away from SMS entirely and use notifications instead both made the enhancements easier to add, but makes the app feel more in line with modern trends in mobile apps.

### Algorithms and Data Structures

The artifact I chose for this enhancement was my final project for CS-320. It is a contact, appointment, and task management app that allows the user to input items of these three types, which are then stored in a hash map to be retrieved later. It also heavily features JUnit testing for the data structure of these object types. I chose to enhance this artifact because when I was originally working on it in February 2026, I struggled immensely to follow client instructions. I had to fix the data structure I used to store each object 3 separate times and misread instructions that stated that the user was meant to be able to input their own id for each object.  Instead my original version, quoted below, generated an id number per each item added. This direction not only failed to follow client instructions, but meant the app didn't properly utilize the hash map, since one of the main benefits to the hash map is ease of retrieving items non-linearly.
```
private int currentIdNum = 0;
	
	public void addTask(String name, String desc) {
		String id = Integer.toString(currentIdNum);
		Task newTask = new Task(id, name, desc);
		taskList.put(id, newTask);
		
		++currentIdNum;
	}
```
My update not only removes the currentIdNum variable and adds a user inputted id parameter, but also includes updates to all JUnit tests with id input in mind. Now the unit tests check for null id and ids over 10 characters long, both of which should be disallowed by the program. Some such tests quoted below:
```
@Test
	void testAddTask() {
		TaskService test = new TaskService();
		String name = "Organize desktop";
		String desc = "Files must be in nested folders";
		String id1 = "0";
		String id2 = "1";
		
				
		test.addTask(id1, name, desc);
		test.addTask(id2, name, desc);
		
		assertTrue(test.getTaskList().size() == 2);
		assertTrue(test.getTaskList().get("0").getTaskName().equals(name));
		assertTrue(test.getTaskList().get("0").getTaskDesc().equals(desc));
		assertTrue(test.getTaskList().get("1").getTaskName().equals(name));
		assertTrue(test.getTaskList().get("1").getTaskDesc().equals(desc));
		
	}
...
@Test
	void testUpdateTask() {
		TaskService test = new TaskService();
		String name = "Organize desktop";
		String desc = "Files must be in nested folders";
		String id = "0";
		
		test.addTask(id, name, desc);
		test.updateName("0", "Organize laptop");
		test.updateDesc("0", "Folders must be ordered by date");
		
		assertTrue(test.getTaskList().get("0").getTaskName().equals("Organize laptop"));
		assertTrue(test.getTaskList().get("0").getTaskDesc().equals("Folders must be ordered by date"));
	}
	
	@Test
	void testAddLongId() {
		TaskService test = new TaskService();
		String name = "Organize desktop";
		String desc = "Files must be in nested folders";
		String id = "00000000000";
		
		assertThrows(IllegalArgumentException.class, () -> {
			test.addTask(id, name, desc);
		});
	}
```
This was a simpler artifact to update, but doing so made me appreciate just how important it is to make sure I understand client instructions and what algorithms are most efficient in the different coding languages. I've gained a much stronger understanding of Java's capabilities and of data structures since then, which I will utilize in the future.

### Databases

For my final enhancement, I returned to my inventory app for the most intensive changes yet. When I originally created this app, I used two different tutorials to figure out how to implement the inventory database and for how to implement a login and registration system. As such, despite using very similar functions, I had them structured entirely differently and even included some code that should have been put inside a helper class in the registration activity. Not only that, but passwords were saved to the database as raw data and there was no failsafe against multiple registered users with the same email address. 
Addressing all of these issues meant creating several structural changes to the program and to the database. The first major change I made was creating a user model, to match the item model used by the inventory database. This meant that the user information could be stored in an object, rather than passed to floating variables. Then, I created a Hasher java class using with two functions from BCrypt: one to generate a hash string from user input and one to validate a plain string against the hash. The hashing function was then used in my registration process to store the hashed version of the password to the database. Since BCrypt's hash function creates an already salted hash and prevents hash matching, I felt this was the best move for this particular update. Then, I created a function within my UserDatabaseHelper class to check for whether an email already existed within the user database. Since there should only ever be one, I wrote the query to grab the first instance of that email, to save as much computing power as possible.
Finally, I rewrote my login function to use my Hasher class's validation method. This function takes the user inputted email, finds it in the database, then runs the validation method comparing the raw password string and the database hashed password. If the email exists in the database and the passwords pass validation, the user is allowed to login.
Shown below are my updated add user, login, and emailExists methods from my UserDatabaseHelper class, all of which are integral for the registration and login processes.
```
public boolean add(User user) {
        SQLiteDatabase db = getReadableDatabase();
        ContentValues values = new ContentValues();

        if (emailExists(user.getUserEmail())) {
            return false;
        }

        values.put(UserTable.COL_NAME, user.getUserName());
        values.put(UserTable.COL_EMAIL, user.getUserEmail());
        values.put(UserTable.COL_PASS, user.getUserPass());
        values.put(UserTable.COL_AUTH, user.getAuthLevel());

        long newRowId = db.insert(UserTable.TABLE, null, values);

        return newRowId != -1;
    }

    public boolean login(String email, String pass) {
        SQLiteDatabase db = getReadableDatabase();

        String[] projection = {
                UserTable.COL_ID,
                UserTable.COL_NAME,
                UserTable.COL_EMAIL,
                UserTable.COL_PASS,
                UserTable.COL_AUTH

        };

        String selection = UserTable.COL_EMAIL + " = ?";
        String[] selectionArgs = {email};

        Cursor cursor = db.query(
                UserTable.TABLE,
                projection,
                selection,
                selectionArgs,
                null,
                null,
                null);

        if(cursor.getCount()>0) {
            cursor.moveToFirst();
            int passIndex = cursor.getColumnIndex(UserTable.COL_PASS);
            String hashPass = cursor.getString(passIndex);
            if (Hasher.verifyPassword(pass, hashPass)) {
                return true;
            }
            else {
                return false;
            }
        } else {
            return false;
        }
    }

    public boolean emailExists(String email) {
        SQLiteDatabase db = getReadableDatabase();
        String query = "SELECT 1 FROM " + UserTable.TABLE + " WHERE " + UserTable.COL_EMAIL
                + " = ? LIMIT 1";
        try (Cursor cursor = db.rawQuery(query, new String[]{email})) {
            return cursor.moveToFirst();
        }
    }
```
As previous stated, figuring these updates out took a lot of work, but taught me a lot about using my databases more effectively and thinking about security issues such as multiple users signing up with the same password and how to manage stored personal data. One problem I encountered was I initially set the gensalt parameter far too high in my Hasher class, which meant the app would use a lot of computing resources trying to generate a hash value, then crashed. Lowering the parameter from 25 to a much more manageable 12 meant that I was still able to use this security feature while not using up more computing resources than an android app is allotted. 
