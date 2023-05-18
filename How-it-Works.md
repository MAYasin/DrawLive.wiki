# Contents
1. [Setup & Installation](#Setup-&-Installation)
2. [Code Implementation](#Code-Implementation)

# Setup & Installation
To set up and install DrawLive, follow the steps below. Make sure you have two separate consoles open: one for the server and another for the client.

## Server
1. Create a new folder or repository called drawlive and navigate into it in the console.

2. Initialize a new Node.js project by running the following command:
```
npm init
```
3. When prompted, provide the necessary information or press enter to accept the default values.

4. Install the required packages for the server using the following command:
```
npm install express nodemon socket.io ts-node @types/express @types/node
```

5. Once the installation is complete, your package.json should look like the following:
```json:
{
  "name": "server",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node dist/index.js",
    "dev": "nodemon src/index.ts",
    "build": "tsc",
    "ts.check": "tsc --project tsconfig.json",
    "add-build": "git add dist",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "@types/express": "^4.17.17",
    "@types/node": "^18.16.3"
  },
  "dependencies": {
    "express": "^4.18.2",
    "nodemon": "^2.0.22",
    "socket.io": "^4.6.1",
    "ts-node": "^10.9.1"
  }
}
```
6. You have successfully set up the server-side of DrawLive.

## Client
1. In the second console, create a new Next.js app with the following command:
```
npx create-next-app client
```
2. Navigate into the client directory:
```
cd client
```
3. Install the required packages for the client using the following command:
```
npm install @fortawesome/fontawesome-svg-core @fortawesome/free-brands-svg-icons @fortawesome/free-solid-svg-icons @fortawesome/react-fontawesome react-color @types/react-color socket.io-client
```
4. Once the installation is complete, your package.json should look like the following:
```json:
{
  "name": "client",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "@fortawesome/fontawesome-svg-core": "^6.4.0",
    "@fortawesome/free-brands-svg-icons": "^6.4.0",
    "@fortawesome/free-brands-svg-icons": "^6.4.0",
    "@fortawesome/free-solid-svg-icons": "^6.4.0",
    "@fortawesome/react-fontawesome": "^0.2.0",
    "@types/node": "18.16.3",
    "@types/react": "18.2.0",
    "@types/react-dom": "18.2.1",
    "autoprefixer": "10.4.14",
    "babel-plugin-macros": "^3.1.0",
    "eslint": "8.39.0",
    "next": "^13.4.1",
    "postcss": "8.4.23",
    "react": "^18.2.0",
    "react-color": "^2.19.3",
    "react-dom": "^18.2.0",
    "socket.io-client": "^4.6.1",
    "tailwindcss": "3.3.2",
    "typescript": "5.0.4"
  },
  "devDependencies": {
    "@types/react-color": "^3.0.6",
    "eslint-config-next": "^13.4.1",
    "postcss-nesting": "^11.2.2"
  }
}
```

## Code Implementation

### Server
To set up the server for DrawLive, follow these steps:

1. Create a folder called `src` inside your server directory.

2. Inside the `src` folder, create an `index.ts` file.

3. Open the index.ts file and add the following code to set up Express and the server:
```ts:
import express, { Request, Response } from 'express'

const http = require('http')
const app = express()
const port = process.env.PORT || 5000
const server = http.createServer(app)

import { Server } from 'socket.io'
```

4. Next, create some test endpoints to ensure the server is running correctly:
```ts:
app.get('/', (_req: Request, res: Response) => {
    return res.send('Express Typescript on Vercel')
})

app.get('/ping', (_req: Request, res: Response) => {
    return res.send('pong 🏓')
})
```

5. Now, set up Socket.IO with a custom messaging protocol:
```ts:

const io = new Server(server, {
    cors: {
        origin: '*',
    }
})

type Point = {x: number, y: number}

type Drawline = {
    prevPoint: Point | null,
    currentPoint: Point,
    color: string,
    strokeWidth: number,
    brushType: string,
}

io.on('connection', (socket) => {

    socket.on('client-ready', () => {
        socket.broadcast.emit('get-canvas-state')
    })

    socket.on('canvas-state', (state) => {
        //console.log('received canvas state')
        socket.broadcast.emit('canvas-state-from-server', state)
    })

    socket.on('draw-line', ({prevPoint, currentPoint, color, strokeWidth, brushType}: Drawline) => {
        socket.broadcast.emit('draw-line', {prevPoint, currentPoint, color, strokeWidth, brushType})
    })

    socket.on('clear-canvas', () => io.emit('clear-canvas'))
})

server.listen(port, () => {
    return console.log(`Server is listening on ${port}`)
})
```
6. You have successfully set up the server for DrawLive. The server is now ready to handle socket connections, receive canvas state updates, and emit drawing actions to connected clients.

## Client

1. Import the necessary dependencies, including React, custom hooks, Socket.IO client, and UI components.
```ts:
'use client'

import { useDraw } from '@/hooks/useDraw';
import { drawLine } from '@/utils/drawLine';
import React, { FunctionComponent, useEffect, useState } from 'react';
import { io } from 'socket.io-client'
import Navbar from './navbar';

import ColorPicker from './components/colorpicker';
import StrokeOptions, { strokeOptions } from './components/stoke-options';
import BrushOptions, { brushOptions } from './components/brush-options';
```

2. Then set up a connection with the server using Socket.IO:
```ts:
const port = 'https://draw-live-server.onrender.com'|| 'http://localhost:5000'
const socket = io(port)
```
3. Next define the state variables:
```ts:
interface PageProps {}

type DrawLineProps = {
    prevPoint: Point | null
    currentPoint: Point
    color: string,
    strokeWidth: number,
    brushType: string
}
```
4. Then build and export the Page:
```ts:
const Page: FunctionComponent<PageProps> = () => {

    const [color, setColor] = useState<string>('#000')
    const [strokeWidth, setActiveStrokeOption] = useState(strokeOptions[0].stroke);
    const [brushType, setActiveBrushOption] = useState(brushOptions[0]);

    const handleStrokeOptionChange = (option: number) => {
        setActiveStrokeOption(option);
    };

    const handleBrushOptionChange = (option: string) => {
        setActiveBrushOption(option);
    };

    const { canvasRef, onMouseDown, clearCanvas } = useDraw(createLine)

    useEffect(() => {
        const ctx = canvasRef.current?.getContext('2d')
        socket.emit('client-ready')

        socket.on('get-canvas-state', () => {
            if(!canvasRef.current?.toDataURL) return

            socket.emit('canvas-state', canvasRef.current.toDataURL())
        })

        socket.on('canvas-state-from-server', (state: string) => {
            const img = new Image()
            img.src = state

            img.onload = () => {
                ctx?.drawImage(img, 0, 0)
            }
        })

        socket.on('draw-line', ({prevPoint, currentPoint, color, strokeWidth, brushType}: DrawLineProps) => {
            if(!ctx) return

            drawLine({prevPoint, currentPoint, ctx, color, strokeWidth, brushType})
        })

        socket.on('clear-canvas', clearCanvas)

        return () => {
            socket.off('get-canvas-state')
            socket.off('canvas-state-from-server')
            socket.off('draw-line')
            socket.off('clear-canvas')
        }

    }, [canvasRef, clearCanvas])

    function saveImage() {
        const link = document.createElement('a')
        link.href = canvasRef.current?.toDataURL() || ''
        link.download = 'canvas.png'
        link.click()
    }

    function createLine({prevPoint, currentPoint, ctx}: Draw) {
        socket.emit('draw-line', ({prevPoint, currentPoint, color, strokeWidth, brushType}))
        drawLine({prevPoint, currentPoint, ctx, color, strokeWidth, brushType})
    }

    return (
        <div className='flex flex-col h-screen w-screen overflow-hidden'>
            <Navbar />
            <div className='tool-bar py-3 pl-7 my-3 ml-6 md:mr-6 flex md:justify-center items-center rounded-l-full md:rounded-r-full'>              
                <div className='tool-bar-child flex overflow-scroll'>
                    <BrushOptions onOptionChange={handleBrushOptionChange} />
                    <div className="divider border rounded-md bg-gray-700 mr-2"></div>
                    <StrokeOptions onOptionChange={handleStrokeOptionChange} />
                    <div className="divider border rounded-md bg-gray-700 mr-2"></div>
                    <ColorPicker color={color} onChange={(e) => setColor(e)} />
                    <div className="divider border rounded-md bg-gray-700 mr-2"></div>
                    <div className='bg-red-400 text-white whitespace-nowrap border rounded-md h-10 px-3 flex justify-center items-center hover:bg-red-600 cursor-pointer mr-2' onClick={() => socket.emit('clear-canvas')}>
                        <span>Clear Canvas</span>
                    </div>
                    <div onClick={saveImage} className='bg-purple-400 text-white whitespace-nowrap border rounded-md h-10 px-3 flex justify-center items-center hover:bg-purple-600 cursor-pointer mr-2'>
                        <span>Save Image</span>
                    </div>
                </div>
            </div>
            <div className='flex justify-center items-center w-full h-full overflow-auto'>
                <canvas
                ref={canvasRef} 
                onMouseDown={onMouseDown}
                width={750}
                height={750}
                className='rounded-md bg-white shadow-sm'/>
            </div>          
        </div>
    );
}
 
export default Page;
```