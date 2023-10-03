# Description
This component is used to display relevant information about the current status of a plant. This component interacts closely with the PlantMouseHoverComponent. When the player hovers their mouse over a plant the plant information is displayed, when the player does not have their mouse over a plant, the active missions are displayed. 

# Variables
- `private Window window`: window used to display the information.
- `private Label label`: the label for the plant information.
- `private boolean madeFirstContact`: True if the player has made first contact with the questgiver.
- `private MissionManager missionManager`: The mission manager to get the active missions from.
- `private boolean isOpen`: True if the UI is open or closed.

# Methods
- `public void create()`: Set up the event listeners and initialise the window and labels. Also get the mission manager.
- `private void makeFirstContact()`: Sets madeFirstContact to true.
- `private void toggleOpen(boolean isOpen)`: Sets the window visible or not based on the isOpen bool.
- `private void createWindow(String windowName)`: Create the window used to display the plant information.
- `public void showPlantInfo(String plantName, String plantInfo)`: Display the string of plant information to the window.
- `public void clearInfo()`: Clears the window of plant information and displays mission information.
- `private void makeFirstContactWindow()`: Show a message that is displayed in the window until the player makes first contact with the questgiver.

# UML
The PlantInfoDisplayComponent is dependent on the PlantMouseHoverComponent and the PlantInfoService to determine what information to display, and when to display it.

![image](https://github.com/UQcsse3200/2023-studio-1/blob/3fa68928973e9eca6991772ecb8bf5bfa6131ea6/assets/wiki/plants_uml/PlantInfoDisplay_UML.png)
