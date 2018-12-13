# Requirements

## Security (1)

R.1.1. The system should require all users of the system to log into the system with a valid user and password

R.1.2. The system may require users to change their passwords on a regular basis

R.1.3. The system may require new passwords to meet certain requirements to be valid.
    
R.1.3.1. Number of characters
    
R.1.3.2. Different types of characters (uppercase, lowercase, numbers, symbols)
    
R.1.3.3. Some number of previous passwords cannot be reused

R.1.4. The user name may require a minimum length

## Privileges (5)

This will be a role-based privilege system. It will contain users, roles, and privileges. Users are related to zero or more roles. Roles are related to zero or more privileges. Privileges allow the use to perform functions in the system. A privilege may be related to zero or more roles. A user has a privilege if related to ANY role that has that privilege. For example, there may be a privilege for creating new users. That privilege may be related to the SystemAdministrative role. Therefore, a user related to the SystemAdministration role will have the privilege to create new users. 

Some functions within the system will be related to privileges. If so, in order to execute that function, the user must have the privilege in at least one of their roles.

R.5.1. The system will support the ability to log in based on a privilege.

R.5.2. The system will support the ability to create, update, and remove for all entities based on a individual privileges by entity. (e.g. adding users will require one privilege while changing users will require a different privilege)

R.5.3. The system will assign privilege to user at login time. User, role, and privilege changes while a user is logged in will not take effect until the user logs out and logs in again.

## Registering visitors for events (10)

R.10.1. All events requiring registration must be entered into the system.

R.10.2. Any persons registering for an event should be entered into the system and related to the event.

R.10.3. When registering for an event, the person's first name, last name, email, phone, and an ok to contact them should be captured.

R.10.4. The system should allow registering a person for an event as a walk-in with pre-registering

R.10.5. After the event has occurred, all registered users should be marked as either attended or not attended

## Pre-qualification for boot camp (15)

R.15.1. The system will provide a function that doesn't require a login to be accessed by the public

R.15.2. The function will allow configuring a set of questions and multiple choice answers with one or more answers.

R.15.3. The system shall allow a multiple choice question to have a single answer or multiple answers.

R.15.4. The system shall require a multiple choice question with multiple correct answers to be answered correctly only if all multiple choice answer are selected.

R.15.5. The system shall allow a question to be true or false.

R.15.6. The system shall allow a questions to have a value represented as a positive integer.

R.15.7. The system shall produce a final score as a percentage based on calculated the total correct answer values divided by the total possible points