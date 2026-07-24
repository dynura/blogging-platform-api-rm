# Blogging Platform API (Node.js & Express)

This repository contains my completed backend API solution to the [Blogging Platform API](https://roadmap.sh/projects/blogging-platform-api) challenge on roadmap.sh, built with Node.js and Express to deliver robust RESTful endpoints for managing blog posts and categories. I reused the same initial structure as [Personal Blog](https://github.com/dynura/personal-blog-rm) for this project.

## Features
- **RESTful API Architecture**: Built with Express providing structured JSON endpoints (`/posts`, `/categories`) for full post management and filtering.  
- **Search & Filtering Engine**: Dynamic querying support allowing clients to filter blog posts by tags/categories or perform keyword searches across titles and content.  
- **Robust Request Validation**: Middlewares ensuring incoming JSON payloads satisfy all required schemas before persisting data.  
- **Standardized HTTP Responses**: Strict adherence to HTTP status codes (`200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`) and structured JSON error messages.

## Requirements Met
- **Full CRUD API Operations**: Complete endpoints for creating, retrieving, updating, and deleting blog posts stored persistently in JSON format.
- **Term & Category Filtering**: Clean route design enabling article retrieval filtered by term parameters (e.g., `?term=tech`).
- **Data Integrity & Schema Validation**: Guarantees incoming requests contain valid fields (`title`, `content`, `category`, `tags`) before saving.
- **Error Handling & Middleware**: Graceful handling of invalid IDs, missing parameters, and unexpected server errors with informative JSON payloads.

## How to Run
1. Make sure you have **Node.js** installed.
2. Clone or download the repository and install dependencies:
    ```bash
    npm install
    ```
3. Create a `.env` file in the root folder (optional/if needed for environment settings):
    ```env
    PORT=3000
    ```
4. Start the server using your terminal:
    ```bash
    node server.js
    ```
5. Test the API endpoints using **Thunder Client**, **Postman**, or `curl` at `http://localhost:3000`.