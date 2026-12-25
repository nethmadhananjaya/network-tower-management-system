# Project Name - Network Tower (Site) Management System for Engenuity Telco Pvt Ltd 📡
# Batch - WD_B01

#### Brief Description of Project - 
The Network Tower Site Management System is a software-based tool designed to manage and maintain the network tower sites of Engnuity Telco Pvt Limited. The system consists of eight main functions that ensure efficient management and utilization of resources, compliance with regulations, and maintenance of financial health.

The Network Tower (Site) Information Management System is responsible for keeping track of all the relevant information about network tower sites. This includes location, tower height, number of antennas, and other important data that is essential for identifying the optimal location for the tower.

The Finance Management function holds the duty of overseeing all financial aspects of network tower sites. It encompasses the collection of revenues and expenses and utilizes this information to determine profits and losses on each site. By ensuring proper financial management, this function effectively contributes to the preservation of the financial stability of network tower sites.

The Contractor Information Management function is responsible for managing all contractor information. 

The Environment Health and Safety Management function is responsible for ensuring that all network tower sites comply with environmental and safety regulations. This function includes monitoring hazardous materials, conducting safety inspections.

The Contact Information System function is responsible for managing all contact information for employees, contractors, and client. This function ensures effective communication between parties involved in network tower site management.

The Transport Management function is responsible for managing all aspects of transportation related to network tower sites. This includes tracking vehicles, scheduling deliveries, and ensuring efficient transportation of equipment and supplies.

The Staff Management function is responsible for managing all aspects of the workforce, including employee information, schedules, and payroll. This function ensures efficient utilization of staff and resources.

Finally, the Document Management System function is responsible for managing all documents related to network tower sites, including contracts, permits, and other necessary paperwork. This function ensures that all documentation is in place and accessible for compliance and regulatory purposes.

In conclusion, the Network Tower Site Management System is an essential tool for Engnuity Telco Pvt Limited, ensuring efficient management of network tower sites, regulatory compliance, and financial health.
#### Technologies used - MERN Stack 

## Technology Stack

- **Frontend:** React.js, Material UI, Redux Toolkit
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens (JWT) and bcryptjs

## Repository Structure

```text
network-tower-management-system/
├── Network_Tower_Management_System/
│   ├── client/                 # React frontend
│   └── server/                 # Express API and MongoDB models/routes
├── media/                      # Project documents and README images
├── .gitignore
├── LICENSE
└── README.md
```

## System Requirements

Install the following before setting up the project:

1. **Node.js (LTS)** and npm – https://nodejs.org/
2. **Git** – https://git-scm.com/downloads
3. **Visual Studio Code** or another code editor – https://code.visualstudio.com/
4. **MongoDB** – either a MongoDB Atlas cluster or a local MongoDB Community Server installation.

Check that Node.js and npm are available:

```bash
node --version
npm --version
```

## Setup and Installation

### 1. Clone the repository

Open a terminal and run:

```bash
git clone https://github.com/<YOUR-GITHUB-USERNAME>/network-tower-management-system.git
cd network-tower-management-system
```

Replace `<YOUR-GITHUB-USERNAME>` with the GitHub account or organization that owns the repository. If you downloaded the source as a ZIP file instead, extract it and open the extracted `network-tower-management-system` folder.

### 2. Configure MongoDB

Use either MongoDB Atlas or a local MongoDB server.

**MongoDB Atlas:** Create a cluster, create a database user, allow your development machine's IP address in Network Access, and copy the application's connection string. Replace the username, password and database name with your own values. If the password contains special characters, URL-encode them in the connection string.

**Local MongoDB:** Start your local MongoDB service and use a connection string such as:

```text
mongodb://127.0.0.1:27017/network_tower_management
```

### 3. Configure the backend environment

Open a terminal in the project root and move to the backend directory:

```bash
cd Network_Tower_Management_System/server
```

Create a file named `.env` inside this `server` directory. Add the following values:

```env
MONGODB_URI=mongodb+srv://<DB_USERNAME>:<DB_PASSWORD>@<CLUSTER_HOST>/network_tower_management?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_long_random_secret
PORT=4000
```

For a local MongoDB installation, replace the `MONGODB_URI` value with the local connection string shown above. Replace all placeholders with your own values. `JWT_SECRET` must be a private, randomly generated secret.

**Security:** Never commit `.env` or publish database credentials, JWT secrets, or real user passwords. The repository ignores environment files; keep your actual credentials only in your local `server/.env` file.

### 4. Install backend dependencies

While your terminal is in `Network_Tower_Management_System/server`, run:

```bash
npm install
```

### 5. Start the backend

In the same backend directory, run:

```bash
npm start
```

The server connects to MongoDB and then listens on port `4000`. Keep this terminal open while using the application. If the database connection fails, check that MongoDB is running, the connection string is correct, and your IP address is allowed by Atlas Network Access.

### 6. Install frontend dependencies

Open a **second terminal**. From the repository root, run:

```bash
cd Network_Tower_Management_System/client
npm install
```

### 7. Start the frontend

In that second terminal, run:

```bash
npm start
```

The React development server should open the application in your browser. If it does not open automatically, visit:

```text
http://localhost:3000
```

The frontend's `package.json` configures its development proxy to send `/api` requests to `http://localhost:4000`.

## Running the System Later

After dependencies have been installed and the backend `.env` file has been configured, start the application using two terminals each time:

**Terminal 1 – Backend**

```bash
cd Network_Tower_Management_System/server
npm start
```

**Terminal 2 – Frontend**

```bash
cd Network_Tower_Management_System/client
npm start
```

Then open http://localhost:3000.

## Login and Database Notes

The backend authenticates users against staff records in MongoDB through the `/api/signroute/signin` endpoint. The source currently provides a sign-in route; it does not provide a public sign-up/registration endpoint or a documented default username and password. You therefore need a valid staff account already created in the database. Ask the project administrator for an authorized account or have the development team provision one securely. Do not publish real credentials in this README.

## Troubleshooting

| Problem | What to check |
|---|---|
| `node` or `npm` is not recognized | Install Node.js LTS, then restart the terminal. |
| MongoDB connection error | Check `MONGODB_URI`, database credentials, network access rules, and that the database service is running. |
| `JWT_SECRET` is undefined | Confirm that `server/.env` exists and contains `JWT_SECRET`. Restart the backend after editing it. |
| Port 4000 is already in use | Stop the other process using port 4000 or configure a free port and update the frontend proxy accordingly. |
| Port 3000 is already in use | Stop the other React development server or accept the alternate port offered by React. |
| `Cannot find module` | Run `npm install` in the relevant `server` or `client` directory. |
| Login returns invalid credentials | Confirm that the staff account exists and that its password is stored using the password-hashing method expected by the backend. |

## Project Documentation

Project proposal, charter and final report documents are stored in the `media/` directory.
 

<table class="styled-table" align="center">
    <thead>
        <tr>
              <th>Name with Initials</th>
            <th>Registration Number</th>
            <th>Contact Phone Number</th>
            <th>Email</th>
            <th>Badge</th>
        </tr>
    </thead>
    <tbody>
        <tr class=""active-row>
            <td>Bandara K.M.V.T</td>
            <td>IT21266300</td>
            <td>0714397766</td>
            <td>it21266300@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Leader-red"></td>
        </tr>
        <tr>
            <td>Bandara R.M.D.L</td>
            <td>IT21266096</td>
            <td>0716816224</td>
            <td>it21266096@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
        </tr>
          <tr>
            <td>Chandrasena H.M.K.G.J.K </td>
            <td>IT21268830</td>
            <td>0779273741</td>
            <td>it21268830@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
        </tr>
        <tr>
            <td>Kiriwaththuduwa K.C.N</td>
            <td>IT21298158</td>
            <td>0701399308</td>
            <td>it21298158@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
        </tr>
         <tr>
            <td>Chamodya W.A.H</td>
            <td>IT21355882</td>
            <td>0767536025</td>
            <td>it21355882@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
         </tr>
        <tr>
            <td>Wimalarathna D.M.A.T</td>
            <td>IT21238444</td>
            <td>0701399308</td>
            <td>it21238444@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
         </tr>
         <tr>
            <td>Nanayakkara A.A.R</td>
            <td>IT21700156</td>
            <td>0719663229</td>
            <td>it21700156@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
        </tr>
         <tr>
            <td>Senadheera W.D.N.D</td>
            <td>IT21220388</td>
            <td>0702774093</td>
            <td>it21220388@my.sliit.lk</td>
            <td><img src="https://img.shields.io/badge/⭐-Member-blue"></td>
        </tr>
        <!-- and so on... -->
    </tbody>
</table>
