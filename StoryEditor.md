[RU](StoryEditor_ru)

# Story editor

> Note:
> This feature is under development.
> Instructions may become deprecated at any time.

> This is issue [#33](https://github.com/javabird25/long-hour-and-a-half/issues/33).

**Story editor** is a feature that allows users to create, edit and play their own stories.

## Story structure

Story is being made from these components:

* Story manifest
* Scenes
* Characters
* Actions
* Variables
* Operations
* Custom wear

### Story manifest

The story manifest contains the basic parameters of the story, such as:

* Story title
* Story description
* Story author
* Time of creation
* Time of last edit
* List of allowed basic wear

### Scene

A scene is the slide of a story.<br>
There are three types of scenes:

* Setup
* Active
* Wetting

Each scenes have these parameters:

* Scene title
* Scene text
* Actions
* Operations
* Watched characters (characters whose stats are shown in this scene)
* Next scene ("none" if scene is the last)

#### Setup scene

Setup scenes are used to begin the story.
Setup scenes don't have the time parameter because they don't increase the bladder fulness.

#### Active scene

Active scenes are the main part of any story.<br>
Active scenes have the Time parameter which automatically offsets characters' parameters (e. g. bladder fulness).

#### Wetting scene

Wetting scenes are automatically triggered if character is wetting.<br>
Wetting scenes have the Assigned Character parameter: if your story has few characters, you can create separate wetting scenes for each of them.

### Characters

Each character has a set of parameters:

* Name
* [Bladder](Bladder)
* Belly water
* Incontinence
* Sphincter power
* Wetting scene

### Actions

Actions are the heart of the story interactivity.<br>
User can create his own action or use one of built-in actions.

### Variables

Variables are the containers of data.<br>
User can manipulate variables with operations and insert them into scene texts.

### Operations

Operations are the statements which have different purposes:

* Manipulating:
   * Variables
   * Scenes' texts
   * Characters' parameters
* Comparing variables and parameters
* Changing next scenes

User can create their own operations.

### Custom wear

User can import custom wear created with [Wear editor](WearEditor) in stories.