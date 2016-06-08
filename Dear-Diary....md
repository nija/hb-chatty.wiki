# 20160607
Dear Diary,   
I got stressed while thinking about Career Day, and coded up a small feature to reduce my anxiety. Now the bot can display a plot summary of a movie given the title. We're technically in code freeze...

# 20160608
Dear Diary,   
Today is Career Day. It's like speed dating but with companies.  

# 20160607
Dear Diary,   
I got stressed while thinking about Career Day, and coded up a small feature to reduce my anxiety.   
Now the bot can display a plot summary of a movie given the title. 

# 20160606
Dear Diary,   
I started making all the stuff responsive. The site is now usable on mobile! I then started making another bot and realized I needed a timer class, which I then built but did not incorporate into the main project.

# 20160605
Dear Diary,   
I refactored the Listener class and the chat bot class.

# 20160603
Dear Diary,   
I continued making things pretty by Bootstapping all the things! I also added a visual elements to show the users in the room.

# 20160602
Dear Diary,   
I started making things pretty by Bootstapping all the things!

# 20160601
Dear Diary,   
Today I switched to a more accurate weather api (Wunderground) and fixed a bug in how users are added to rooms. It's feature complete! I celebrated by eating fancy cheese and crackers, drinking apricot cider, and learning about threads!

# 20160531
Dear Diary,   
Today I finished integrating the listener, added the story feature to the bot, refactored a bunch of code, and generally made things better.

# 20160530
Dear Diary,   
Today I delved into why exactly I was getting a weird timeout issue. It turns out the development server that ships with Flask in a single process server, and was waiting on one response to complete the second response. I worked around the issue by setting my app to have more than one process. It was not a well-documented fix.

# 20160526
Dear Diary,   
Today I integrated the one-way event bus into my main program and managed to throughly break my server with a strange time-out.

# 20160526
Dear Diary,   
Today I fleshed out proof-of-concept event bus and listener, and wrote basic tests for all the components.

# 20160525
Dear Diary,   
Today I plunged into writing the event bus and listener. I have a basic proof of concept that I need to flesh out and integrate.

# 20160524
Dear Diary,   
Toady I worked more on test coverage.

# 20160524   
Dear Diary,   
Today I wrestled with Flask's testing framework. While I did manage to get my code up to 68% coverage, I'm unhappy with the depth of my current understanding of the design of the Flask session model. I feel that there's intricacies that I want to understand more, and, until then, seeing my test code will continue to leave me with a grumpy offendedness.
Today we had a lecture on runtime and big-O notation. I want to rewrite prior assignments to make them more optimized!

# 20160523   
Dear Diary,   
Today I added skeleton code for an artisanal chat bot, and wrote more unit tests.

# 20160520   
Dear Diary,   
MVP complete! Celebration time!

# 20160519   
Dear Diary,
Today I started looking at Javascript polling and web sockets. I decided against web sockets because, although they'd be fun, I want to add a chat bot first.

# 20160518   
Dear Diary,
I refactored all the things today! This is making everything so much nicer.

# 20160517
Dear Diary,
I figured out my JSON serialization was flawed and fixed that. I also modified my python Message class to be far simpler for the API and the Javascript front-end. I gave thanks to the tech deities that I did not have to use XML because XML is even crazier than JSON. Next up is refactoring and moving all the test code into tests.py so coveralls will know about it, and researching Javascript polling and/or web sockets.   

# 20160516   
Dear Diary,
I started tackling the front-end Javascript code and got a few event handlers working. I'm having a really weird issue reading JSON objects in Javascript. I feel frustrated, and like I need more sleep.   

# 20160513   
Dear Diary,
I finished almost all the API routes today! Also, I realized I wanted more routes than I had initially planned on, so I implemented those too.   

# 20160512   
Dear Diary,
Flask tried to outsmart me, but I squashed those bugs hard today. Data model/ORM is done and restarts won't clobber the database now. One API route down, five more API routes to go before I can declare partial victory...   
P.S. I occurs to me I should try writing these diary entries in the mornings and not at the end of the day when I'm loopy and my brain has melted.   

# 20160511
Dear Diary,  
Today I finished testing the ORM, all the data relationships, and wrote a janky test function which worked surprisingly well. I started working on the second API route, and had to retrace my steps because the code I moved from my POC file to their respective places in my project did not work as expected. I am convinced Flask is trying to kill me, as it is creating two entries in my database for one instance. Note that this behavior does not appear with my janky test function in model.py...  
- TODO: Move tests into a big-girl test harness in tests.py so coveralls can grok them

# 20160510
Dear Diary,  
Today I worked on the data model and ORM (Object Relational Mapping), and the relationships between my tables. To be less intimidated, I created a POC project and started coding a baby version of my ORM. I ended my day tired and content, with 4 of my 5 classes/tables and their relationships working.

# 20160509
Dear Diary,  
Today I mostly worked on my data model and bits of the front-end. At the end of the class day, I felt overwhelmed and discouraged. My mentor, Phil, was amazing and got me thinking about coding up APIs and showed me a much better way to break up the project. We also coded up my first basic API route, and it worked! I also rethought through the front-end and abandoned my previous approach in favor of a more modular one. At the end of the day, I felt motivated.

# 20160507
Dear Diary,  
Today, I set up the skeleton of my project, TravisCI, and Coveralls, and wrote my landing page route test. I feel accomplished!
