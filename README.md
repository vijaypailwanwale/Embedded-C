# Address Book in C

## Project Overview

A console-based Address Book application written in C.

Features: 1. Create contact 2. Search contact 3. Edit contact 4. Delete
contact 5. List all contacts 6. Save contacts 7. Save and Exit

The program keeps contacts in RAM using an `AddressBook` structure and
uses `contacts.txt` for persistent storage.

## Project Structure

``` text
AddressBook/
├── main.c
├── contact.c
├── contact.h
└── contacts.txt
```

### main.c

The entry point. It creates the `AddressBook`, calls `initialize()`,
displays the menu, reads the user's choice, and calls the required
function.

### contact.h

Contains `MAX_CONTACTS`, structure definitions, and function
declarations.

``` c
typedef struct {
    char name[50];
    char phone[20];
    char email[50];
} Contact;

typedef struct {
    Contact contacts[MAX_CONTACTS];
    int contactCount;
} AddressBook;
```

### contact.c

Contains the implementation of validation, create, search, edit, delete,
list, file loading, file saving, and save-and-exit functions.

### contacts.txt

Persistent storage. Each line is:

``` text
name,phone,email
```

Example:

``` text
Vijay,9876543210,vijay@gmail.com
Rahul,9123456780,rahul@gmail.com
```

# Execution Map

``` text
                         PROGRAM START
                              |
                              v
                           main()
                              |
                              v
                 initialize(&addressBook)
                              |
                              v
                      Open contacts.txt
                              |
                    +---------+---------+
                    |                   |
                 opened              not found
                    |                   |
                    v                   v
               fscanf()          contactCount = 0
                    |
                    v
             Fill contacts[]
                    |
                    v
             Display Main Menu
                    |
                    v
             Read user's choice
                    |
       +------------+-------------+-------------+
       |            |             |             |
       v            v             v             v
    CREATE        SEARCH         EDIT         DELETE
       |            |             |             |
       v            v             v             v
   Validate     Search by      Search name   Search name
    inputs      name/phone/       |             |
       |           email          v             v
       v             |       Select contact   Shift array
 Store in RAM       |             |             |
       |             |             v             v
       +-------------+-------- Validate      decrement
                    |          new data      count
                    |             |
                    +-------------+-------------+
                                  |
                                  v
                              Menu again
                                  |
                    +-------------+-------------+
                    |                           |
                    v                           v
                   LIST                        SAVE
                    |                           |
                    v                           v
              Print contacts              fprintf()
                                                |
                                                v
                                          contacts.txt
                                                |
                                                v
                                            Menu again
                                                |
                                                v
                                              EXIT
                                                |
                                                v
                                         saveAndExit()
                                                |
                                                v
                                       saveContactsToFile()
                                                |
                                                v
                                             exit(0)
                                                |
                                                v
                                         PROGRAM END
```

# How the Program Thinks

There are two important locations for data:

``` text
RAM
 |
 +-- AddressBook
      |
      +-- contacts[]
      +-- contactCount

File
 |
 +-- contacts.txt
```

At startup:

``` text
contacts.txt
     |
   fscanf()
     |
     v
AddressBook in RAM
```

During execution:

``` text
AddressBook in RAM
     |
     +-- create
     +-- search
     +-- edit
     +-- delete
     +-- list
```

When saving:

``` text
AddressBook in RAM
     |
   fprintf()
     |
     v
contacts.txt
```

So the `AddressBook` is the working copy, while `contacts.txt` is
permanent storage.

# main.c Decision Flow

The menu uses `switch`:

``` c
switch (choice)
{
    case 1:
        createContact(&addressBook);
        break;

    case 2:
        searchContact(&addressBook);
        break;

    case 3:
        editContact(&addressBook);
        break;

    case 4:
        deleteContact(&addressBook);
        break;

    case 5:
        listContacts(&addressBook);
        break;

    case 6:
        saveContactsToFile(&addressBook);
        break;

    case 7:
        saveAndExit(&addressBook);
        break;
}
```

`main.c` mainly decides **WHAT operation the user wants**.

`contact.c` implements **HOW that operation is performed**.

# Create Contact Flow

``` text
createContact()
      |
      v
Address book full?
   /        yes        no
 |           |
return       v
        Read name
            |
        read_name()
            |
       valid?
       /         no      yes
     |        |
  retry      v
          Read phone
              |
          read_phone()
              |
           valid?
              |
              v
          Read email
              |
          read_email()
              |
           valid?
              |
              v
       Store in contacts[]
              |
              v
       contactCount++
```

The create operation gives the user **three attempts for each field**.

## Name validation

`read_name()` checks:

-   not empty
-   only alphabets and spaces
-   maximum three spaces
-   duplicate name is not allowed

## Phone validation

`read_phone()` checks:

-   exactly 10 digits
-   only numeric characters
-   duplicate phone number is not allowed

## Email validation

`read_email()` checks:

-   not empty
-   contains `@`
-   `@` is not the first character
-   no second `@`
-   contains `.` after `@`
-   something exists after `.`
-   duplicate email is not allowed

# Search Flow

`searchContact()` asks the user what field to search:

``` text
1 -> Name
2 -> Phone
3 -> Email
```

It then calls:

``` c
search_disp(...)
```

`search_disp()` loops through all valid contacts and uses `strstr()`.

Example:

``` text
Stored: Vijay Pailwanwale
Search: Vijay
```

This matches because `Vijay` occurs inside the stored name.

## Why matchIndex\[\] is used

Suppose:

``` text
contacts[0] -> Amit
contacts[1] -> Vijay
contacts[2] -> Vijay Kumar
contacts[3] -> Rahul
```

Searching `Vijay` displays:

``` text
Sr.no  Name
2      Vijay
3      Vijay Kumar
```

Internally:

``` text
matchIndex[0] = 1
matchIndex[1] = 2
```

The displayed serial number and actual array index are different:

``` text
Displayed Sr.no     Array index
       2                 1
       3                 2
```

`matchIndex[]` allows edit/delete to convert the search result into the
actual array position.

# Edit Flow

``` text
editContact()
      |
      v
Search by name
      |
      v
How many matches?
   /       |         0        1       many
  |        |         |
return   select     ask user
           |        which Sr.no
           |           |
           +-----------+
                 |
                 v
          selectedIndex
                 |
                 v
          Read new name
                 |
          validate with
          editIndex
                 |
                 v
          Read new phone
                 |
          validate with
          editIndex
                 |
                 v
          Read new email
                 |
          validate with
          editIndex
                 |
                 v
          Update contact
```

The `editIndex` is important for duplicate checking.

Example:

``` text
Vijay currently has:
phone = 9876543210
```

While editing Vijay, he should be allowed to keep:

``` text
9876543210
```

Therefore validation skips the contact currently being edited:

``` c
if (i != editIndex)
```

Without this, the program would incorrectly say that the contact's own
phone/email already exists.

# Delete Flow

Deleting an array element requires shifting later elements.

Example:

``` text
Before:

0 -> Amit
1 -> Vijay
2 -> Rahul
3 -> Kiran
```

Delete index 1:

``` text
contacts[1] = contacts[2];
contacts[2] = contacts[3];
```

Result:

``` text
0 -> Amit
1 -> Rahul
2 -> Kiran
```

The number of valid contacts must then be reduced:

``` c
contactCount--;
```

**Current code note:** your `deleteContact()` still needs this final
`contactCount--` step and the correct shift boundary. It also needs
multiple-match selection if several names match.

# File Handling

## Opening a file

``` c
FILE *fptr;

fptr = fopen("contacts.txt", "r");
```

`fptr` is a file pointer. It represents the opened file stream used by
C's file functions.

Modes:

``` text
"r" -> read
"w" -> write/overwrite
"a" -> append
```

## Reading

Initialization uses:

``` c
fscanf()
```

For:

``` text
Vijay,9876543210,vijay@gmail.com
```

this format:

``` c
"%[^,],%[^,],%[^\n]\n"
```

means:

``` text
%[^,]    read until comma -> name
,        comma separator
%[^,]    read until comma -> phone
,        comma separator
%[^\n]  read until newline -> email
\n       move past newline
```

The loop continues while all three fields are successfully read.

## Writing

Saving uses:

``` c
fprintf(fptr, "%s,%s,%s\n",
        addressBook->contacts[i].name,
        addressBook->contacts[i].phone,
        addressBook->contacts[i].email);
```

This converts the in-memory contact into a line in `contacts.txt`.

## Closing

Always close the file:

``` c
fclose(fptr);
```

# Save and Exit

``` c
void saveAndExit(AddressBook *addressBook)
{
    saveContactsToFile(addressBook);
    printf("Contacts saved. Exiting...\n");
    exit(0);
}
```

Flow:

``` text
saveAndExit()
      |
      v
saveContactsToFile()
      |
      v
contacts.txt updated
      |
      v
exit(0)
      |
      v
program terminates
```

`exit(0)` terminates the entire program. `0` conventionally indicates
normal/successful termination.

# Compile and Run

From the project directory:

``` bash
gcc -Wall -Wextra -g main.c contact.c -o main
```

Then:

``` bash
./main
```

The program runs in the terminal.

# Example Test

Start:

``` text
./main
```

Choose:

``` text
1
```

Create:

``` text
Name: Vijay
Phone: 9876543210
Email: vijay@gmail.com
```

Then choose:

``` text
5
```

to list contacts.

Choose:

``` text
6
```

to save.

You can inspect the file:

``` bash
cat contacts.txt
```

You should see:

``` text
Vijay,9876543210,vijay@gmail.com
```

Then restart:

``` bash
./main
```

Choose:

``` text
5
```

If `initialize()` is working correctly, the saved contact appears again.

This proves:

``` text
contacts.txt
     |
     v
initialize()
     |
     v
AddressBook
     |
     v
user operations
     |
     v
saveContactsToFile()
     |
     v
contacts.txt
```

# C Concepts Practiced

This project covers:

-   structures
-   arrays
-   pointers
-   `->` operator
-   strings
-   string functions
-   character validation
-   functions
-   function declarations
-   file pointers
-   `fopen()`
-   `fscanf()`
-   `fprintf()`
-   `fclose()`
-   `exit()`
-   searching
-   array shifting
-   input validation

# Developer Mental Model

Think of the project as four layers:

``` text
                 USER
                   |
                   v
                main.c
              "WHAT?"
                   |
                   v
              contact.c
              "HOW?"
                   |
          +--------+--------+
          |                 |
          v                 v
      AddressBook       contacts.txt
        (RAM)             (File)
          |                 |
       working           permanent
        data               data
```

`main.c` controls the application.

`contact.c` contains the business logic.

`contact.h` defines the interface shared by the files.

`AddressBook` stores the current working data.

`contacts.txt` provides persistent storage.

## One-line summary

**The program loads contacts from `contacts.txt` into an `AddressBook`
structure, performs create/search/edit/delete/list operations in memory,
and writes the updated contacts back to `contacts.txt` when the user
saves or exits.**
