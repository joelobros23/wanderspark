# WanderSpark - 84EL6SV

## Ignite Your Wanderlust. Spark Your Adventures.

[![Build Status](https://img.shields.io/travis/yourusername/wanderspark/main.svg?style=flat-square)](https://travis-ci.org/yourusername/wanderspark)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ruby Version](https://img.shields.io/badge/Ruby-3.2.2-brightgreen.svg?style=flat-square)](https://www.ruby-lang.org/en/)
[![Rails Version](https://img.shields.io/badge/Rails-7.0.8-blue.svg?style=flat-square)](https://rubyonrails.org/)
[![Code Coverage](https://img.shields.io/coveralls/github/yourusername/wanderspark.svg?style=flat-square)](https://coveralls.io/github/yourusername/wanderspark)

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [The Vision Behind WanderSpark](#the-vision-behind-wanderspark)
    *   [Problem Solved](#problem-solved)
    *   [Core Philosophy](#core-philosophy)
*   [Key Features](#key-features)
    *   [User & Profile Management](#user--profile-management)
    *   [Intelligent Trip Planning & Itinerary Builder](#intelligent-trip-planning--itinerary-builder)
    *   [Collaborative Travel](#collaborative-travel)
    *   [Inspiration & Discovery Engine](#inspiration--discovery-engine)
    *   [Media & Memories](#media--memories)
    *   [Mapping & Geolocation](#mapping--geolocation)
    *   [Responsive Design](#responsive-design)
*   [Technical Architecture & Technologies Used](#technical-architecture--technologies-used)
    *   [Frontend Stack](#frontend-stack)
    *   [Backend Stack](#backend-stack)
    *   [Database & Storage](#database--storage)
    *   [Key Gems & Libraries](#key-gems--libraries)
*   [Installation Guide](#installation-guide)
    *   [Prerequisites](#prerequisites)
    *   [Getting Started](#getting-started)
    *   [Configuration](#configuration)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
*   [Usage](#usage)
    *   [Signing Up](#signing-up)
    *   [Creating Your First Trip](#creating-your-first-trip)
    *   [Inviting Collaborators](#inviting-collaborators)
    *   [Building Your Itinerary](#building-your-itinerary)
    *   [Discovering New Destinations](#discovering-new-destinations)
*   [Database Schema Overview](#database-schema-overview)
*   [Project Structure](#project-structure)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs](#reporting-bugs)
    *   [Suggesting Enhancements](#suggesting-enhancements)
    *   [Development Workflow](#development-workflow)
    *   [Code Style & Standards](#code-style--standards)
    *   [Testing Guidelines](#testing-guidelines)
    *   [Code of Conduct](#code-of-conduct)
*   [Future Enhancements & Roadmap](#future-enhancements--roadmap)
*   [License](#license)
*   [Contact](#contact)
*   [Acknowledgments](#acknowledgments)

---

## About the Project

Welcome to **WanderSpark - 84EL6SV**, the ultimate companion for modern travelers designed to transform the often-fragmented and overwhelming process of trip planning into an inspiring, collaborative, and seamless experience. Whether you're a seasoned globetrotter, a spontaneous backpacker, or planning your dream family vacation, WanderSpark empowers you to discover, plan, and share your adventures with unparalleled ease.

At its core, WanderSpark is a social travel planning platform built with Ruby on Rails, leveraging the power of robust backend logic, real-time interactivity, and intuitive frontend design. Our mission is to eliminate the pain points of scattered notes, endless group chats, and uncoordinated schedules, bringing all aspects of your journey into one dynamic hub.

### The Vision Behind WanderSpark

Imagine a world where planning a trip isn't a chore, but an extension of the excitement of travel itself. Where inspiration strikes instantly, collaboration flows effortlessly, and every detail, from flight times to the best local eateries, is organized with precision. WanderSpark aims to be that world, fostering a community where travelers can share their experiences, inspire others, and build unforgettable itineraries together. The name "WanderSpark" encapsulates this vision: to ignite the spark of adventure within every user and guide them through their wanderings. The unique identifier `84EL6SV` marks this specific iteration of the project, ensuring distinct recognition and traceability.

### Problem Solved

Traditional travel planning is fraught with common challenges:

1.  **Information Overload & Underload:** Too many tabs open, too many disjointed websites, or conversely, a lack of cohesive information for specific needs.
2.  **Lack of Inspiration:** Staring at a blank map, unsure where to go or what to do next.
3.  **Fragmented Collaboration:** Coordinating with friends or family across multiple messaging apps, spreadsheets, and emails, leading to confusion and missed details.
4.  **Inefficient Itinerary Management:** Difficulty in visualizing the flow of a trip, managing timings, and keeping track of bookings.
5.  **Difficulty in Sharing Memories:** Post-trip, memories often remain siloed in personal devices, making it hard to relive and share the complete narrative of an adventure.

WanderSpark elegantly addresses these issues by providing a centralized, intelligent, and interactive platform that makes every step of the travel planning journey enjoyable and efficient.

### Core Philosophy

Our core philosophy is centered around three pillars:

*   **Inspire:** Provide a rich discovery experience that fuels wanderlust, offering curated content, user-generated trip ideas, and intelligent recommendations.
*   **Collaborate:** Facilitate seamless, real-time planning with travel companions, ensuring everyone is on the same page, contributing, and excited about the upcoming journey.
*   **Organize:** Offer powerful tools to meticulously plan itineraries, manage bookings, and store essential travel information, all within an intuitive and beautiful interface.

WanderSpark isn't just a tool; it's a community and a partner in your exploration of the world.

---

## Key Features

WanderSpark is packed with innovative features designed to elevate every aspect of your travel experience.

### User & Profile Management

*   **Secure Authentication:** Robust user authentication powered by Devise, ensuring your travel plans are safe and private.
*   **Personalized Profiles:** Create detailed profiles showcasing your travel style, preferred destinations, past trips, and bucket list.
*   **Settings & Preferences:** Customize notification preferences, privacy settings, and general application behavior.
*   **Social Connections:** Follow other travelers, view their public trips, and expand your travel network.

### Intelligent Trip Planning & Itinerary Builder

*   **Dynamic Trip Creation:** Effortlessly create new trips, defining destinations, dates, and primary travelers.
*   **Flexible Itinerary Editor:** A drag-and-drop interface for building day-by-day itineraries. Add activities, points of interest, accommodations, transportation, and custom events.
*   **Smart Suggestions:** As you plan, WanderSpark suggests nearby attractions, highly-rated restaurants, and popular activities based on your destination and preferences.
*   **Booking Integration (Planned):** Future integration with popular booking platforms for flights, hotels, and activities, centralizing all reservations.
*   **Budget Tracking:** Basic budgeting tools to help keep track of estimated and actual expenses for each trip segment.

### Collaborative Travel

*   **Invite Collaborators:** Easily invite friends, family, or fellow travelers to join and contribute to your trip plans via email or direct link.
*   **Real-time Updates:** See collaborators' changes to the itinerary as they happen, thanks to Action Cable for real-time synchronization.
*   **Trip-Specific Chat:** Integrated messaging within each trip to discuss plans, share ideas, and make decisions without leaving the platform.
*   **Permission Levels:** Granular control over collaborator permissions (e.g., view-only, edit access, admin roles).

### Inspiration & Discovery Engine

*   **Explore Public Trips:** Browse an extensive collection of public trips shared by the WanderSpark community, filtering by destination, duration, interests, and more.
*   **Destination Guides:** Curated information and insights for popular destinations, including must-see sights, local tips, and cultural nuances.
*   **Activity Feed:** Discover what your friends are planning, where they've been, and new public trips from inspiring travelers.
*   **Search & Filters:** Powerful search capabilities to find specific trips, destinations, or activities, refined by numerous filters.
*   **AI-Powered Recommendations (Future):** Leverage machine learning to provide highly personalized destination and activity recommendations based on your profile, past trips, and browsing behavior.

### Media & Memories

*   **Photo & Video Uploads:** Upload photos and videos directly to your trips, creating a visual diary of your adventures.
*   **Storytelling Feature:** Organize your media into compelling trip stories, complete with captions and chronological ordering.
*   **Shareable Albums:** Easily share your trip memories with friends and family, even those not on WanderSpark.
*   **Post-Trip Reviews:** Rate and review destinations and activities, contributing to the community's knowledge base.

### Mapping & Geolocation

*   **Interactive Maps:** Seamless integration with Google Maps API to visualize your itinerary, pinpoint locations, and calculate distances and travel times between points of interest.
*   **Route Optimization:** (Future) Intelligent routing suggestions to make the most of your time and minimize travel.
*   **Location-Based Services:** Discover nearby attractions or amenities while on your trip.

### Responsive Design

*   **Mobile-First Approach:** Crafted with a responsive design using Bootstrap, WanderSpark offers a consistent and optimized experience across desktops, tablets, and mobile devices, ensuring you can plan and access your trips on the go.

---

## Technical Architecture & Technologies Used

WanderSpark is built on a robust, scalable, and modern technology stack, ensuring high performance, maintainability, and a delightful user experience.

### Frontend Stack

*   **HTML5 & CSS3:** Semantic markup and modern styling practices form the foundation.
*   **Bootstrap 5:** A powerful, mobile-first frontend toolkit for responsive design and consistent UI components.
*   **Sass (SCSS):** For modular, maintainable, and extended CSS styling.
*   **JavaScript (ES6+):** For dynamic interactions and enhanced user experience.
*   **StimulusJS:** A modest JavaScript framework by Basecamp (creators of Rails) that seamlessly integrates with Rails, providing "just enough" JavaScript for rich interactivity without the complexity of larger SPAs. Ideal for enhancing server-rendered views.
*   **Mapbox GL JS / Google Maps API:** For interactive maps, geolocation, and visualizing trip itineraries.

### Backend Stack

*   **Ruby on Rails 7.0.8:** The full-stack web application framework that powers the entire backend, providing convention over configuration, MVC architecture, and powerful ORM.
*   **Ruby 3.2.2:** The language driving Rails, chosen for its elegance, expressiveness, and robust ecosystem.
*   **Action Cable:** Rails' real-time communication framework, enabling WebSocket functionality for instant updates in collaborative trip planning and notifications.
*   **Active Storage:** Rails' solution for handling file uploads (photos, videos), integrating seamlessly with cloud storage services.
*   **Active Job:** For background processing of tasks such as sending notification emails, image processing, or complex data calculations.

### Database & Storage

*   **PostgreSQL:** A powerful, open-source relational database known for its reliability, feature richness, and performance, perfect for handling diverse and growing travel data.
*   **Redis:** Used as the Action Cable adapter and for caching frequently accessed data, improving application responsiveness.
*   **Cloud Storage (e.g., AWS S3, Google Cloud Storage):** For storing user-uploaded media (photos, videos) via Active Storage in a scalable and secure manner (configured locally with disk storage).

### Key Gems & Libraries

*   **Devise:** Flexible authentication solution for Rails.
*   **Ransack:** Advanced search capabilities for models.
*   **Pundit:** A simple, yet powerful authorization system.
*   **FriendlyId:** For creating readable, human-friendly URLs.
*   **ImageMagick / MiniMagick:** For image processing (resizing, optimizing) with Active Storage.
*   **Dotenv-Rails:** For managing environment variables in development.
*   **Faker:** For generating realistic seed data during development and testing.
*   **RSpec-Rails:** Comprehensive testing framework for Ruby on Rails applications.
*   **FactoryBot Rails:** A library for creating test data.
*   **RuboCop:** A Ruby static code analyzer (linter) and formatter.
*   **SimpleCov:** For measuring code coverage during testing.

---

## Installation Guide

To get WanderSpark up and running on your local machine, follow these detailed steps.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.2` or higher.
    *   *Recommendation:* Use a version manager like `rbenv` or `RVM` to manage Ruby versions.
*   **Rails:** Version `7.0.8`.
    *   Install with `gem install rails -v 7.0.8`.
*   **PostgreSQL:** A PostgreSQL server instance.
    *   *macOS:* Install via Homebrew: `brew install postgresql`
    *   *Ubuntu/Debian:* `sudo apt-get update && sudo apt-get install postgresql libpq-dev`
    *   Ensure your PostgreSQL server is running.
*   **Node.js & Yarn:** Required by Rails 7 for JavaScript bundling.
    *   *Node.js:* Version `16.x` or higher.
    *   *Yarn:* Version `1.x` or higher.
    *   *macOS:* `brew install node yarn`
    *   *Ubuntu/Debian:* `sudo apt-get install nodejs yarn`
*   **Git:** For cloning the repository.
    *   `sudo apt-get install git` (Ubuntu) or `brew install git` (macOS).

### Getting Started

1.  **Clone the Repository:**
    Navigate to your desired development directory and clone the WanderSpark repository:
    ```bash
    git clone https://github.com/yourusername/wanderspark-84el6sv.git
    cd wanderspark-84el6sv
    ```

2.  **Install Ruby Gems:**
    Install all required Ruby gems defined in the `Gemfile`:
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    Install Node.js packages managed by Yarn:
    ```bash
    yarn install
    ```

### Configuration

1.  **Environment Variables:**
    WanderSpark uses environment variables for sensitive data like API keys. Create a `.env` file in the root directory of the project.
    ```bash
    cp .env.example .env
    ```
    Open the newly created `.env` file and fill in the necessary API keys. At a minimum, you'll need:
    *   `GOOGLE_MAPS_API_KEY`: Obtain this from the [Google Cloud Console](https://console.cloud.google.com/apis/credentials). Ensure you enable the Maps JavaScript API, Geocoding API, Places API, and Directions API for your project.
    *   `RAILS_MASTER_KEY`: This key is crucial for decrypting `config/credentials.yml.enc`. For development, you can generate a new one if `config/master.key` is missing: `rails secret`. Then, copy this into `config/master.key` and `RAILS_MASTER_KEY` in your `.env` file. *However, ideally, this would be provided securely by the project maintainers or configured via a secrets management system.* For local development, `bin/rails secrets:show` should display it, or `bin/rails secrets:edit` to manage.

    Example `.env` content:
    ```
    RAILS_MASTER_KEY=YOUR_RAILS_MASTER_KEY_HERE
    GOOGLE_MAPS_API_KEY=YOUR_GOOGLE_MAPS_API_KEY_HERE
    REDIS_URL=redis://localhost:6379/1 # Default Redis URL
    # Add other environment variables as needed
    ```

2.  **Database Setup:**
    Create and migrate the PostgreSQL database schema:
    ```bash
    rails db:create
    rails db:migrate
    ```

3.  **Seed Database (Optional but Recommended):**
    Populate your database with some initial seed data (e.g., example users, trips, activities) to get started quickly:
    ```bash
    rails db:seed
    ```

### Running the Application

1.  **Start Redis Server:**
    Ensure your Redis server is running, as it's used for Action Cable and caching.
    ```bash
    redis-server # (On macOS, if installed via Homebrew: brew services start redis)
    ```

2.  **Start the Rails Server:**
    Launch the Rails development server:
    ```bash
    rails s
    ```

3.  **Access the Application:**
    Open your web browser and navigate to `http://localhost:3000`.

You should now see the WanderSpark homepage!

### Running Tests

To ensure everything is functioning correctly, you can run the test suite:

```bash
bundle exec rspec
```

To check code coverage:

```bash
COVERAGE=true bundle exec rspec
```
Then open `coverage/index.html` in your browser.

---

## Usage

WanderSpark is designed for intuitive use, but here's a quick walkthrough of the core functionalities to get you started.

### Signing Up

1.  **Navigate to the Homepage:** Open `http://localhost:3000` in your browser.
2.  **Click "Sign Up":** Located in the navigation bar.
3.  **Fill Registration Form:** Provide your email, choose a secure password, and confirm it.
4.  **Confirm Account (Optional):** Depending on the configuration, you might receive a confirmation email. Click the link in the email to activate your account.
5.  **Complete Profile:** Once logged in, consider updating your profile with a display name, avatar, and travel preferences to personalize your experience.

### Creating Your First Trip

1.  **Dashboard Access:** After logging in, you'll land on your personal dashboard.
2.  **Click "Create New Trip":** Look for a prominent button or link, often labeled with a `+` icon or "New Trip".
3.  **Enter Trip Details:**
    *   **Trip Name:** A memorable name for your adventure (e.g., "European Grand Tour 2024", "Weekend Getaway to Santorini").
    *   **Destination:** The primary city or region for your trip.
    *   **Start & End Dates:** Define the duration of your journey.
    *   **Visibility:** Choose whether your trip is "Private" (only you and invited collaborators), "Friends Only", or "Public" (viewable by the entire WanderSpark community).
4.  **Save Trip:** Your new trip will now appear on your dashboard.

### Inviting Collaborators

1.  **Access Trip Details:** Click on the trip you wish to share from your dashboard.
2.  **Find "Invite Collaborators":** This feature is usually in the sidebar or a dedicated "Sharing" tab within the trip view.
3.  **Enter Email Addresses:** Input the email addresses of friends or family you want to invite.
4.  **Assign Permissions:** Choose their role (e.g., "Viewer", "Editor", "Admin").
5.  **Send Invitations:** An email notification will be sent, inviting them to join your trip on WanderSpark. Once they accept, they will see the trip on their dashboard and can contribute based on their permissions.

### Building Your Itinerary

1.  **Open a Trip:** Go to the trip you want to plan.
2.  **Navigate to "Itinerary":** You'll see a day-by-day view or a chronological list.
3.  **Add Activities/Events:**
    *   **Click "Add Activity" or a `+` icon:** This might be available for each day or as a general button.
    *   **Choose Activity Type:** Select from options like "Accommodation", "Flight", "Restaurant", "Attraction", "Custom Event", etc.
    *   **Enter Details:**
        *   **Name:** (e.g., "Eiffel Tower Visit", "Dinner at Le Jules Verne")
        *   **Location:** Use the search bar, which integrates with Google Maps to find exact addresses or points of interest.
        *   **Date & Time:** Specify when the activity takes place.
        *   **Notes:** Add important details like booking references, confirmation numbers, or special instructions.
        *   **Link:** Include URLs to booking sites or official attraction pages.
    *   **Save:** The activity will be added to your itinerary and visualized on the map.
4.  **Drag-and-Drop Reordering:** Easily reorder activities within a day or move them between days using the drag-and-drop interface.
5.  **View on Map:** The interactive map will dynamically update to show all your planned activities, allowing for visual route planning.

### Discovering New Destinations

1.  **Explore Section:** From your dashboard or the main navigation, click on "Explore".
2.  **Filter & Search:**
    *   Use the search bar to look for specific destinations, activities, or keywords.
    *   Apply filters for trip duration, travel style (e.g., adventure, relaxation, cultural), budget, and more.
3.  **Browse Public Trips:** Scroll through a feed of public trips shared by the WanderSpark community. Click on any trip that catches your eye to view its itinerary, photos, and details.
4.  **Save Inspiration:** Found a destination or activity you like? Save it to your personal "Bucket List" or add it directly to an existing or new trip plan.

---

## Database Schema Overview

WanderSpark's data model is designed to be flexible and robust, supporting complex relationships between users, trips, activities, and media. Here's a high-level overview of the main models:

*   **User:**
    *   `id` (PK)
    *   `email` (unique)
    *   `encrypted_password`
    *   `username` (unique)
    *   `first_name`, `last_name`
    *   `bio`
    *   `avatar` (Active Storage)
    *   `travel_preferences` (e.g., JSONB for categories like 'adventure', 'relaxation')
    *   `created_at`, `updated_at`

*   **Trip:**
    *   `id` (PK)
    *   `user_id` (FK to User - creator)
    *   `name`
    *   `description`
    *   `destination`
    *   `start_date`, `end_date`
    *   `visibility` (e.g., 'private', 'friends_only', 'public')
    *   `budget` (decimal)
    *   `hero_image` (Active Storage)
    *   `created_at`, `updated_at`

*   **Collaboration:** (Join table for User and Trip)
    *   `id` (PK)
    *   `user_id` (FK to User)
    *   `trip_id` (FK to Trip)
    *   `role` (e.g., 'owner', 'editor', 'viewer')
    *   `created_at`, `updated_at`

*   **Activity:** (Polymorphic `item` for various types, or STI)
    *   `id` (PK)
    *   `trip_id` (FK to Trip)
    *   `name`
    *   `description`
    *   `location` (text or JSONB for address components, lat/lng)
    *   `start_time`, `end_time`
    *   `type` (e.g., 'accommodation', 'flight', 'restaurant', 'attraction', 'custom')
    *   `booking_info` (text/JSONB)
    *   `notes`
    *   `order` (integer for itinerary sequence)
    *   `created_at`, `updated_at`

*   **Comment:** (For collaborative discussions on trips or activities)
    *   `id` (PK)
    *   `user_id` (FK to User)
    *   `commentable_type`, `commentable_id` (Polymorphic association to Trip or Activity)
    *   `content`
    *   `created_at`, `updated_at`

*   **Photo / Media:**
    *   `id` (PK)
    *   `user_id` (FK to User - uploader)
    *   `attachable_type`, `attachable_id` (Polymorphic association to Trip or Activity)
    *   `image` (Active Storage attachment)
    *   `caption`
    *   `location` (string/JSONB)
    *   `created_at`, `updated_at`

This schema allows for a highly interconnected and flexible system, enabling rich features like collaborative editing, detailed trip planning, and extensive media sharing.

---

## Project Structure

The project follows a standard Ruby on Rails directory structure, with a few notable additions for enhanced organization and maintainability.

```
wanderspark-84el6sv/
├── app/
│   ├── assets/                # Static assets (stylesheets, JavaScript, images)
│   ├── channels/              # Action Cable channels for real-time features
│   ├── controllers/           # Application controllers (MVC C)
│   ├── javascript/            # Frontend JavaScript, including Stimulus controllers
│   ├── jobs/                  # Active Job for background tasks
│   ├── mailers/               # Email-related classes
│   ├── models/                # Database models (MVC M)
│   ├── views/                 # HTML templates (MVC V)
│   └── services/              # Custom service objects for business logic
│   └── policies/              # Pundit authorization policies
├── bin/                       # Executable scripts (rails, rspec, etc.)
├── config/                    # Application configuration (database, routes, credentials)
├── db/                        # Database schema, seeds, migrations
├── lib/                       # Library code (custom rake tasks, modules)
├── log/                       # Application logs
├── public/                    # Static files served directly (e.g., favicon)
├── storage/                   # Active Storage local storage (if not using cloud)
├── test/                      # (RSpec) Test files
├── tmp/                       # Temporary files
├── vendor/                    # Third-party code (rarely used in Rails 7)
├── .env                       # Environment variables (local dev)
├── .env.example               # Example environment variables
├── .gitattributes             # Git attributes config
├── .gitignore                 # Files and directories to ignore in Git
├── .rubocop.yml               # RuboCop configuration for code style
├── Gemfile                    # Ruby dependencies
├── Gemfile.lock               # Locked Ruby dependencies
├── Procfile                   # For deployment with Heroku or similar
├── Rakefile                   # Rake tasks
├── README.md                  # This document
└── yarn.lock                  # Locked JavaScript dependencies
```

*   **`app/javascript/`**: This directory is where our modern JavaScript lives. It's structured to integrate well with `jsbundling-rails` and `esbuild`, allowing us to write modular JavaScript with Stimulus controllers.
*   **`app/services/`**: We use service objects to encapsulate complex business logic that doesn't fit neatly into a controller or model. This helps keep controllers lean and models focused on data persistence. Examples might include `TripInvitationService` or `ItineraryOptimizationService`.
*   **`app/policies/`**: Contains Pundit policy classes for authorization, clearly defining who can do what with which resource.

---

## Contributing

We welcome and encourage contributions from the community to help make WanderSpark even better! Whether it's reporting a bug, suggesting a new feature, improving documentation, or submitting code, your input is invaluable.

### How to Contribute

The general process for contributing code or significant changes is as follows:

1.  **Fork the Repository:** Start by forking the `wanderspark-84el6sv` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/YOUR_GITHUB_USERNAME/wanderspark-84el6sv.git
    cd wanderspark-84el6sv
    ```
3.  **Create a New Branch:** Before making any changes, create a new branch for your feature or bug fix. Use a descriptive name (e.g., `feature/add-dark-mode`, `bugfix/fix-map-loading-issue`).
    ```bash
    git checkout -b feature/your-awesome-feature
    ```
4.  **Make Your Changes:** Implement your feature or fix the bug.
    *   Ensure your code adheres to our [Code Style & Standards](#code-style--standards).
    *   Write or update tests to cover your changes, following our [Testing Guidelines](#testing-guidelines).
5.  **Run Tests:** Before committing, always run the test suite to ensure no existing functionality has been broken:
    ```bash
    bundle exec rspec
    ```
6.  **Commit Your Changes:** Write clear, concise commit messages. A good commit message explains *what* changed and *why*.
    ```bash
    git commit -am "feat: Add dark mode toggle to user settings"
    ```
7.  **Push to Your Fork:** Push your new branch to your forked repository on GitHub:
    ```bash
    git push origin feature/your-awesome-feature
    ```
8.  **Create a Pull Request (PR):**
    *   Go to the original `wanderspark-84el6sv` repository on GitHub.
    *   You should see a prompt to create a new Pull Request from your recently pushed branch.
    *   Provide a detailed description of your changes, including screenshots or GIFs if applicable.
    *   Reference any related issues (e.g., "Closes #123", "Fixes #456").
9.  **Review & Iteration:** Project maintainers will review your PR, provide feedback, and may request changes. Be prepared to iterate on your submission.

### Reporting Bugs

If you find a bug, please help us by reporting it!

1.  **Check Existing Issues:** Before submitting, please check the [Issues](https://github.com/yourusername/wanderspark-84el6sv/issues) section to see if the bug has already been reported.
2.  **Open a New Issue:** If not, open a new issue with a clear and descriptive title.
3.  **Provide Details:**
    *   **Steps to reproduce:** A clear, step-by-step guide on how to replicate the bug.
    *   **Expected behavior:** What you expected to happen.
    *   **Actual behavior:** What actually happened.
    *   **Screenshots/Videos:** If possible, include visual aids.
    *   **Environment:** Your operating system, browser, Ruby/Rails versions, etc.

### Suggesting Enhancements

Have an idea for a new feature or an improvement to an existing one? We'd love to hear it!

1.  **Check Existing Issues:** See if your suggestion has already been discussed.
2.  **Open a New Issue:** If not, create a new issue with the label "Enhancement" or "Feature Request".
3.  **Describe Your Idea:**
    *   **Problem:** Clearly articulate the problem your suggestion solves.
    *   **Proposed Solution:** Describe your idea in detail.
    *   **Benefits:** Explain how this enhancement would benefit users or the project.
    *   **Mockups/Examples:** If you have any mockups or examples, include them.

### Development Workflow

We aim for a lean and agile development process. Features are typically developed on separate branches and merged into `main` via pull requests after review and testing. We use GitHub Issues to track bugs, features, and tasks.

### Code Style & Standards

To maintain code quality and consistency across the project, we adhere to the following standards:

*   **Ruby:** We use **RuboCop** to enforce style guidelines. Please run `bundle exec rubocop` and address any warnings before submitting a PR.
*   **Rails:** Follow Rails conventions where applicable. Keep controllers lean, models rich, and views simple.
*   **JavaScript:** Follow modern ES6+ standards. Prefer StimulusJS for frontend interactivity.
*   **HTML/CSS:** Use semantic HTML and maintainable CSS (SCSS) with Bootstrap classes.
*   **Naming:** Use clear, descriptive names for variables, methods, classes, and files.

### Testing Guidelines

*   **RSpec:** All tests should be written using RSpec.
*   **Coverage:** Aim for high code coverage, especially for new features and bug fixes. You can check coverage locally with `COVERAGE=true bundle exec rspec`.
*   **Types of Tests:**
    *   **Unit Tests:** For individual models and methods.
    *   **Request/Integration Tests:** To test controller actions and the interaction between components.
    *   **Feature/System Tests:** Using Capybara for end-to-end user flows.
*   **Descriptive Tests:** Write tests that are easy to read and understand, clearly indicating what they are testing.

### Code of Conduct

Please note that WanderSpark has a [Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project, you agree to abide by its terms. We strive to create a welcoming and inclusive community for everyone.

---

## Future Enhancements & Roadmap

WanderSpark is an evolving platform with ambitious plans for the future. Here are some key areas we aim to explore and develop:

1.  **AI-Powered Travel Recommendations:**
    *   Implement machine learning algorithms to suggest personalized destinations, activities, and dining experiences based on user profiles, past trips, and declared preferences.
    *   Dynamic itinerary optimization using AI to suggest the most efficient routes and timings.

2.  **Enhanced Booking & Integration:**
    *   Direct integration with major flight, hotel, and activity booking APIs (e.g., Amadeus, Expedia, Viator) to allow booking directly from WanderSpark.
    *   Centralized management of all booking confirmations and tickets within the trip itinerary.

3.  **Real-time Budget Tracking & Expense Splitting:**
    *   Advanced budgeting features with automatic categorization of expenses.
    *   Integrated expense splitting tools for group trips, making it easy to track who owes whom.

4.  **Offline Access:**
    *   Allow users to access their trip itineraries and essential information offline, crucial for international travel without constant internet access.

5.  **Gamification & Badges:**
    *   Introduce gamified elements such as badges for visiting certain number of countries/cities, planning complex trips, or contributing high-quality content.
    *   Leaderboards for most active travelers or highest-rated content creators.

6.  **Internationalization (i18n):**
    *   Support multiple languages to make WanderSpark accessible to a global audience.

7.  **Advanced Mapping Features:**
    *   Public transport routing suggestions.
    *   Augmented reality features for discovering points of interest.
    *   Heatmaps showing popular areas or user-generated content hotspots.

8.  **Native Mobile Applications:**
    *   Develop dedicated iOS and Android applications for a truly native mobile experience.

9.  **Trip Scrapbooking & Journaling:**
    *   More sophisticated tools for creating digital scrapbooks and travel journals, combining text, photos, videos, and map data.

10. **Community Challenges & Group Trips:**
    *   Allow users to create and join community-driven travel challenges or pre-organized group trips.

This roadmap is dynamic and will evolve based on community feedback, technological advancements, and strategic priorities.

---

## License

WanderSpark - 84EL6SV is released under the MIT License. You are free to use, modify, and distribute this software, subject to the conditions outlined in the license.

See the [LICENSE](LICENSE.md) file for more details.

---

## Contact

Have questions, suggestions, or just want to connect?

*   **Email:** your.email@example.com
*   **GitHub:** [Your GitHub Profile](https://github.com/yourusername)
*   **Project Issues:** [GitHub Issues](https://github.com/yourusername/wanderspark-84EL6SV/issues)

Feel free to reach out! We'd love to hear from you.

---

## Acknowledgments

We extend our sincere gratitude to the following projects, communities, and resources that have made WanderSpark possible:

*   **Ruby on Rails Community:** For building and maintaining an incredible framework.
*   **Devise, Pundit, Ransack, StimulusJS, Bootstrap:** And all other open-source gems and libraries that form the backbone of this application.
*   **Google Maps Platform:** For providing powerful mapping and location services.
*   **The open-source community at large:** For fostering a collaborative environment that makes projects like WanderSpark a reality.
*   **Our Early Testers:** For their invaluable feedback and support.

Happy travels!

---