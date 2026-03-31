# Assignment: White Labelling – Label Studio

## Objective
To clone the official Label Studio repository, ensure it runs locally, and replace the existing Label Studio logo and branding with the Mercedes-Benz logo across the application UI.

## Steps Followed

1. **Initial Setup and Port Configuration:**
   - Attempted to start the project using Docker Compose (`docker-compose up -d`).
   - Identified a port conflict on the default port `8080`.
   - Modified `docker-compose.yml` to map host port `8088` to container port `8085`.
   - Started the containers successfully, making the application available at `http://localhost:8088`.

2. **Identifying Branding Assets:**
   - Searched the codebase for instances of the Label Studio logo and text.
   - Identified that the UI is composed of both Django templates (for login, error pages, and base layout) and a compiled React frontend (for the main application interface).

3. **Updating Django Templates (Login & Pages):**
   - **Login Page (`user_base.html`)**: Removed the hardcoded inline SVG of the Label Studio logo and replaced it with an `<img>` tag pointing to the requested Mercedes-Benz Pinterest image. Also updated the tagline to *“The Official Mercedes-Benz Data Annotation Platform”*.
   - **Base Template (`base.html`)**: Updated the HTML `<title>`, `<meta name="author">`, and the JavaScript variable `page_title` from "Label Studio" to "Mercedes-Benz".
   - **Error Pages (`403.html`, `404.html`, `500.html`)**: Updated edge-case page titles to "Mercedes-Benz".

4. **Dynamic Frontend Override (React Navbar):**
   - The main application navbar is compiled via Webpack into a React bundle. Rebuilding the entire Docker image takes significant time.
   - To efficiently replace the logo in the React application, a JavaScript `MutationObserver` and custom CSS were injected into the head of `base.html`.
   - This script dynamically detects when React renders the original logo, hides the old SVG via CSS (`display: none !important`), and injects custom "Mercedes-Benz" font text and a clean inline star SVG emblem dynamically into the DOM tree.

5. **Deploying Changes to the Container:**
   - Transferred the updated files directly into the running Docker container using the `docker cp` command to apply the changes instantly without a full image rebuild.

## Files Modified

1. **`docker-compose.yml`**
   - *Change:* Updated the `ports` mapping for the `nginx` service from `8080:8085` to `8088:8085`.
2. **`label_studio/users/templates/users/new-ui/user_base.html`**
   - *Change:* Replaced the SVG logo with the specified Mercedes-Benz image and updated the welcome text.
3. **`label_studio/templates/base.html`**
   - *Change:* Updated page titles, meta properties, and injected the `MutationObserver` script and CSS for replacing the dynamic React navbar logo.
4. **`web/apps/labelstudio/src/assets/images/logo.svg`**
   - *Change:* Replaced source logo file with a Mercedes-Benz SVG alternative (for future potential rebuilds).
5. **`label_studio/templates/403.html`, `label_studio/templates/404.html`, `label_studio/templates/500.html`**
   - *Change:* Updated `<title>` tags to display "Mercedes-Benz".
