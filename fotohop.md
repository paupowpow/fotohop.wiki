#### MVP
propagate and receive photo quests and take a photo to append to the photo quest

#### Then
* see the photos other users in the chain have taken
* online app: see all photos (ask user to upload while on wifi)

#### Next steps
* Android layouting tricks
* button -> hook up to camera
* how to spawn quests? 5 onboarding quests that are the same for each user, then everyone can create quests
* wireframes -> Sketch

## Programming 🎉 

### TBD
- X quest shows wrong name, check if exist does not work
- hash the uuid used in quest id
- give 5 onboarding quests
- condition: create quest only accessible after 5 onboarding quests completed
- X create settings fragment
- X switch: enable/disable p2pkit 

what about stopP2pDiscovery() -> solved

Attempt to invoke virtual method﻿DuckyFragmentManager.startQuestDetailFragment(com.funk.paupowpow.ducky.model.data.Quest)' on a null object reference) -> solved

Set switch to true when starting p2pkit? 
NO, BUT: only allow p2pkit to start if the switch is set to true -> check for switch before starting!

- NOT switch: enable/disable p2pkit when in background 
- X create notifications tab
- instead of toasts, create log list in notifications tab
- include hop counter for quest
- handle cached discovery

- connection lost realize: 18:57:18.969 to 19:01:00.067 

### Structure
- Realm for database stuff
- Fragment instead of Activities: 
- RecyclerView instead of normal ListView (maintains limited number of views)
- ViewHolder: holds an item view, belongs to the _QuestOverviewLiestAdapter_ adapter. binds the data to the corresponding view for faster lookup. individual item views will hold strong references to ViewHolder objects.
- adapters in general are a bridge between the view and the data, provide access to data items, make a View for each item
- adapters in particular:
    * QuestOverviewListAdapter extends **RealmRecyclerViewAdapter<Quest>**
    * RealmRecyclerViewAdapter extends **RecyclerView.Adapter**: binds app specific data (quests) to views within RecyclerView (the cells), this is done with a RealmBaseAdapter
    * RealmQuestAdapter extends **RealmModelAdapter<Quest>** 
    * RealmModelAdapter extends **RealmBaseAdapter<T>**: binding UI elements to Realm data
- Singleton pattern

### How to take photos?
- use existing camera app, i.e. access a camera app that's already on the device instead of writing your own; because I am not reinventing the camera, I just use it to get a picture;
- we use an Intent to fire up the external Activity

### Quest Refinements
- quest has field isCompleted
- when photo is taken and added to quest, quest isCompleted is set TRUE
- list of quest: deactivate button for each quest with isCompleted TRUE 

### Simple description
THe user wants to be challenged to explore the world around them.
 
[App] gives you a photo quest and you go out to do what you do best: see the world with your eyes.

After completing a photo quest, the quest will be (can be?) passed on to people who are nearby (and connected).
Each completed photo quest is (can be?) passed on to people who are nearby.

Equally, you (can?) receive new quests whenever someone is nearby (and connected).
You will also receive new photo quest from people who are nearby.

Browse any quest's photo chain to see how other people have handled the quest (what other people did with the quest?).

