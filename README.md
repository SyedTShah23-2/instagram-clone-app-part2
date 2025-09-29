# ios102-lab3-spring25

Submitted by: **Syed Shah**

**Instaparse** is an instagram clone with the built in functionality of bluring posts if the current user has not posted in the past 24 hours.
Time spent: **3** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] User can launch camera to take photo instead of photo library
- [x] Users without iPhones to demo this feature can manually add unique photos to their simulator's Photos app
- [x] Users are not able to see other users’ photos until they upload their own.
- [x] Users are not able to see other photos until they post their own (within 24 hours)
- [x] Fetch the 10 most recent photos within the last 24 hours from the server.
- [x] Students have an option to implement a blur view in the project.
- [x] Of those returned in the response, only show the post if the createdAt property is within 24 hours of the logged in user’s last post. Else, just hide it.
- [x] For storing when the user last made a post, create a lastPostedDate property in the User object that gets updated whenever the user uploads a photo
 

## Video Walkthrough

<div>
    <a href="https://www.loom.com/share/3be76fff6f01496fa06b2baa1226e4d9">
    </a>
    <a href="https://www.loom.com/share/3be76fff6f01496fa06b2baa1226e4d9">
      <img style="max-width:300px;" src="https://cdn.loom.com/sessions/thumbnails/3be76fff6f01496fa06b2baa1226e4d9-6b24ef580e993c84-full-play.gif">
    </a>
  </div>



## License

    Copyright [2025] [Syed Shah]

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
