# oddball-code-challenge-repo-1770329174517-doe-senior-full-stack-engineer

# Coding Challenge

## Problem Description
Hello John, this coding challenge is designed for the Senior Full Stack Engineer position you are applying for. This challenge is of intermediate level and will test your skills in developing a simple AI-driven web application.

## Requirements
You are required to build a simple task management application that allows users to create, update, and delete tasks. Additionally, you must implement an AI feature that suggests task priorities based on the task descriptions. The application should have a front-end built with React and a back-end using Node.js and Express. You will also need to set up a basic AWS infrastructure using Terraform to deploy the application.

## Technical Specifications  
- Front-end: React (create-react-app)
- Back-end: Node.js with Express
- Database: MongoDB (local or hosted)
- AI Implementation: Use a basic Natural Language Processing (NLP) library to analyze task descriptions and suggest priorities.
- AWS: Use Terraform to set up an S3 bucket for static file hosting and a DynamoDB table for task storage.

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const cors = require('cors');

const app = express();
app.use(cors());
app.use(bodyParser.json());

mongoose.connect('mongodb://localhost:27017/tasks', { useNewUrlParser: true, useUnifiedTopology: true });

const taskSchema = new mongoose.Schema({
    title: String,
    description: String,
    priority: String
});

const Task = mongoose.model('Task', taskSchema);

app.get('/tasks', async (req, res) => {
    const tasks = await Task.find();
    res.json(tasks);
});

app.post('/tasks', async (req, res) => {
    const task = new Task(req.body);
    await task.save();
    res.status(201).send(task);
});

app.delete('/tasks/:id', async (req, res) => {
    await Task.deleteOne({ _id: req.params.id });
    res.status(204).send();
});

app.listen(5000, () => {
    console.log('Server is running on port 5000');
});
```

### File 2: `App.js`
```javascript
import React, { useState, useEffect } from 'react';
import './App.css';

function App() {
    const [tasks, setTasks] = useState([]);
    const [task, setTask] = useState({ title: '', description: '' });

    const fetchTasks = async () => {
        const response = await fetch('http://localhost:5000/tasks');
        const data = await response.json();
        setTasks(data);
    };

    const addTask = async () => {
        await fetch('http://localhost:5000/tasks', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(task)
        });
        fetchTasks();
        setTask({ title: '', description: '' });
    };

    const deleteTask = async (id) => {
        await fetch(`http://localhost:5000/tasks/${id}`, {
            method: 'DELETE'
        });
        fetchTasks();
    };

    useEffect(() => {
        fetchTasks();
    }, []);

    return (
        <div className="App">
            <h1>Task Manager</h1>
            <input 
                type="text" 
                value={task.title} 
                onChange={(e) => setTask({ ...task, title: e.target.value })} 
                placeholder="Title" 
            />
            <textarea 
                value={task.description} 
                onChange={(e) => setTask({ ...task, description: e.target.value })} 
                placeholder="Description" 
            />
            <button onClick={addTask}>Add Task</button>
            <ul>
                {tasks.map(t => (
                    <li key={t._id}>
                        {t.title} - {t.priority}
                        <button onClick={() => deleteTask(t._id)}>Delete</button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

### File 3: `terraform/main.tf`  
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "task_bucket" {
  bucket = "task-manager-bucket"
  acl    = "private"
}

resource "aws_dynamodb_table" "task_table" {
  name         = "Tasks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}
```

## Sample Data
```csv
id,title,description,priority
1,Buy groceries,Get milk and eggs,High
2,Walk the dog,Take the dog for a walk,Medium
3,Finish project,Complete the AI task management project,High
```

## Evaluation Criteria
- Correctness of the functionality
- Code quality and structure
- Proper use of React hooks and state management
- Implementation of the AI feature to suggest task priority
- Terraform scripts to deploy the infrastructure

## Submission Instructions
Please submit your completed project as a zip file containing all the source code, starter files, and any additional files you created. Ensure that your code runs without errors and all features are functional.