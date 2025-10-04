# Lab – Job Dependencies

## Overview
This lab demonstrates how to **control the order of jobs** in a GitHub Actions workflow using the `needs` keyword. Some jobs may depend on others, and this ensures they run **sequentially** rather than in parallel.

---

## Repo
`job-dependencies`

---

## Workflow Concept

- The workflow runs **on every push**.  
- It contains two jobs:  
  1. **First job** – runs independently.  
  2. **Second job** – depends on the first job (`needs: first`) and runs only after the first completes.  

---

## Purpose / Scope

- Learn how to use the `needs` keyword for **job dependencies**.  
- Understand how to **sequence jobs** in a workflow.  
- Helps in building workflows where some steps require results from previous jobs.

---

## Expected Results

- When you push code, GitHub Actions executes jobs **in order**:  
  1. `first` job runs and completes.  
  2. `second` job runs after `first` finishes.  
- Output messages indicate the **sequence of execution**.  

---

## Key Takeaway

Using `needs` allows you to **control workflow execution order**, which is crucial for **complex pipelines** where jobs are interdependent.

