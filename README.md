# Prometheus - Software Licensing Marketplace

Prometheus is a full-stack web application built with Next.js that provides a marketplace for software licensing. It allows developers to upload and manage their software products, and users to purchase licenses for that software. The platform handles secure license key generation, automated distribution, and provides dashboards for both developers and users.

## Features

### For Users:
- **Marketplace:** Browse and search for available software.
- **Secure Checkout:** Purchase software licenses through a simulated secure checkout process.
- **User Dashboard:** View and manage all purchased software licenses.
- **Instant License Delivery:** Receive license keys immediately upon purchase.
- **Software Downloads:** Download purchased software directly from the user dashboard.

### For Developers:
- **Developer Dashboard:** An overview of total revenue, active licenses, software products, and customer count.
- **Software Management:** Add, view, and manage your software products.
- **File Uploads:** Upload software icons and distributable files to a secure S3-compatible storage (Minio).
- **Automated License Generation:** The system automatically generates a unique, secure license key for each purchase.
- **Sales and Activity Monitoring:** Track recent sales and license activations.

### Technical Features:
- **Role-Based Access Control:** Separate experiences for regular users and developers.
- **JWT Authentication:** Secure user authentication and session management.
- **RESTful API:** A comprehensive API for handling users, software, licenses, and purchases.
- **Database Backend:** Utilizes an Oracle Database with custom tables, sequences, procedures, and triggers to handle business logic efficiently.
- **S3-Compatible Storage:** Uses Minio for local development to handle file uploads, simulating a cloud storage environment.
- **Modern Frontend:** Built with Next.js, React, and Tailwind CSS for a responsive and modern user interface.
- **UI Components:** Leverages shadcn/ui for a consistent and accessible component library.

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/)
- **Database:** [Oracle Database](https://www.oracle.com/database/)
- **File Storage:** [Minio](https://min.io/) (S3-compatible)
- **Authentication:** [JWT](https://jwt.io/), bcryptjs
- **State Management:** [Zustand](https://zustand-demo.pmnd.rs/), React Context
- **Deployment:** Vercel (recommended)

## Project Structure

The project follows a standard Next.js `app` directory structure.

- `src/app/api/`: Contains all backend API routes.
- `src/app/(pages)/`: Different pages of the application (e.g., `marketplace`, `dashboard`).
- `src/components/`: Reusable React components, organized by feature.
- `src/db-init/`: SQL scripts for initializing the Oracle database schema, including tables, sequences, procedures, and triggers.
- `src/lib/`: Utility functions, database connection logic, and authentication helpers.
- `src/providers/`: React context providers, such as the `AuthProvider`.
- `docker-compose.yml`: Defines the Minio service for local object storage.

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- An Oracle Database instance
- Docker (for running Minio)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/thebigby10/prometheus.git
    cd prometheus
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env.local` file in the root of the project and add the necessary environment variables.

    ```env
    # Oracle Database Configuration
    ORACLE_USER=your_oracle_user
    ORACLE_PASSWORD=your_oracle_password
    ORACLE_HOST=localhost
    ORACLE_PORT=1521
    ORACLE_DATABASE=XEPDB1

    # JWT Secret
    JWT_SECRET=your_super_secret_jwt_key

    # S3/Minio Configuration
    S3_REGION=us-east-1
    S3_ENDPOINT=http://localhost:9000
    S3_ACCESS_KEY=admin
    S3_SECRET_KEY=12345678
    S3_BUCKET_NAME=file-bucket
    ```

4.  **Start the Minio service:**
    Run the following command to start the Minio container for S3-compatible file storage.

    ```bash
    docker-compose up -d
    ```

    You can access the Minio console at `http://localhost:9001` with the credentials `admin` / `12345678`. The `docker-compose` setup will automatically create a bucket named `file-bucket`.

5.  **Initialize the database:**
    Connect to your Oracle Database instance using a tool like SQL*Plus or SQL Developer and run the scripts located in the `src/db-init/` directory in the following order:
    1.  `01-tables.sql`
    2.  `02-sequences.sql`
    3.  `03-procedures.sql`
    4.  `04-triggers.sql`

    Alternatively, you can run the provided initialization script:
    ```bash
    node src/db-init/init.js
    ```

6.  **Run the development server:**
    ```bash
    npm run dev
    ```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Available Scripts

-   `npm run dev`: Starts the application in development mode.
-   `npm run build`: Builds the application for production.
-   `npm run start`: Starts a production server.
-   `npm run lint`: Runs the linter to check for code quality issues.

## How to Use

1.  **Sign Up:** Create a new account as either a "User" or a "Developer".
2.  **Developer Flow:**
    -   Log in with your developer account.
    -   Navigate to the **Developer Dashboard**.
    -   Click on "Add New Software" to upload your application's details, icon, and executable file.
    -   Your software will now be listed in the marketplace.
3.  **User Flow:**
    -   Log in with your user account.
    -   Go to the **Marketplace** to browse available software.
    -   Click on a product to view details and proceed to purchase.
    -   After a successful purchase, you can view your license key and download the software from your **User Dashboard**.
