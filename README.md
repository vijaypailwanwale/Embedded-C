# Address Book - C
We need to develop a that savecontacts function and exit and files 
I don't have any idea about file handling learn and implement this function like we discusse as devlopers 
how to run this and check how its working 

Yes. Your function is mostly correct; the main issue is the formatting of the table. You have extra | characters and inconsistent spacing.

I would write it like this:

void listContacts(AddressBook *addresslist)
{
    printf("\n---------------------------------------------------------------\n");
    printf("| %-5s | %-20s | %-12s | %-30s |\n",
           "Sr.no", "Name", "Phone", "Email");
    printf("---------------------------------------------------------------\n");

    for (int i = 0; i < addresslist->contactCount; i++)
    {
        printf("| %-5d | %-20.20s | %-12.12s | %-30.30s |\n",
               i + 1,
               addresslist->contacts[i].name,
               addresslist->contacts[i].phone,
               addresslist->contacts[i].email);
    }

    printf("---------------------------------------------------------------\n");
}
What changed?

Your original:

printf("|%5.4d| |%20.20s| |%12.12s| |%30.30s|\n",

has unnecessary | |:

|  1| |Vijay| |987...| |vijay@gmail.com|

Instead:

printf("| %-5d | %-20.20s | %-12.12s | %-30.30s |\n",

gives:

---------------------------------------------------------------
| Sr.no | Name                 | Phone        | Email                          |
---------------------------------------------------------------
| 1     | Vijay                | 9876543210   | vijay@gmail.com                |
| 2     | Rahul                | 9123456780   | rahul@gmail.com                |
---------------------------------------------------------------
One important point

I changed:

%5.4d

to:

%-5d

because:

%5d → minimum width 5, right aligned
%-5d → minimum width 5, left aligned
.4 for an integer means minimum number of digits, which you don't need here.

For your table, %-5d is cleaner.

void listContacts(AddressBook *addresslist)
{
    printf("---------------------------------------------------------------");
    printf("\n|%-5s|%-20.20s |%-12.20s| |%-30.30s|\n", "Sr.no","Name", "Phone", "Email");
    printf("----------------------------------------------------------------\n");

    for(int i = 0; i < addresslist->contactCount; i++)
    {
        printf("|%-5s|%-20.20s |%-12.20s| |%-30.30s|\n", i + 1, addresslist->contacts[i].name, addresslist->contacts[i].phone, addresslist->contacts[i].email);
    }

    printf("----------------------------------------------------------------");
}contact.c:171:21: warning: format ‘%s’ expects argument of type ‘char *’, but argument 2 has type ‘int’ [-Wformat=]
  171 |         printf("|%-5s|%-20.20s |%-12.20s| |%-30.30s|\n", i + 1, addresslist->contacts[i].name, addresslist->contacts[i].phone, addresslist->contacts[i].email);
      |                  ~~~^                                    ~~~~~
      |                     |                                      |
      |                     char *                                 int
      |                  %-5d
@vijaypailwanwale ➜ /workspaces/AddressBook- (main) $ 

Exactly — the compiler is telling you the problem correctly. 👍

The problem is this part:

printf("|%-5s|%-20.20s |%-12.20s| |%-30.30s|\n",
       i + 1,
       addresslist->contacts[i].name,
       addresslist->contacts[i].phone,
       addresslist->contacts[i].email);

You used %s for i + 1, but i + 1 is an integer.

%s vs %d
%s   → string (char *)
%d   → integer (int)

So:

i + 1

must use:

%d
Correct function
void listContacts(AddressBook *addresslist)
{
    printf("---------------------------------------------------------------\n");

    printf("|%-5s|%-20.20s|%-12.12s|%-30.30s|\n",
           "Sr.no",
           "Name",
           "Phone",
           "Email");

    printf("---------------------------------------------------------------\n");

    for (int i = 0; i < addresslist->contactCount; i++)
    {
        printf("|%-5d|%-20.20s|%-12.12s|%-30.30s|\n",
               i + 1,
               addresslist->contacts[i].name,
               addresslist->contacts[i].phone,
               addresslist->contacts[i].email);
    }

    printf("---------------------------------------------------------------\n");
}
Why this works

Look at the format string:

"|%-5d|%-20.20s|%-12.12s|%-30.30s|\n"

There are four values, so there are four format specifiers:

Format	Value	Meaning
%-5d	i + 1	integer, width 5
%-20.20s	name	string, width 20
%-12.12s	phone	string, width 12
%-30.30s	email	string, width 30

So:

%-5d

is for:

i + 1

while:

%-20.20s

is for:

addresslist->contacts[i].name
One small correction in your version

You had:

%-12.20s

for phone.

That means:

minimum width = 12
maximum characters = 20

But your phone field is only 20 characters in the structure, while normally you want to display around 12 characters.

So use:

%-12.12s

Similarly:

%-30.30s

for email.

Your compiler warning will disappear once %s is changed to %d for i + 1.

#include "contact.h"
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>
#include <string.h>


void clear_buffer()
{
    char ch;
    while ((ch=getchar()) !='\n' && ch != EOF );
    
}

int read_name(char temp_name[],int size,AddressBook *create,int editIndex)
{
    int space = 0;

    temp_name[strcspn(temp_name, "\n")] = '\0';

    if (strlen(temp_name) == 0)
    {
        printf("Name cannot be empty.\n");
        return 0;
    }

    for (int i = 0; temp_name[i] != '\0'; i++)
    {
        if (isalpha((unsigned char)temp_name[i]))
        {
            continue;
        }
        else if (temp_name[i] == ' ')
        {
            space++;

            if (space > 3)
            {
                printf("Too many spaces. Try again.\n");
                return 0;
            }
        }
        else
        {
            printf("Name should contain only "
                   "alphabets and spaces.\n");
            return 0;
        }
    }

    for (int i = 0; i < create->contactCount; i++)
    {
        if (i != editIndex)
        {
            if (strcmp(temp_name,
                       create->contacts[i].name) == 0)
            {
                printf("Name already exists. "
                       "Please enter a different name.\n");

                return 0;
            }
        }
    }

    return 1;
}

int read_phone(char temp_phone[],int size,AddressBook *create,int editIndex)
{
    temp_phone[strcspn(temp_phone, "\n")] = '\0';

    if (strlen(temp_phone) != 10)
    {
        printf("Invalid phone number. "
               "Please enter a 10-digit number.\n");

        return 0;
    }

    for (int i = 0; temp_phone[i] != '\0'; i++)
    {
        if (!isdigit((unsigned char)temp_phone[i]))
        {
            printf("Phone number should contain "
                   "only digits.\n");

            return 0;
        }
    }

    for (int i = 0; i < create->contactCount; i++)
    {
        if (i != editIndex)
        {
            if (strcmp(temp_phone,
                       create->contacts[i].phone) == 0)
            {
                printf("Phone number already exists. "
                       "Please enter a different number.\n");

                return 0;
            }
        }
    }

    return 1;
}

int read_email(char temp_email[],int size,AddressBook *create,int editIndex)
{
    char *at;
    char *dot;

    temp_email[strcspn(temp_email, "\n")] = '\0';

    if (strlen(temp_email) == 0)
    {
        printf("Email cannot be empty.\n");
        return 0;
    }

    at = strchr(temp_email, '@');

    if (at == NULL || at == temp_email)
    {
        printf("Invalid Email ID.\n");
        return 0;
    }

    if (strchr(at + 1, '@') != NULL)
    {
        printf("Invalid Email ID.\n");
        return 0;
    }

    dot = strchr(at + 1, '.');

    if (dot == NULL || *(dot + 1) == '\0')
    {
        printf("Invalid Email ID.\n");
        return 0;
    }

    for (int i = 0; i < create->contactCount; i++)
    {
        if (i != editIndex)
        {
            if (strcmp(temp_email,
                       create->contacts[i].email) == 0)
            {
                printf("Email ID already exists. "
                       "Please enter a different Email ID.\n");

                return 0;
            }
        }
    }

    return 1;
}

void listContacts(AddressBook *addresslist)
{
    printf("----------------------------------------------------------------------------");
    printf("\n|%-5s|%-20.20s |%-12.20s| |%-30.30s|\n", "Sr.no","Name", "Phone", "Email");
    printf("-----------------------------------------------------------------------------\n");

    for(int i = 0; i < addresslist->contactCount; i++)
    {
        printf("|%-5d|%-20.20s |%-12.20s| |%-30.30s|\n", i + 1, addresslist->contacts[i].name, addresslist->contacts[i].phone, addresslist->contacts[i].email);
    }

    printf("----------------------------------------------------------------------------");
}

void createContact(AddressBook *create)
{
    char temp_name[50];
    char temp_phone[20];
    char temp_email[50];

    int attempts;

    if (create->contactCount >= MAX_CONTACTS)
    {
        printf("Address book is full.\n");
        return;
    }

    // ---------------- NAME ---------------- 

    attempts = 0;

    while (attempts < 3)
    {
        printf("Enter name: ");

        fgets(temp_name, sizeof(temp_name), stdin);

        if (read_name(temp_name, sizeof(temp_name), create, -1))
        {
            break;
        }

        attempts++;

        printf("Attempts remaining: %d\n", 3 - attempts);
    }

    if (attempts == 3)
    {
        printf("Too many invalid attempts. Contact not created.\n");
        return;
    }


    // ---------------- PHONE ---------------- 

    attempts = 0;

    while (attempts < 3)
    {
        printf("Enter phone number: ");

        fgets(temp_phone, sizeof(temp_phone), stdin);

        if (read_phone(temp_phone, sizeof(temp_phone), create, -1))
        {
            break;
        }

        attempts++;

        printf("Attempts remaining: %d\n", 3 - attempts);
    }

    if (attempts == 3)
    {
        printf("Too many invalid attempts. Contact not created.\n");
        return;
    }


    // ---------------- EMAIL ----------------

    attempts = 0;

    while (attempts < 3)
    {
        printf("Enter email: ");

        fgets(temp_email, sizeof(temp_email), stdin);

        if (read_email(temp_email, sizeof(temp_email), create, -1))
        {
            break;
        }

        attempts++;

        printf("Attempts remaining: %d\n", 3 - attempts);
    }

    if (attempts == 3)
    {
        printf("Too many invalid attempts. Contact not created.\n");
        return;
    }


    //---------------- STORE CONTACT ---------------- 

    int index = create->contactCount;

    strcpy(create->contacts[index].name, temp_name);
    strcpy(create->contacts[index].phone, temp_phone);
    strcpy(create->contacts[index].email, temp_email);

    create->contactCount++;

    printf("Contact created successfully.\n");
}

int search_disp(AddressBook *book,char string[],int size,int op,int matchIndex[])
{
    int found = 0;

    printf("-------------------------------------------------------------------------\n");
    printf("|%-5.5s|%-20.20s|%-12.12s|%-30.30s|\n","Sr.no", "Name", "Phone", "Email");
    printf("-------------------------------------------------------------------------\n");

    for (int i = 0; i < book->contactCount; i++)
    {
        int match = 0;

        if (op == 1)
        {
            if (strstr(book->contacts[i].name, string) != NULL)
                match = 1;
        }
        else if (op == 2)
        {
            if (strstr(book->contacts[i].phone, string) != NULL)
                match = 1;
        }
        else if (op == 3)
        {
            if (strstr(book->contacts[i].email, string) != NULL)
                match = 1;
        }

        if (match)
        {
            printf("|%-5d|%-20.20s|%-12.12s|%-30.30s|\n",
                   i + 1,
                   book->contacts[i].name,
                   book->contacts[i].phone,
                   book->contacts[i].email);

            matchIndex[found] = i;

            found++;
        }
    }

    printf("-------------------------------------------------------------------------\n");

    if (found == 0)
    {
        printf("Contact not found.\n");
    }

    return found;
}

void searchContact(AddressBook *search)
{
    int op;
    char temp[50];
    //just bcz serch display function needs this input parameter 
    int matchIndex[MAX_CONTACTS];

    printf("\nSelect the option to search by\n");
    printf("1. Search by Name\n");
    printf("2. Search by Phone no\n");
    printf("3. Search by Email id\n");

    printf("Enter option: ");
    scanf("%d", &op);

    clear_buffer();

    if (op < 1 || op > 3)
    {
        printf("Invalid option.\n");
        return;
    }

    printf("Enter the search string: ");

    fgets(temp, sizeof(temp), stdin);

    temp[strcspn(temp, "\n")] = '\0';

    search_disp(search,temp,sizeof(temp),op,matchIndex);
}

void editContact(AddressBook *edit)
{
    char name[50];

    int matchIndex[MAX_CONTACTS];

    printf("Enter the name to search: ");

    fgets(name, sizeof(name), stdin);

    name[strcspn(name, "\n")] = '\0';

    int found = search_disp(edit,name,sizeof(name),1,matchIndex);

    if (found == 0)
    {
        return;
    }

    int selectedIndex;

    // Only one result 

    if (found == 1)
    {
        selectedIndex = matchIndex[0];
    }

    // Multiple results 
    else
    {
        int choice;

        printf("\nMultiple contacts found.\n");
        printf("Enter Sr.no of contact to edit: ");

        scanf("%d", &choice);

        clear_buffer();

        selectedIndex = -1;


        for (int i = 0; i < found; i++)
        {
            if (matchIndex[i] == choice - 1)
            {
                selectedIndex = matchIndex[i];
                break;
            }
        }


        if (selectedIndex == -1)
        {
            printf("Invalid selection.\n");
            return;
        }
    }

    //Show selected contact

    printf("\nSelected Contact:\n");

    printf("Name  : %s\n",edit->contacts[selectedIndex].name);

    printf("Phone : %s\n",edit->contacts[selectedIndex].phone);

    printf("Email : %s\n",edit->contacts[selectedIndex].email);

    char temp_name[50];
    char temp_phone[20];
    char temp_email[50];


    // New name 

    printf("\nEnter new name: ");

    fgets(temp_name,sizeof(temp_name),stdin);

    if (!read_name(temp_name,sizeof(temp_name),edit,selectedIndex))
    {
        printf("Invalid name. Edit cancelled.\n");
        return;
    }


    // New phone

    printf("Enter new phone: ");

    fgets(temp_phone,sizeof(temp_phone),stdin);

    if (!read_phone(temp_phone,sizeof(temp_phone),edit,selectedIndex))
    {
        printf("Invalid phone. Edit cancelled.\n");
        return;
    }


    // New email

    printf("Enter new email: ");

    fgets(temp_email,sizeof(temp_email),stdin);

    if (!read_email(temp_email,sizeof(temp_email),edit,selectedIndex))
    {
        printf("Invalid email. Edit cancelled.\n");
        return;
    }

    // All valid -> update

    strcpy(edit->contacts[selectedIndex].name,temp_name);

    strcpy(edit->contacts[selectedIndex].phone,temp_phone);

    strcpy(edit->contacts[selectedIndex].email,temp_email);

    printf("\nContact updated successfully.\n");
}

void deleteContact(AddressBook *delete)
{
      char name[50];

    int matchIndex[MAX_CONTACTS];

    printf("Enter the name to search: ");

    fgets(name, sizeof(name), stdin);

    name[strcspn(name, "\n")] = '\0';

    int found = search_disp(delete,name,sizeof(name),1,matchIndex);

    if (found == 0)
    {
        printf("Contact not found ");
        return;
    }

    int selectedIndex;

    // Only one result 

    if (found == 1)
    {
        selectedIndex = matchIndex[0];

        for(int i = selectedIndex; i < delete->contactCount -2 ; i++)
        {
            delete->contacts[i] = delete->contacts[i+1];
        }
    }
}

void initialize(AddressBook *addressBook)
{
    FILE *fptr;

    fptr = fopen("contacts.txt", "r");

    if (fptr == NULL)
    {
        addressBook->contactCount = 0;
        return;
    }

    addressBook->contactCount = 0;

  while (addressBook->contactCount < MAX_CONTACTS && fscanf(fptr, "%[^,],%[^,],%[^\n]\n",
              addressBook->contacts[addressBook->contactCount].name,
              addressBook->contacts[addressBook->contactCount].phone,
              addressBook->contacts[addressBook->contactCount].email) == 3)
{
    addressBook->contactCount++;
}

    fclose(fptr);
}

void saveContactsToFile(AddressBook *addressBook)
{
    FILE *fptr;

    fptr = fopen("contacts.txt", "w");

    if (fptr == NULL)
    {
        printf("Unable to open contacts.txt\n");
        return;
    }

    for (int i = 0; i < addressBook->contactCount; i++)
    {
        fprintf(fptr, "%s,%s,%s\n",addressBook->contacts[i].name,addressBook->contacts[i].phone,addressBook->contacts[i].email);
    }

    fclose(fptr);
}

void saveAndExit(AddressBook *addressBook)
{
    saveContactsToFile(addressBook);
    printf("Contacts saved. Exiting...\n");
    exit(0);
}

above is contact.c file 


#ifndef CONTACT_H

#define CONTACT_H

#define MAX_CONTACTS 100

typedef struct {

    char name[50];

    char phone[20];

    char email[50];

} Contact;

typedef struct {

    Contact contacts[MAX_CONTACTS];

    int contactCount;

} AddressBook;

typedef struct

{

    int found;

    int index;

} SearchResult;

void createContact(AddressBook *addressBook);

void searchContact(AddressBook *addressBook);

void editContact(AddressBook *addressBook);

void deleteContact(AddressBook *addressBook);

void listContacts(AddressBook *addressBook);

void initialize(AddressBook *addressBook);

void saveContactsToFile(AddressBook *addressBook);

void saveAndExit(AddressBook *addressBook);

#endif
conatct.h file 
#include <stdio.h>
#include <stdlib.h>
#include "contact.h"

int main()
 {
    int choice;
    AddressBook addressBook;
    initialize(&addressBook); // Initialize the address book

    do {
        printf("\nAddress Book Menu:\n");
        printf("1. Create contact\n");
        printf("2. Search contact\n");
        printf("3. Edit contact\n");
        printf("4. Delete contact\n");
        printf("5. List all contacts\n");
        printf("6. save contact\n");
        printf("7. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        
        switch (choice) {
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
            default:
                printf("Invalid choice. Please try again.\n");
        }
    } while (1);
    
       return 0;
}
mian .c file and we also have conatct.txt file now create or give me read me file for this proejct and that map of connaction how it ecutes withlike how deciaiosn and how it works 

Analysis errored
import pypandoc

readme = r"""# Address Book in C

## 1. Project Overview

This project is a **console-based Address Book application written in C**.

It allows the user to:

1. Create a contact
2. Search a contact
3. Edit a contact
4. Delete a contact
5. List all contacts
6. Save contacts to a file
7. Save and exit

The project also uses **file handling** so that contacts can be stored in `contacts.txt` and loaded again when the program starts.

---

# 2. Project Files

```text
AddressBook/
│
├── main.c
├── contact.c
├── contact.h
└── contacts.txt
main.c

This is the entry point of the program.

It:

creates the AddressBook object
calls initialize()
displays the menu
reads the user's choice
decides which operation to execute
contact.h

This is the header file.

It contains:

structure definitions
MAX_CONTACTS
function declarations

Main structures:

typedef struct {
    char name[50];
    char phone[20];
    char email[50];
} Contact;

A Contact represents one person.

typedef struct {
    Contact contacts[MAX_CONTACTS];
    int contactCount;
} AddressBook;

An AddressBook contains:

contacts[]    -> array containing all contacts
contactCount  -> number of valid contacts
contact.c

This contains the actual implementation of the functions declared in contact.h.

It contains:

input validation
create
search
edit
delete
list
file loading
file saving
save and exit
contacts.txt

This is the persistent storage file.

Each contact is stored as:

name,phone,email

Example:

Vijay,9876543210,vijay@gmail.com
Rahul,9123456780,rahul@gmail.com
3. High-Level Execution Flow

The overall execution is:

                    PROGRAM START
                         |
                         v
                      main()
                         |
                         v
              initialize(&addressBook)
                         |
                         v
                Read contacts.txt
                         |
                         v
              Fill AddressBook array
                         |
                         v
                 Display Main Menu
                         |
                         v
                  User enters choice
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
     choice 1         choice 2         choice 3
     Create           Search            Edit
        |                |                |
        +----------------+----------------+
                         |
                         v
                  Display Main Menu
                         |
                  ... repeat ...
                         |
             +-----------+-----------+
             |                       |
             v                       v
         choice 6                choice 7
       Save contacts          Save and Exit
             |                       |
             v                       v
       contacts.txt          saveContactsToFile()
                                     |
                                     v
                                  exit(0)
4. Program Starts — main()

Execution begins from:

int main()

First:

AddressBook addressBook;

This creates the address book in memory.

Conceptually:

addressBook
     |
     +---- contacts[0]
     +---- contacts[1]
     +---- contacts[2]
     +---- ...
     +---- contacts[99]
     |
     +---- contactCount

Then:

initialize(&addressBook);

The & operator passes the address of addressBook.

Therefore initialize() can modify the original structure.

5. Initialization — Loading the File

The first important decision is inside:

initialize(&addressBook);

The function opens:

fopen("contacts.txt", "r");

"r" means read mode.

Flow:

initialize()
     |
     v
fopen("contacts.txt", "r")
     |
     +---- file opened successfully
     |              |
     |              v
     |        Read contact
     |              |
     |              v
     |        Store in contacts[]
     |              |
     |              v
     |        contactCount++
     |
     +---- file does not exist
                    |
                    v
             contactCount = 0

The contacts are read using:

fscanf()

The format:

"%[^,],%[^,],%[^\n]\n"

means:

%[^,]    -> read name until comma
,        -> expect comma
%[^,]    -> read phone until comma
,        -> expect comma
%[^\n]   -> read email until newline
\n       -> move past newline

For this file:

Vijay,9876543210,vijay@gmail.com

the data becomes:

name  = "Vijay"
phone = "9876543210"
email = "vijay@gmail.com"

The loop continues while fscanf() successfully reads all three fields.

6. Main Menu Decision

After initialization, main() enters:

do {
    ...
} while (1);

This means the menu continues forever until:

exit(0);

is executed.

The user enters:

1
2
3
4
5
6
7

The switch decides what to execute.

             User choice
                  |
                  v
               switch
                  |
       +----------+----------+
       |          |          |
       v          v          v
      1          2          3
    Create     Search       Edit
       |
      ...
       |
       v
      7
   Save + Exit
7. Create Contact Flow

When the user selects:

1. Create contact

main() calls:

createContact(&addressBook);

The function first checks:

if (create->contactCount >= MAX_CONTACTS)

If the address book is full:

Address book is full.

Otherwise it starts taking input.

7.1 Name Validation

The user enters a name:

fgets(temp_name, sizeof(temp_name), stdin);

Then:

read_name(temp_name, sizeof(temp_name), create, -1);

The validation checks:

name is not empty
only alphabets and spaces are allowed
maximum three spaces
duplicate names are not allowed

The editIndex is -1 during creation because there is no existing contact being edited.

The result is:

valid
  |
  +---- yes -> continue
  |
  +---- no  -> try again

The user gets 3 attempts.

8. Phone Validation

After a valid name, the program asks for a phone number.

read_phone(...)

It checks:

exactly 10 characters
every character is a digit
phone number is not already used

Again, the user gets three attempts.

9. Email Validation

Then:

read_email(...)

checks:

email is not empty
an @ exists
@ is not the first character
there is no second @
a . exists after @
something exists after the .
email is not already used

If valid:

emailValid = true

and creation continues.

10. Store the New Contact

After all three inputs are valid:

int index = create->contactCount;

Suppose:

contactCount = 3

then:

index = 3

The new contact is stored at:

contacts[3]

using:

strcpy(create->contacts[index].name, temp_name);
strcpy(create->contacts[index].phone, temp_phone);
strcpy(create->contacts[index].email, temp_email);

Finally:

create->contactCount++;

So:

Before:
contactCount = 3

contacts[0] -> Contact 1
contacts[1] -> Contact 2
contacts[2] -> Contact 3
contacts[3] -> empty

After:
contactCount = 4

contacts[3] -> New Contact
11. Search Flow

When the user selects:

2. Search contact

main() calls:

searchContact(&addressBook);

The user selects:

1 -> search by name
2 -> search by phone
3 -> search by email

Then:

search_disp(...)

is called.

The function checks each contact:

for (int i = 0; i < book->contactCount; i++)

Depending on op:

op == 1 -> search name
op == 2 -> search phone
op == 3 -> search email

The actual matching uses:

strstr()

So it performs a substring search.

For example:

Stored name: Vijay Pailwanwale
Search: Vijay

matches because "Vijay" exists inside the stored string.

12. Why matchIndex[] Exists

search_disp() does two things:

displays matching contacts
remembers their actual array indexes

Example:

contacts[]

index 0 -> Amit
index 1 -> Vijay
index 2 -> Vijay Kumar
index 3 -> Rahul

Search:

Vijay

Output:

Sr.no
2 -> Vijay
3 -> Vijay Kumar

Internally:

matchIndex[0] = 1
matchIndex[1] = 2

This is important for edit/delete.

The displayed serial number is:

i + 1

but the actual array index is:

i

Therefore:

Displayed Sr.no    Actual array index

     2                    1
     3                    2

matchIndex[] connects these two concepts.

13. Edit Flow

When the user selects:

3. Edit contact

the program first searches by name.

search_disp(edit, name, sizeof(name), 1, matchIndex);

There are three possible situations.

Case 1 — No match
found == 0

The function returns.

Case 2 — One match
found == 1

The program automatically selects:

selectedIndex = matchIndex[0];
Case 3 — Multiple matches

Example:

2 | Vijay
5 | Vijay Kumar

The user chooses a serial number.

The program checks the matchIndex[] array to find the actual array index.

Then it displays the selected contact and asks for:

new name
new phone
new email

Each new value is validated with the same validation functions.

Importantly, the selected contact's index is passed:

read_name(..., selectedIndex);
read_phone(..., selectedIndex);
read_email(..., selectedIndex);

This allows the validation function to ignore the contact currently being edited when checking duplicates.

For example, if Vijay's current phone is:

9876543210

he should be allowed to keep the same number while editing.

That is why:

if (i != editIndex)

exists.

14. Delete Flow

The delete operation searches for the contact and obtains:

selectedIndex

To delete an element from an array, the elements after it are shifted one position to the left.

Example:

Before:

0 -> Amit
1 -> Vijay
2 -> Rahul
3 -> Kiran

Delete index 1:

0 -> Amit
1 -> Rahul
2 -> Kiran

Conceptually:

contacts[1] = contacts[2]
contacts[2] = contacts[3]

This is called array shifting.

Note: your current deleteContact() still needs a final correction: after shifting, contactCount must be decremented, and the loop boundary should be checked carefully. Also, the current version handles the single-match case but does not yet ask the user to choose when multiple contacts match.

15. List Contacts

Option:

5. List all contacts

calls:

listContacts(&addressBook);

It loops from:

i = 0

to:

i < contactCount

and prints:

Sr.no | Name | Phone | Email

Only valid contacts are printed because contactCount tells the program how many contacts currently exist.

16. Save Contacts to File

Option 6 calls:

saveContactsToFile(&addressBook);

The file is opened using:

fopen("contacts.txt", "w");

"w" means write mode.

Important:

"r" -> read
"w" -> write
"a" -> append

The function then loops through all contacts:

for (int i = 0; i < addressBook->contactCount; i++)

and writes:

fprintf(fptr, "%s,%s,%s\n", ...);

Example:

Vijay,9876543210,vijay@gmail.com
Rahul,9123456780,rahul@gmail.com

Finally:

fclose(fptr);

closes the file.

17. Save and Exit

Option 7 calls:

saveAndExit(&addressBook);

The flow is:

saveAndExit()
      |
      v
saveContactsToFile()
      |
      v
contacts.txt updated
      |
      v
printf("Contacts saved. Exiting...")
      |
      v
exit(0)

exit(0) terminates the entire program.

The 0 indicates successful/normal termination.

18. Complete Decision Map
                         +----------------+
                         |    main()      |
                         +-------+--------+
                                 |
                                 v
                    initialize(&addressBook)
                                 |
                                 v
                         Read contacts.txt
                                 |
                                 v
                         Display Menu
                                 |
                                 v
                         Read choice
                                 |
             +-------------------+-------------------+
             |                   |                   |
             v                   v                   v
          Choice 1            Choice 2            Choice 3
          CREATE              SEARCH               EDIT
             |                   |                   |
             v                   v                   v
        Validate name       Select field       Search name
             |                   |                   |
             v                   v                   v
        Validate phone      search_disp()       0/1/multiple?
             |                                       |
             v                                       v
        Validate email                            Select
             |                                       |
             v                                       v
        Store contact                         Validate new data
             |                                       |
             +-------------------+-------------------+
                                 |
                                 v
                         Return to Menu
                                 |
             +-------------------+-------------------+
             |                   |                   |
             v                   v                   v
          Choice 4            Choice 5            Choice 6
          DELETE                LIST                SAVE
             |                   |                   |
             v                   v                   v
        Find contact        Print contacts      Open file "w"
             |                                       |
             v                                       v
        Shift array                            fprintf()
             |                                       |
             v                                       v
        Reduce count                           fclose()
             |                                       |
             +-------------------+-------------------+
                                 |
                                 v
                            Menu again
                                 |
                                 v
                             Choice 7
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
19. Memory vs File — Important Concept

The program has two places where data exists.

RAM — temporary while program is running
AddressBook
     |
     +-- contacts[]
     +-- contactCount
File — permanent storage
contacts.txt

The relationship is:

                 PROGRAM START
                       |
                       v
                contacts.txt
                       |
                    fscanf()
                       |
                       v
                 AddressBook
                    (RAM)
                       |
          +------------+------------+
          |            |            |
        Create       Edit        Delete
          |            |            |
          +------------+------------+
                       |
                       v
                 AddressBook
                    updated
                       |
                  Save / Exit
                       |
                   fprintf()
                       |
                       v
                contacts.txt

So AddressBook is your working copy in memory, while contacts.txt is your persistent storage.

20. Important C Concepts Used

This project is good practice for several important C concepts:

Structures
Contact
AddressBook
Pointers
AddressBook *addressBook
Pointer member operator
addressBook->contactCount
Arrays
contacts[MAX_CONTACTS]
Strings
char name[50]
String functions
strlen()
strcmp()
strcpy()
strstr()
strchr()
strcspn()
Character functions
isalpha()
isdigit()
File handling
FILE *
fopen()
fscanf()
fprintf()
fclose()
Program termination
exit(0)
21. Compilation and Execution

Compile both source files:

gcc -Wall -Wextra -g main.c contact.c -o main

Run:

./main

The program runs in the terminal.

22. Typical User Flow
Program starts
     |
     v
Load existing contacts
     |
     v
Menu
     |
     v
1. Create contact
     |
     v
Validate name
     |
     v
Validate phone
     |
     v
Validate email
     |
     v
Store in AddressBook
     |
     v
Menu
     |
     v
6. Save contact
     |
     v
Write AddressBook -> contacts.txt
     |
     v
Menu
     |
     v
7. Exit
     |
     v
Save again
     |
     v
exit(0)
23. Current Project Status

Implemented:

 AddressBook structure
 Contact structure
 Create contact
 Name validation
 Phone validation
 Email validation
 Duplicate checking
 Three attempts for create-contact input
 Search by name
 Search by phone
 Search by email
 Multiple-match selection for edit
 Edit validation
 List contacts
 Load contacts from file
 Save contacts to file
 Save and exit

Needs improvement:

 Complete multiple-match selection in deleteContact()
 Decrement contactCount after deletion
 Correct the delete shifting boundary
 Optionally add confirmation before deletion
 Optionally improve email validation
 Optionally handle malformed lines in contacts.txt
24. Developer Mental Model

The easiest way to understand the whole project is:

             main.c
                |
                | decides WHAT operation
                v
          contact.c
                |
                | performs HOW operation
                v
        AddressBook structure
                |
        +-------+-------+
        |               |
        v               v
      RAM            File
   contacts[]     contacts.txt
        |               |
        |               |
     modify          save/load
        |               |
        +-------+-------+
                |
                v
             User
main.c = Controller

It asks:

"What does the user want to do?"

contact.c = Logic

It performs:

"How should that operation be done?"

contact.h = Interface

It tells other files:

"What structures and functions are available?"

contacts.txt = Persistent storage

It keeps the contacts even after the program terminates.

25. One-Line Summary

The program loads contacts from contacts.txt into an AddressBook structure, performs operations on the data in memory, and writes the updated data back to contacts.txt when the user saves or exits.
"""

path = "/mnt/data/README.md"
pypandoc.convert_text(readme, 'md', format='md', outputfile=path, extra_args=['--standalone'])
print(path)

Analyzed
import pypandoc

readme = """# Address Book in C

## Project Overview

A console-based Address Book application written in C.

Features:
1. Create contact
2. Search contact
3. Edit contact
4. Delete contact
5. List all contacts
6. Save contacts
7. Save and Exit

The program keeps contacts in RAM using an `AddressBook` structure and uses `contacts.txt` for persistent storage.

## Project Structure

```text
AddressBook/
├── main.c
├── contact.c
├── contact.h
└── contacts.txt
main.c

The entry point. It creates the AddressBook, calls initialize(), displays the menu, reads the user's choice, and calls the required function.

contact.h

Contains MAX_CONTACTS, structure definitions, and function declarations.

typedef struct {
    char name[50];
    char phone[20];
    char email[50];
} Contact;

typedef struct {
    Contact contacts[MAX_CONTACTS];
    int contactCount;
} AddressBook;
contact.c

Contains the implementation of validation, create, search, edit, delete, list, file loading, file saving, and save-and-exit functions.

contacts.txt

Persistent storage. Each line is:

name,phone,email

Example:

Vijay,9876543210,vijay@gmail.com
Rahul,9123456780,rahul@gmail.com
Execution Map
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
How the Program Thinks

There are two important locations for data:

RAM
 |
 +-- AddressBook
      |
      +-- contacts[]
      +-- contactCount

File
 |
 +-- contacts.txt

At startup:

contacts.txt
     |
   fscanf()
     |
     v
AddressBook in RAM

During execution:

AddressBook in RAM
     |
     +-- create
     +-- search
     +-- edit
     +-- delete
     +-- list

When saving:

AddressBook in RAM
     |
   fprintf()
     |
     v
contacts.txt

So the AddressBook is the working copy, while contacts.txt is permanent storage.

main.c Decision Flow

The menu uses switch:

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

main.c mainly decides WHAT operation the user wants.

contact.c implements HOW that operation is performed.

Create Contact Flow
createContact()
      |
      v
Address book full?
   /       \
 yes        no
 |           |
return       v
        Read name
            |
        read_name()
            |
       valid?
       /    \
     no      yes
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

The create operation gives the user three attempts for each field.

Name validation

read_name() checks:

not empty
only alphabets and spaces
maximum three spaces
duplicate name is not allowed
Phone validation

read_phone() checks:

exactly 10 digits
only numeric characters
duplicate phone number is not allowed
Email validation

read_email() checks:

not empty
contains @
@ is not the first character
no second @
contains . after @
something exists after .
duplicate email is not allowed
Search Flow

searchContact() asks the user what field to search:

1 -> Name
2 -> Phone
3 -> Email

It then calls:

search_disp(...)

search_disp() loops through all valid contacts and uses strstr().

Example:

Stored: Vijay Pailwanwale
Search: Vijay

This matches because Vijay occurs inside the stored name.

Why matchIndex[] is used

Suppose:

contacts[0] -> Amit
contacts[1] -> Vijay
contacts[2] -> Vijay Kumar
contacts[3] -> Rahul

Searching Vijay displays:

Sr.no  Name
2      Vijay
3      Vijay Kumar

Internally:

matchIndex[0] = 1
matchIndex[1] = 2

The displayed serial number and actual array index are different:

Displayed Sr.no     Array index
       2                 1
       3                 2

matchIndex[] allows edit/delete to convert the search result into the actual array position.

Edit Flow
editContact()
      |
      v
Search by name
      |
      v
How many matches?
   /       |       \
  0        1       many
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

The editIndex is important for duplicate checking.

Example:

Vijay currently has:
phone = 9876543210

While editing Vijay, he should be allowed to keep:

9876543210

Therefore validation skips the contact currently being edited:

if (i != editIndex)

Without this, the program would incorrectly say that the contact's own phone/email already exists.

Delete Flow

Deleting an array element requires shifting later elements.

Example:

Before:

0 -> Amit
1 -> Vijay
2 -> Rahul
3 -> Kiran

Delete index 1:

contacts[1] = contacts[2];
contacts[2] = contacts[3];

Result:

0 -> Amit
1 -> Rahul
2 -> Kiran

The number of valid contacts must then be reduced:

contactCount--;

Current code note: your deleteContact() still needs this final contactCount-- step and the correct shift boundary. It also needs multiple-match selection if several names match.

File Handling
Opening a file
FILE *fptr;

fptr = fopen("contacts.txt", "r");

fptr is a file pointer. It represents the opened file stream used by C's file functions.

Modes:

"r" -> read
"w" -> write/overwrite
"a" -> append
Reading

Initialization uses:

fscanf()

For:

Vijay,9876543210,vijay@gmail.com

this format:

"%[^,],%[^,],%[^\\n]\\n"

means:

%[^,]    read until comma -> name
,        comma separator
%[^,]    read until comma -> phone
,        comma separator
%[^\\n]  read until newline -> email
\\n       move past newline

The loop continues while all three fields are successfully read.

Writing

Saving uses:

fprintf(fptr, "%s,%s,%s\\n",
        addressBook->contacts[i].name,
        addressBook->contacts[i].phone,
        addressBook->contacts[i].email);

This converts the in-memory contact into a line in contacts.txt.

Closing

Always close the file:

fclose(fptr);
Save and Exit
void saveAndExit(AddressBook *addressBook)
{
    saveContactsToFile(addressBook);
    printf("Contacts saved. Exiting...\\n");
    exit(0);
}

Flow:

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

exit(0) terminates the entire program. 0 conventionally indicates normal/successful termination.

Compile and Run

From the project directory:

gcc -Wall -Wextra -g main.c contact.c -o main

Then:

./main

The program runs in the terminal.

Example Test

Start:

./main

Choose:

1

Create:

Name: Vijay
Phone: 9876543210
Email: vijay@gmail.com

Then choose:

5

to list contacts.

Choose:

6

to save.

You can inspect the file:

cat contacts.txt

You should see:

Vijay,9876543210,vijay@gmail.com

Then restart:

./main

Choose:

5

If initialize() is working correctly, the saved contact appears again.

This proves:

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
C Concepts Practiced

This project covers:

structures
arrays
pointers
-> operator
strings
string functions
character validation
functions
function declarations
file pointers
fopen()
fscanf()
fprintf()
fclose()
exit()
searching
array shifting
input validation
Developer Mental Model

Think of the project as four layers:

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

main.c controls the application.

contact.c contains the business logic.

contact.h defines the interface shared by the files.

AddressBook stores the current working data.

contacts.txt provides persistent storage.

One-line summary

The program loads contacts from contacts.txt into an AddressBook structure, performs create/search/edit/delete/list operations in memory, and writes the updated contacts back to contacts.txt when the user saves or exits.
"""

path = "/mnt/data/README.md"
pypandoc.convert_text(readme, "md", format="md", outputfile=path, extra_args=["--standalone"])
print(f"Created: {path}")

STDOUT/STDERR
Created: /mnt/data/README.md


Done. I created a complete README.md for your Address Book project.

It includes:

Project file structure
Role of main.c, contact.c, contact.h, and contacts.txt
Complete execution/decision map
main() → menu → switch flow
Create → validation → store flow
Search and matchIndex[]
Edit flow and why editIndex is needed
Delete and array shifting
fscanf(), fprintf(), FILE *, fopen(), fclose()
Save and Exit → exit(0)
RAM vs contacts.txt
Compile/run commands
Developer mental model
Current limitations in your delete function

Download the README.md

One important thing: I deliberately marked the current delete function issue in the README rather than pretending it is complete. Your current code needs contactCount-- after deletion and the shifting boundary needs correction. 

README.md
Document

main.c