# Project 1 - *Scavenger Hunt*

Submitted by: **Alfredo Lima**

- **Panther ID:** 5867669
- **Section:** COP4655
- **Semester:** Spring
- **Email:** alfredn.lima210@gmail.com

**Scavenger Hunt** is an app that allows users to complete tasks by attaching photos. After a photo is attached, the app displays the location of the photo on a map using MapKit. Users can track their progress through a task list that visually indicates which tasks have been completed.

Time spent: **8** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] App displays list of hard-coded tasks
- [x] When a task is tapped it navigates the user to a task detail view
- [x] When user adds photo to complete the tasks, it marks the task as complete
- [x] When adding photo of task, the location is added
- [x] User returns to home page (list of tasks) and the status of your task is updated to complete
 
The following **optional** features are implemented:

- [ ] User can launch camera to snap a picture	

The following **additional** features are implemented:

- [x] Custom map annotation view with image thumbnail and pointer
- [x] Photo library access authorization with Settings redirect

## Video Walkthrough

Here is a reminder on how to embed Loom videos on GitHub. Feel free to remove this reminder once you upload your README. 

[Guide]](https://www.youtube.com/watch?v=GA92eKlYio4) .

## Notes

Some challenges encountered while building the app:
- Ensuring photo library authorization flow handles all edge cases (denied, restricted, limited access)
- Extracting location metadata from selected photos via PHAsset
- Configuring custom MKAnnotationView with proper offset calculations for the pointer

## License

    Copyright 2026 Alfredo Lima

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.