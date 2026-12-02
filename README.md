# Arrays
Movie rating system/Weekly temp tracker
CODE:


# ==========================================
# MOVIE RATING SYSTEM
# ==========================================

# Create a list containing the names of five movies
movies = ["Jumanji", "Avatar", "Home Alone", "Interstellar", "Central Intelligence"]


# Create a function that asks the user to rate all five movies
def inputRatings():

    # Create an empty list to store the ratings
    ratings = []

    # Go through each movie in the movies list
    for movie in movies:

        # Keep asking until the user enters a valid rating
        while True:

            # Try to run code that might cause an error
            try:

                # Ask for a rating and convert it into a whole number
                rating = int(input("Rate " + movie + " (1-10): "))

                # Check if the rating is between 1 and 10
                if 1 <= rating <= 10:

                    # Add the rating to the ratings list
                    ratings.append(rating)

                    # Stop asking for this movie and move to the next
                    break

                # Run this if the rating is outside 1-10
                else:

                    # Tell the user the rating is invalid
                    print("Enter a number from 1 to 10.")

            # Catch errors when the input is not a whole number
            except ValueError:

                # Display an error message
                print("Please enter a whole number.")

    # Send the completed ratings list back to the program
    return ratings


# Create a function to display a selected movie's rating
def displayRating(array, movieIndex):

    # Find the movie and its rating using the same index
    print(movies[movieIndex], "rating:", array[movieIndex])


# Create a function to calculate the average rating
def calculateAverageRating(array):

    # Add all ratings and divide by the number of ratings
    return sum(array) / len(array)


# Create a function that changes an existing movie rating
def updateRating(array, index, newRating):

    # Replace the old rating at the selected index
    array[index] = newRating


# Create a function to let the user choose a movie
def chooseMovie():

    # Keep asking until a valid movie number is entered
    while True:

        # Ask the user for a movie number
        choice = input("Choose a movie (1-5): ")

        # Check if the input is one of the valid movie numbers
        if choice in ["1", "2", "3", "4", "5"]:

            # Convert the input to an integer and subtract 1
            # Python lists start at index 0 instead of 1
            return int(choice) - 1

        # Display an error if the movie number is invalid
        print("Invalid movie number.")


# Create a function to check yes/no answers
def askYesNo(question):

    # Keep asking until the user enters yes or no
    while True:

        # Ask the question and convert the answer to lowercase
        answer = input(question).lower()

        # Check whether the answer is yes or no
        if answer == "yes" or answer == "no":

            # Return the valid answer to the program
            return answer

        # Display an error for invalid answers
        print("Please enter yes or no.")


# Create the main function that runs the Movie Rating System
def movieRatingSystem():

    # Display the welcome message
    print("Welcome to the Movie Rating System!")

    # Repeat five times to display all five movies
    for i in range(5):

        # Show movie numbers starting at 1 and their titles
        print(i + 1, movies[i])

    # Call inputRatings and store the five ratings it returns
    ratings = inputRatings()

    # Start a loop to let the user review multiple movies
    while True:

        # Ask which movie the user wants to review
        print("Which movie would you like to see the review you gave?")

        # Call chooseMovie to get a valid movie index
        index = chooseMovie()

        # Call displayRating to show the selected movie's rating
        displayRating(ratings, index)

        # Ask if the user wants to review another movie
        # If the answer is no, stop the review loop
        if askYesNo("Review another movie? (yes/no): ") == "no":

            # Exit the review loop
            break

    # Call calculateAverageRating and display the average
    print("Average rating:", calculateAverageRating(ratings))

    # Keep asking if the user wants to update movie ratings
    # The loop continues while the user answers yes
    while askYesNo("Would you like to update a rating? (yes/no): ") == "yes":

        # Ask which movie the user wants to update
        print("Which movie would you like to update?")

        # Get the index of the movie being updated
        index = chooseMovie()

        # Keep asking until a valid new rating is entered
        while True:

            # Try converting the new rating to a whole number
            try:

                # Ask for the new rating
                newRating = int(input("New rating (1-10): "))

                # Check whether the rating is between 1 and 10
                if 1 <= newRating <= 10:

                    # Exit the loop when the rating is valid
                    break

                # Display an error if the rating is outside 1-10
                print("Enter a number from 1 to 10.")

            # Catch errors if the input is not a whole number
            except ValueError:

                # Tell the user to enter a whole number
                print("Please enter a whole number.")

        # Save the old rating before changing it
        oldRating = ratings[index]

        # Call updateRating to replace the old rating
        updateRating(ratings, index, newRating)

        # Display the movie name, old rating, and new rating
        print(movies[index], "changed from", oldRating, "to", newRating)

        # Calculate and display the new average
        print("New average:", calculateAverageRating(ratings))

    # Display a message when the user finishes
    print("Finished Movie Rating System!")


# ==========================================
# WEEKLY TEMPERATURE TRACKER
# ==========================================

# Create a function to collect 7 temperatures
def inputTemperatures():

    # Create an empty list to store temperatures
    temperature = []

    # Repeat 7 times, once for each day
    for day in range(7):

        # Keep asking until the user enters a valid number
        while True:

            # Try converting the user's input into a number
            try:

                # Ask for the day's temperature
                # Float allows decimals, negative numbers, and zero
                temp = float(input("Enter temperature for day " + str(day + 1) + " (F): "))




                # Check for infinity or NaN, which are not valid temperatures

                if temp == float("inf") or temp == float("-inf") or temp != temp or temp <= -460 or temp >= 135 :

                    # Display an error message
                    print("Error: Enter a valid temperature.")

                    # Repeat the question for the same day
                    continue

                # Add the valid temperature to the list
                temperature.append(temp)

                # Stop asking for this day and move to the next
                break

            # Error check for letters or invalid numbers
            except ValueError:

                # Tell the user to enter a valid number
                print("Error: Enter a valid number.")

    # Return the completed list of temperatures
    return temperature


# Function to get the temperature for a specific day
def getTemperatureByDay(array, dayIndex):

    # Return the stored temperature at the selected index
    return array[dayIndex]


# Create a function to calculate the weekly average
def calculateAverage(array):

    # Add all temperatures and divide by the number of temperatures
    return sum(array) / len(array)


# Create a function to let the user choose a day
def chooseDay():

    # Keep asking until the user enters a valid day
    while True:

        # Ask the user which day they want to check
        choice = input("Choose a day (1-7): ")

        # Check if the user entered a valid day number
        if choice in ["1", "2", "3", "4", "5", "6", "7"]:

            # Convert the choice into a whole number
            # Subtract 1 because Python indexes start at 0
            return int(choice) - 1

        # Display an error for letters, decimals, or invalid day numbers
        print("Error: Please enter a whole number from 1 to 7.")


# Create the main function for the Weekly Temperature Tracker
def weeklyTemperatureTracker():

    # Display a welcome message
    print("Welcome to the Weekly Temperature Tracker!")

    # Call inputTemperatures and store the seven temperatures
    temperature = inputTemperatures()

    # Keep asking if the user wants to check another day
    while True:

        # Call chooseDay to get a valid day index
        dayIndex = chooseDay()

        # Get the temperature stored at the selected index
        selectedTemp = getTemperatureByDay(temperature, dayIndex)

        # Display the selected day and its temperature in Fahrenheit
        print("Day", dayIndex + 1, "temperature:", selectedTemp, "F")

        # Ask if the user wants to check another day
        # Reuse the yes/no function from the Movie Rating System
        if askYesNo("Check another day? (yes/no): ") == "no":

            # Stop the loop if the user answers no
            break

    # Call calculateAverage to calculate the weekly average
    average = calculateAverage(temperature)

    # Display the average rounded to two decimal places
    print("Weekly average temperature:", round(average, 2), "F")

    # Display a message when the temperature tracker finishes
    print("Finished Weekly Temperature Tracker!")


# ==========================================
# MAIN MENU
# ==========================================

# Main Menu function to start program
def mainMenu():

    # While loop to keep showing the menu in case of invalid choice
    while True:

        # Display the menu choices
        print("Main Menu")
        print("1. Movie Rating System")
        print("2. Weekly Temperature Tracker")
        print("3. Exit")

        # Ask the user to choose a program
        choice = input("Choose an option (1-3): ")

        # Run the Movie Rating System
        if choice == "1":
            movieRatingSystem()

        # Run the Weekly Temperature Tracker
        elif choice == "2":
            weeklyTemperatureTracker()

        # Exit the program
        elif choice == "3":
            print("Goodbye!")
            break

        # Handle invalid menu choices
        else:
           print("Error: Please enter 1, 2, or 3.")


# Start the program
mainMenu()


