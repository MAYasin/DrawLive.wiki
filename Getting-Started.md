# Contents
1. [Prerequisites](#Prerequisites)
2. [Cloning the Repository](#Cloning-the-Repository)
3. [Setting Up the Project](#Setting-Up-the-Project)
4. [Running DrawLive Locally](#Running-DrawLive-Locally)

## Prerequisites
Before proceeding, please ensure that you have the following prerequisites installed on your system:

1. Node.js: DrawLive is built using Next.js and requires Node.js to be installed. You can download and install Node.js from the official website: https://nodejs.org

2. Git: You will need Git to clone the DrawLive repository. You can download Git from the official website: https://git-scm.com

3. Docker **(only reuired to run the wiki)**: DrawLive can also be run in a Docker container. If you prefer running DrawLive using Docker, please make sure you have Docker installed on your system. You can download and install Docker from the official website: https://www.docker.com

## Cloning the Repository
1. Open your preferred command-line interface or terminal.
2. Navigate to the directory where you want to clone the DrawLive repository.
3. Run the following command to clone the repository:
```
git clone https://github.com/MAYasin/DrawLive.git
```
4. Once the repository is cloned, navigate into the drawlive directory:
```
cd DrawLive
```

## Setting Up the Project
Open two command-line interface or terminal, one for the server and the other for the client.
### Server
1. Once you are in the root directory, navigate to the server directory:
```
cd server
```
2. Install the project dependencies by running the following command:
```
npm install
```

#### Using Docker
1. If you are using docker skip step 2, and ensure docker is installed.

### Client
1. Once you are in the root directory, navigate to the client directory:
```
cd client
```
2. Install the project dependencies by running the following command:
```
npm install
```

## Running DrawLive Locally
### Server
1. After the dependencies are installed, you can start the DrawLive application by running the following command:
```
npm run dev
```

#### Using Docker
1. If you are using docker skip step 1, and ensure docker is installed, then run the following command:
```
docker compose up
```

---
This command will start the development server, and you should see a message indicating that the server is running.

### Client
1. After the dependencies are installed, you can start the DrawLive application by running the following command:
```
npm run dev
```
2. This command will start the development server, and you should see a message indicating that the server is running.

---

Finally open your web browser and visit http://localhost:3000 to access DrawLive locally.