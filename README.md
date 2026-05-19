# Music Web App

A clean, modern, and dynamic web application for streaming music. Explore popular artists, trending tracks, and a variety of genres. The app features user authentication and allows users to upload and manage their own songs.

## Features

- **User Authentication:** Secure signup and login functionality.
- **Music Library & Genres:** Discover songs across various genres including Pop, Rock, Hip-Hop, Classical, and more.
- **Music Player:** Fully functional music player with play, pause, next, previous, progress bar, and volume controls.
- **Favorites:** Mark your favorite tracks and access them anytime.
- **User Uploads:** Upload your own music tracks along with custom cover art.

## Prerequisites

To run this application locally, you will need a local web server environment with PHP and MySQL support. We recommend:
- **XAMPP** or **WAMP** for Windows
- **MAMP** for macOS

## Setup Instructions

1. **Clone the Repository:**
   Clone or download this repository into your local web server's root directory (e.g., `htdocs` for XAMPP).
   ```bash
   git clone https://github.com/your-username/musicWebApp.git
   ```

2. **Database Setup:**
   - Open your MySQL management tool (like phpMyAdmin).
   - Create a new database named `musicwebapp`.
   - Import the database schema (if provided) or ensure the required tables (like `users`, `songs`, `trendingSongs`) exist. 
   *(Note: Add database dump file to the repository if you have one).*

3. **Configure Database Connection:**
   - Open `db_connect.php` in the root of the project.
   - Update the database credentials to match your local MySQL setup:
     ```php
     $servername = "localhost";
     $username = "root"; // Update if you have a specific username
     $password = "";     // Update if you have a database password
     $dbname = "musicwebapp";
     ```

4. **Run the Application:**
   - Start your Apache and MySQL servers.
   - Open your web browser and navigate to `http://localhost/musicWebApp-main/` (adjust the folder name based on what you cloned it as).

## Project Structure

- **index.html / login.html:** Frontend UI for the application.
- **style.css / login.css / utility.css:** Styling and design system.
- **script.js / login.js:** Client-side functionality and music player logic.
- **PHP Files:** Backend scripts for authentication, fetching songs, and file uploads (`api.php`, `login.php`, `uploadUserSong.php`, etc.).
- **usersUploads/**: Directory containing user-uploaded audio files and thumbnails.

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License.
