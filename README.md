PageMind – AI Book Recommendation System
1. About the Project

PageMind is an AI-based book recommendation system that suggests books similar to the one selected by the user. The system analyzes book features such as genre, author, and rating and recommends relevant books. It uses TF-IDF and Cosine Similarity algorithms to find similarity between books. The application runs as a web-based system using HTML, CSS, and JavaScript.

2. Features

Search books using title

Autocomplete suggestions while typing

AI-based book recommendations

Genre filtering option

Book details popup with description and rating

Similarity score display for recommendations

3. System Architecture

The system consists of three main parts:

User Interface
Provides search bar, book list, filters, and results.

Recommendation Engine
Uses TF-IDF and Cosine Similarity to calculate similarity between books.

Dataset
Contains book information such as title, author, genre, rating, and description.

4. How AI Works

User searches for a book.

The system extracts features like genre and author.

Features are converted into vectors using TF-IDF.

Cosine Similarity measures similarity between books.

The system recommends the top similar books.

5. Recommendation Strategy

The system uses Content-Based Filtering.
Books are recommended by comparing their features. Books with higher similarity scores are suggested to the user.

6. Supported Language

Currently supports English.

7. Tech Stack

Frontend:

HTML

CSS

JavaScript

Machine Learning Logic:

TF-IDF

Cosine Similarity

8. Setup Instructions

Download the project file.

Save it as book-recommendation.html.

Open the file in any web browser.

Search for a book to see recommendations.

9. Data Storage

The dataset is stored locally in JavaScript as an array of objects. No external database is required.

10. AI Feedback System

Currently the system does not collect feedback. Future versions may include user ratings and personalized learning.

11. Advanced Filters

Genre filter

Book title search

Future filters may include author, rating, and popularity.

12. Security Note

The system runs completely on the client side and does not collect user data, ensuring privacy and security.

13. Strengths

Fast recommendation system

Simple user interface

Works without server or database

Demonstrates machine learning concepts clearly

14. Future Improvements

Larger book dataset

Personalized recommendations

User login system

API integration

Mobile application version
