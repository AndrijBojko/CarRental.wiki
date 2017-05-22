
* Situation: I had to start individual project.
* Task: Come up with project idea.
* Action: I looked through the list of standard themes in internet where i saw the car rental system, and as I recently rented a car and had a few problems with it during registration, I decided to develop such system.
* Result: Idea of the project.

* Situation: Not enough time to implement full system.
* Task: Cut down the functionality of system.
* Action: I realized that it`s not enough time to develop all parts of the system, and decided to implement only management part for managers
* Result: Car rental **management** system.

Situation: Application needs data access layer and repository patter is popular for data access.
Task: create DAL and make use of Repository/UnitOfWork pattern in the project.
Action: Went on the internet and read about repository pattern. Using only repositories would be sufficient enough for the task, but using the 'lite' version of unit of work would reduce code and make it more efficient.
Result: Data is accessed thought UnitOfWork/Repositories.
Situation: Application needs user interface to interact with.
Task: Create UI by using WPF or Window Forms.
Action: I know neither of those, so i went with WPF. Thought because it's newer and has more feature it would be easier to learn/use, i was wrong. Reworked my UI couple of times and now i'm afraid that it has a lot of unnecessary code/visuals.
Result: Easy to use interface made with WPF.
Situation: User needs to see the data he's working with.
Task: Represent data from database.
Action: Initially made a tab for each table(books/members/borrowed), but after using it it felt really uncomfortable and code\visual was duplicated. Reworked it into 1 window with 1 table but different 'Action forms', yet code felt weird anyway, but there was no time left for further improvements.
Result: Data is presented in a table format.
Situation: In order to have a correct data in database, application must validate values it is putting into database.
Task: Validate user's input.
Action: At first WPF's way of validation wasn't working, so i had to do it manually thought textbox\button events. It worked but code looked really horrible,deadline was near so i left it as it is. Gladly, day before deadline i tried WPF's validation once more, and now it worked for some reason. Deleted all my 'manual' validation and replaced it with WPF's.
Result: Validation system that can be improved and changed easily.
Situation: Application need a server address to function, installing it with pre-defined address will make it useless.
Task: Ask for database location during installation.
Action: Looked up guides on internet, and visual studio installer looked good enough. For some reason build time for setup was 10-20 minutes, and asking for server address in the installation setup proved to be more difficult than i expected. Eventually i made it possible thought reflection and installation class, but i wasted a lot of time on a thing that wasn't even required.
Result: Installation setup that asks for server address.