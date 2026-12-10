# Robot Gesture Project

An AI-based robotics project that uses **Action Chunking with
Transformers (ACT)** to predict multiple future robot movements
together. The predicted action sequence can be visualised through a
web-based interface.

## Project Overview

In traditional one-step robot control, the system predicts one movement,
executes it, observes the result, and then predicts the next movement.
This repeated process can make planning a sequence of actions slower and
less convenient.

Our project explores **Action Chunking with Transformers (ACT)**.
Instead of predicting only one action at a time, the model predicts a
short sequence of consecutive actions, called an **action chunk**.

For example, to pick up a cup, the robot may need to:

1.  Approach the cup.
2.  Grasp the cup.
3.  Lift the cup.
4.  Move the cup to the target position.

The model predicts these connected movements as a short sequence.

## How It Works

``` text
Past Observations ─┐
Past Actions ──────┼──> ACT Transformer Model ──> Predicted Action Chunk
Current Observation┘                                  │
                                                      v
                                          Trajectory Visualisation
                                             in Web Interface
```

### 1. Input

The model receives three types of information:

-   **Past observations:** Information recorded from earlier
    observations of the robot and its environment.
-   **Past actions:** Actions that the robot has already performed.
-   **Current observation:** The latest information about the robot's
    present situation.

### 2. Action Chunking with Transformers

The ACT model uses a Transformer architecture. Its self-attention
mechanism helps it consider relationships between different parts of the
input.

Using this context, the model predicts multiple consecutive future
actions together as one action chunk.

### 3. Output

The output is a short sequence of predicted robot movements. These
predicted actions or trajectories can be displayed in the web interface.

## Main Idea

  -----------------------------------------------------------------------
  One-step prediction                 Action chunking
  ----------------------------------- -----------------------------------
  Predicts one action at a time       Predicts a group of actions
                                      together

  Executes and observes repeatedly    Produces a short sequence in one
                                      prediction

  Repeats the prediction process for  Groups connected actions into an
  each next action                    action chunk
  -----------------------------------------------------------------------

## Technologies

The project repository separates the browser interface from the Python
backend.

-   **Python:** Backend and server-side processing.
-   **JavaScript:** Web interface interaction.
-   **HTML:** Structure of the web page.
-   **CSS:** Styling and layout.
-   **Git and GitHub:** Version control and source-code hosting.

The ACT model and its supporting training/evaluation workflow use
Python-based robotics and machine-learning components.

## Repository Structure

``` text
Robot_Gesture_Project/
├── backend/       # Python backend and processing logic
├── frontend/      # Browser-based user interface
├── .gitignore
└── README.md
```

## Project Objective

The objective is to explore a more sequence-oriented way of predicting
robot movements by using Action Chunking with Transformers, and to make
the predicted movements easier to understand through a web interface.

## Future Scope

Possible improvements include:

-   Supporting a wider range of robot tasks and demonstrations.
-   Improving the accuracy and reliability of predicted actions.
-   Adding clearer trajectory and execution visualisations.
-   Extending the interface and integrating with physical robot
    hardware.

## Project Information

-   **Project:** Robot Gesture Project
-   **Area:** Artificial Intelligence and Robotics
-   **Model approach:** Action Chunking with Transformers (ACT)
-   **University:** GLA University, Mathura
-   **Programme:** B.Tech CSE (AI/ML)
-   **Project repository:**
    [Robot_Gesture_Project](https://github.com/upasana-dot/Robot_Gesture_Project)

------------------------------------------------------------------------

*This README gives a high-level overview. Add the exact installation
commands, dataset details, model-training command, and run instructions
from the final project code before publishing them as reproducible setup
steps.*
