# Biruktawit-s-new-repo

This is my first GitHub repository for the Software Engineering lab.
I am learning version control using git.
@startuml

start

:Open login page;

:Enter username and password;

:Validate credentials;

if (Are credentials correct?) then (Yes)
  :Access dashboard;
else (No)
  :Display error message;
  :Try again;
endif

stop

@enduml
