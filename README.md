# week3python
#Write a function that takes a sentence and returns the number of words, the longest word and how many times each word appears.

def word_analysis(sentence):
    words = sentence.lower().split()

    # Count total words
    total_words = len(words)

    # Find the longest word
    longest_word = max(words, key=len) if words else ""

    # Count occurrences of each word
    word_count = {}

    for word in words:
        word_count[word] = word_count.get(word, 0) + 1

    print("Total number of words:", total_words)
    print("Longest word:", longest_word)
    print("Word frequency:")

    for word, count in word_count.items():
        print(word, ":", count)


# Get sentence from user
sentence = input("Enter a sentence: ")

word_analysis(sentence)

#Build a simple phone book using a dictionary with functions to add a contact, search a contact, update a number and delete a contact, using a menu that repeats until the user chooses 'Exit'.

# Phone Book using Dictionary

phone_book = {}

# Function to add a contact
def add_contact():
    name = input("Enter contact name: ")
    number = input("Enter phone number: ")
    phone_book[name] = number
    print("Contact added successfully!")

# Function to search a contact
def search_contact():
    name = input("Enter name to search: ")
    if name in phone_book:
        print("Phone Number:", phone_book[name])
    else:
        print("Contact not found!")

# Function to update a contact
def update_contact():
    name = input("Enter name to update: ")
    if name in phone_book:
        number = input("Enter new phone number: ")
        phone_book[name] = number
        print("Contact updated successfully!")
    else:
        print("Contact not found!")

# Function to delete a contact
def delete_contact():
    name = input("Enter name to delete: ")
    if name in phone_book:
        del phone_book[name]
        print("Contact deleted successfully!")
    else:
        print("Contact not found!")

# Main menu
while True:
    print("\n===== PHONE BOOK MENU =====")
    print("1. Add Contact")
    print("2. Search Contact")
    print("3. Update Contact")
    print("4. Delete Contact")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == '1':
        add_contact()
    elif choice == '2':
        search_contact()
    elif choice == '3':
        update_contact()
    elif choice == '4':
        delete_contact()
    elif choice == '5':
        print("Exiting Phone Book. Thank you!")
        break
    else:
        print("Invalid choice! Please try again.")
