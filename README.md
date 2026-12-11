# ingeniousmoron.github.io
## Software Engineering ePortfolio
### Introduction

Hello! My name is Cielo Neal (She/Her) and I am an SNHU alumni. I started my journey as a programmer through the SNHU Computer Science program and this GitHub Page serves as my portfolio of growth and final project for the CS-499 course.

## *Table of Content*
1. Professional Self-Assessment
2. Code Review
3. Software Design and Engineering
4. Algorithms and Data Structure
5. Databases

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
