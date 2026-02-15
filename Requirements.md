**Scenario: A Day in the Life of Elena**

Morning

Elena starts her day with a glass of water and a 10-minute yoga session. She feels refreshed but wonders, “How often have I done yoga this month? Am I sticking to my goals?”

Shejots downtoday’s activity in her planner, but the pages are already cluttered with notes from unrelated tasks.

Late Morning

While at work, Elena chats with a colleague who mentions their daily hydrationgoal. “I track every glass of water I drink,” they say. Elena smiles, thinkingit’sa great idea, but she knowsshe’dforget tologher intake consistently.

Lunch

At lunch, Elena grabs a salad and skips dessert, trying to stick to her nutrition plan. “Wasn’t I supposed to have more protein today?”shethinks, realizing shedoesn’thavea clear wayto track her meals or macronutrients.

Afternoon

After work, Elena visits her doctor for a routine check-up. The doctor asks about her exercise routine and dietary habits. Elena gives general answers but wishes she had more detailed data to share. “If only I had a system to track everything in one place,” she thinks.

Evening

Back home, Elena reflects on her health goals: exercising regularly, drinking enough water, and eating a balanced diet. “I’m trying my best, but without tracking, it’s hard to see my progress,” she mutters, determined to find a better way to stay on top of her wellness journey.

**Business Requirements**

We will build a wellness tracking app with a simple UI, daily reminders, and report summaries.

**Use Cases**
* UC1: Elena sets a fitness goal for a metric.
> * FR1: A fitness goal will have a deadline or time period.
> * FR#: The user will set a goal for physical activity, hydration, and nutrition.
* UC2: Elena logs a fitness activity.
> * FR2: the app will display and log activities and their metrics
> * FR#: The user will log physical, hydration, and nutritional information.
> * FR#: The app will add logged activities to the goals and display the progress to the user
> * NR#: Integrity - The user should be able to have persistent data that they can load, save, and delete
* UC3: Elena Checks her fitness activities
> * FR3: Build a UI to display all of the fitness activities and metrics Elana tracks.
> * FR#: The UI will have the option to view goals and view the latest activities.
> * FR#: The user will be able to view a summary of all goals and activities.
> * NR1: Usability - The display will be simple and direct to avoid a cluttered appearance and help the user stay organized.
* UC4: Elana is reminded to log an activity
> * FR4: daily reminders to log activities will be sent to the user
> * FR#: The user will be able to set, edit, and delete reminders.
* UC5: Elana gives a fitness activity report to her doctor.
> * FR5: a report will be saved to a human-readable text file.
> * FR#: The User can specify which data to include in the exported summary
