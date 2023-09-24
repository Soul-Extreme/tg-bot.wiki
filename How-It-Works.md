
## Contents

1. [Overview](#overview)
2. [Technology](#technology)
2. [Commands](#commands)
3. [Database](#database)

***



# Overview

<p align="left">
The Soul Extreme Telegram bot is built to use serverless resources. This is primarily to minimise costs as the traffic coming through the bot is unpredictable.
</p>

<blockquote>
  <h3> Features </h3>

   - Semi-automated Registration integration with Google Forms
   - Simple Authentication
   - Integrated payment service
   - Event Schedule Viewer
   - Semi-automated Attendance taking
</blockquote>


<b>
  <ins>
  High-Level Architecture
  </ins>
</b>

<p align="center">
  <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_high-level-arch.png" width="1000"/>
</p>

# Technology
<br/>

<p align="left">
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg" width="50"/>
  <br/>
  The lambdas functions invoked by the bot is written in Python.
</p>
<br/>

<p align="left">
  <img src="https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg" width="50"/>
  <br/>
  Amazon Web Services serverless resources are used as a platform to run our code and store our data.
</p>
<br/>

<p align="left">
  <img src="https://www.svgrepo.com/show/354334/serverless.svg" width="50"/>
  <br/>
  Serverless Framework is used for setup and deployment of AWS Lambda resources, as well as linking lambdas to the DynamoDB.
</p>
<br/>

<p align="left">
  <img src="https://static-00.iconduck.com/assets.00/file-type-terraform-icon-1821x2048-mbxeegff.png" width="50"/>
  <br/>
  Terraform is Infrastructure-as-Code (IaC) that is used for provisioning and defining the DynamoDB Tables.
</p>
<br/>

# Commands

<details>
  <summary>
    <b><ins>
    Command Flow Diagram
    </ins></b>
  </summary>

  <p align="left">
    <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_flow.png"/>
  </p>
</details>

### /start

<p align="left">
  <img src=""/>
</p>

### /credits

<p align="left">
  <img src=""/>
</p>

### /schedule

<p align="left">
  <img src=""/>
</p>

## Admin commands

### /startAttendance

<p align="left">
  <img src=""/>
</p>

### /endAttendance

<p align="left">
  <img src=""/>
</p>

### /viewEvents

<p align="left">
  TODO
</p>

### /addEvent

<p align="left">
  TODO
</p>

### /editEvent

<p align="left">
  TODO
</p>

### /removeEvent

<p align="left">
  TODO
</p>

# Database

| Table Name | Description |
|:---:|:---:|
| [Personal Particulars](#personal-particulars-table) | Stores the personal particulars of each member |
| [Member Profile](#member-profile-table) | Stores the member profile details, such as admin access and credits |
| [Events](#events-table) | Stores all internal and external events, including classes |
| [Payments](#payments-table) | Storage for payment receipts |
| [Attendance](#attendance-table) | Temporary attendance table to store attendees while attendance is being taken |

<details>
  <summary>
    <h3 align="center">Personal Particulars Table</h3>
  </summary>

  <p align="center">
    <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_db-table-pp.png"/>
  </p>
</details>

<details>
  <summary>
    <h3 align="left">Member Profile Table</h3>
  </summary>

  <p align="center">
    <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_db-table-mp.png"/>
  </p>
</details>

<details>
  <summary>
    <h3 align="left">Events Table</h3>
  </summary>

  <p align="center">
    <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_db-table-events.png"/>
  </p>
</details>

<details>
  <summary>
    <h3 align="left">Payments Table</h3>
  </summary>

  <p align="center">
    <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_db-table-payments.png"/>
  </p>
</details>

<details>
  <summary>
    <h3 align="left">Attendance Table</h3>
  </summary>

  <p align="center">
    <img src="https://github.com/diren-13/se-tg-bot/blob/main/assets/Diagrams/se-tg-bot_db-table-attendance.png"/>
  </p>
</details>