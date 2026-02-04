# Oh My Face

A simple Flask-based web application that compares two images to determine if they contain the same face using the `face_recognition` library.

## Features

- Upload an "original face" image and a "photo" to compare.
- Uses state-of-the-art face recognition to determine if the faces match.
- Simple web interface for easy interaction.

## Prerequisites

- Python 3.x
- `dlib` (required by `face_recognition`)
- `face_recognition`
- `Flask`

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd repo-heijvxhvymp9xx6xyrbdtmz5
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create the `uploads` directory:
   ```bash
   mkdir uploads
   ```

   *Note: Installing `dlib` can be complex on some systems. You might need to install `cmake` first.*

## Usage

1. Start the Flask application:
   ```bash
   python app.py
   ```

2. Open your web browser and navigate to `http://127.0.0.1:5000`.

3. Upload the two images you wish to compare and click "Submit".

## Project Structure

- `app.py`: The main Flask application.
- `requirements.txt`: List of Python dependencies.
- `templates/`: Directory containing HTML templates.
  - `index.html`: The main upload page.
  - `result.html`: The page displaying the comparison result.
