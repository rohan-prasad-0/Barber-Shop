# Barber-Shop

This repository contains the front-end prototype for a modern barber shop application named "M Barber". The application is designed as a single-page web app emulating a mobile experience, focusing on smart appointment booking and a virtual walk-in queue system.

<img width="394" height="843" alt="home" src="https://github.com/user-attachments/assets/5b30d0cd-de9d-448f-935f-177fef6f4578" />

## Overview

M Barber provides a seamless and user-friendly interface for customers to manage their grooming appointments. The entire experience, from user authentication to booking confirmation, is contained within a single HTML file, using vanilla JavaScript to handle dynamic content and screen transitions. This prototype demonstrates a complete user flow for both pre-scheduled appointments and virtual walk-ins.

## Features

*   **User Authentication:** A clean and simple interface for user Sign-in and Sign-up.
*   **Dynamic Dashboard:** The home screen welcomes users, displays live shop status (e.g., wait times), and provides quick access to booking and queueing features.
*   **Appointment Booking:** A multi-step process allows users to:
    1.  Select a service from categorized lists (Haircut, Shave, Beard).
    2.  Choose their preferred barber.
    3.  Pick an available date and time slot.
    4.  Review a summary and confirm the booking.
*   **Virtual Walk-in Queue:** Users can join a virtual queue for a specific barber, reducing physical wait times at the shop.
*   **Loyalty Program:** The application includes UI elements for tracking loyalty points and rewards.
*   **User Profile:** A profile screen displays user details, notifications, and loyalty program status.

## Tech Stack

*   **HTML5:** Structures the application content.
*   **CSS3:** Provides styling for the mobile-app aesthetic, including a responsive container. All styles are embedded within the HTML file.
*   **JavaScript (ES6):** Powers all interactivity, including screen navigation, dynamic content rendering, and state management for the booking process. No external libraries or frameworks are used.

## Getting Started

To run this prototype locally, follow these simple steps:

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/rohan-prasad-0/barber-shop.git
    ```
2.  **Navigate to the directory:**
    ```sh
    cd barber-shop
    ```
3.  **Open the application:**
    Open the `index.html` file in your preferred web browser.

## Project Structure

The entire application is built within a single `index.html` file.

*   **Screens:** Different views of the application (e.g., login, home, booking) are represented by `<div>` elements with the class `.screen`.
*   **Navigation:** JavaScript controls which screen is visible by adding or removing the `.active` class.
*   **Data:** All data, such as services, prices, and barber information, is hardcoded into JavaScript objects within the `<script>` tag for demonstration purposes.
