# Scenario: A Day in the Life of Elena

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

# Use Cases
* UC1: Elena sets a fitness goal for a metric.
> * [FR1: A fitness goal will have a deadline or time period](https://github.com/ScarLoCodes/CS690-FinalProject/issues/7)
> * [FR2: The user will set a goal for physical activity, hydration, and nutrition.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/8)
* UC2: Elena logs a fitness activity.
> * [FR3: The user will log physical, hydration, and nutritional information.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/9)
> * [FR4: The app will add logged activities to the goals and display the progress to the user](https://github.com/ScarLoCodes/CS690-FinalProject/issues/10)
> * [NR1: Integrity - The user should be able to have persistent data that they can load, save, and delete](https://github.com/ScarLoCodes/CS690-FinalProject/issues/11)
* UC3: Elena Checks her fitness activities
> * [FR5: The UI will have the option to view goals and view the latest activities.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/12)
> * [FR6: The user will be able to view a summary of all goals and activities.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/13)
> * [NR2: Usability - The display will be simple and direct to avoid a cluttered appearance and help the user stay organized.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/14)
* UC4: Elana is reminded to log an activity
> * [FR7: daily reminders to log activities will be sent to the user](https://github.com/ScarLoCodes/CS690-FinalProject/issues/15)
> * [FR8: The user will be able to set, edit, and delete reminders.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/16)
* UC5: Elana gives a fitness activity report to her doctor.
> * [FR9: a report will be saved to a human-readable text file.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/17)
> * [FR10: The User can specify which data to include in the exported summary](https://github.com/ScarLoCodes/CS690-FinalProject/issues/18)

# Constraints

* The UI Must be Console-Based.
* The program will be built with .NET 10, the current version.

# Prioritization

**High Priority:** Core functionality required for the app to log and display activities and goals in a persistent manner. These features make up the MVP.
> * [FR3: The user will log physical, hydration, and nutritional information.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/9)
> * [NR1: Integrity - The user should be able to have persistent data that they can load, save, and delete](https://github.com/ScarLoCodes/CS690-FinalProject/issues/11)
> * [FR6: The user will be able to view a summary of all goals and activities.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/13)

**Medium Priority:** Functionality is that is not critical for logging activities but would greatly improve the usefulness of the app.
> * [FR1: A fitness goal will have a deadline or time period](https://github.com/ScarLoCodes/CS690-FinalProject/issues/7)
> * [FR2: The user will set a goal for physical activity, hydration, and nutrition.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/8)
> * [FR4: The app will add logged activities to the goals and display the progress to the user](https://github.com/ScarLoCodes/CS690-FinalProject/issues/10)
> * [NR2: Usability - The display will be simple and direct to avoid a cluttered appearance and help the user stay organized.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/14)

**Low Priority:** Features that are not necessary for logging and tracking wellness and are less likely to be used often by the user.
> * [FR5: The UI will have the option to view goals and view the latest activities.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/12)
> * [FR7: daily reminders to log activities will be sent to the user](https://github.com/ScarLoCodes/CS690-FinalProject/issues/15)
> * [FR8: The user will be able to set, edit, and delete reminders.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/16)
> * [FR9: a report will be saved to a human-readable text file.](https://github.com/ScarLoCodes/CS690-FinalProject/issues/17)
> * [FR10: The User can specify which data to include in the exported summary](https://github.com/ScarLoCodes/CS690-FinalProject/issues/18)

# Prototype

<img width="1595" height="891" alt="CS690 Final Project Prototype" src="https://github.com/user-attachments/assets/b5794b77-7a45-4a63-a0e2-a032701c7926" />
