# Help Desk Ticket Application

A full-featured help desk ticketing system built with ASP.NET MVC 5 and C#. This web application enables users to submit, track, and manage support tickets with role-based access control for regular users, staff, and administrators.

## Features

- **Ticket Management**: Create, view, edit, and delete support tickets
- **Priority Levels**: Categorize tickets as None, Low, Medium, or High priority
- **Ticket Status Tracking**: Open and Closed status with timestamps
- **User Authentication**: Secure login and registration system using ASP.NET Identity
- **Role-Based Access Control**: Three user roles with different permissions:
  - **Regular Users**: Create and view their own tickets
  - **Staff Users**: View and manage all tickets
  - **Admin Users**: Full access including ticket deletion
- **Ticket Notes**: Add notes and comments to tickets
- **User-Specific Views**: "Your Open Tickets" view for personalized ticket tracking
- **Responsive UI**: Bootstrap-based responsive design

## Tech Stack

- **Framework**: ASP.NET MVC 5
- **Language**: C#
- **Database**: Entity Framework with SQL Server LocalDB
- **Authentication**: ASP.NET Identity with OWIN
- **Frontend**:
  - Bootstrap 3
  - jQuery
  - Razor Views
- **IDE**: Visual Studio

## Requirements

- Visual Studio 2017 or later
- .NET Framework 4.5+
- SQL Server LocalDB (included with Visual Studio)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/HelpDeskTicketApplication.git
   cd HelpDeskTicketApplication
   ```

2. Open the solution in Visual Studio:
   ```
   CSFinal_bmiles.sln
   ```

3. Restore NuGet packages:
   - Right-click on the solution in Solution Explorer
   - Select "Restore NuGet Packages"

4. Update the database:
   - Open Package Manager Console (Tools > NuGet Package Manager > Package Manager Console)
   - Run: `Update-Database`

5. Build and run the application (F5)

## Test Accounts

The application comes with pre-configured test accounts:

| Role | Email | Password |
|------|-------|----------|
| Regular User | ben@test.com | 1!Strong |
| Staff User | test@test.com | 1!Strong |
| Administrator | admin@test.com | 1!Strong |

## Usage

### Creating a Ticket
1. Log in with any account
2. Navigate to Tickets
3. Click "Create New"
4. Enter ticket message and priority
5. Submit the ticket

### Managing Tickets
- **View All Tickets**: Navigate to the Tickets index page
- **View Your Tickets**: Click "Your Open Tickets" for personal tickets
- **View Details**: Click "Details" on any ticket
- **Close Ticket**: Use the Close action to mark a ticket as resolved
- **Delete Ticket**: Admin-only feature to remove tickets

## Project Structure

```
HelpDeskTicketApplication/
├── CSFinal_bmiles/
│   ├── App_Start/
│   │   ├── BundleConfig.cs      # CSS/JS bundling
│   │   ├── FilterConfig.cs       # MVC filters
│   │   ├── IdentityConfig.cs     # Identity configuration
│   │   ├── RouteConfig.cs        # URL routing
│   │   └── Startup.Auth.cs       # OWIN authentication
│   ├── Controllers/
│   │   ├── AccountController.cs  # Login/Register
│   │   ├── HomeController.cs     # Home pages
│   │   ├── ManageController.cs   # User management
│   │   └── TicketsController.cs  # Ticket CRUD operations
│   ├── Models/
│   │   ├── Ticket.cs             # Ticket entity
│   │   ├── TicketNote.cs         # Ticket notes entity
│   │   ├── AssignedUser.cs       # User assignment
│   │   ├── IdentityModels.cs     # User/Role models
│   │   └── *ViewModels.cs        # View models
│   ├── Views/
│   │   ├── Account/              # Login/Register views
│   │   ├── Home/                 # Home page views
│   │   ├── Manage/               # User management views
│   │   ├── Tickets/              # Ticket management views
│   │   │   ├── Index.cshtml      # Ticket list
│   │   │   ├── Create.cshtml     # New ticket form
│   │   │   ├── Details.cshtml    # Ticket details
│   │   │   ├── Edit.cshtml       # Edit ticket
│   │   │   ├── Delete.cshtml     # Delete confirmation
│   │   │   ├── Close.cshtml      # Close confirmation
│   │   │   └── YourOpenTickets.cshtml  # User's tickets
│   │   └── Shared/               # Layout and partials
│   ├── Migrations/               # EF Code First migrations
│   └── Global.asax.cs            # Application startup
├── CSFinalTests/                 # Unit tests
├── packages/                     # NuGet packages
└── CSFinal_bmiles.sln            # Solution file
```

## Database Schema

### Ticket
| Column | Type | Description |
|--------|------|-------------|
| TicketId | int | Primary key |
| Message | string | Ticket description (multiline) |
| Date | DateTime | Creation date |
| ClosedDate | DateTime? | Closure date (nullable) |
| Priority | int | 0=None, 1=Low, 2=Medium, 3=High |
| UserId | string | Creator's user ID |

### TicketNote
| Column | Type | Description |
|--------|------|-------------|
| NoteID | int | Primary key |
| NoteMessage | string | Note content |
| NoteTime | DateTime | Note timestamp |
| UserId | string | Note author's ID |
| Ticket | Ticket | Foreign key to Ticket |

## API Endpoints

| Method | Route | Description | Access |
|--------|-------|-------------|--------|
| GET | /Tickets | List all tickets | All authenticated |
| GET | /Tickets/YourOpenTickets | List user's open tickets | All authenticated |
| GET | /Tickets/Create | New ticket form | All authenticated |
| POST | /Tickets/Create | Submit new ticket | All authenticated |
| GET | /Tickets/Details/{id} | View ticket details | All authenticated |
| GET | /Tickets/Edit/{id} | Edit ticket form | All authenticated |
| POST | /Tickets/Edit/{id} | Update ticket | All authenticated |
| GET | /Tickets/Delete/{id} | Delete confirmation | Admin only |
| POST | /Tickets/Delete/{id} | Delete ticket | Admin only |
| GET | /Tickets/Close/{id} | Close ticket | All authenticated |

## License

This project was created as a final project for Spring 2018 and is available for educational purposes.

## Author

Created by Benjamin Miles - Spring 2018
