TO EDIT...

# Project Processes and Tools

The following is a discussion of the processes and software development tools used by our project group. These are some of the topics that stood out to me during my time in project.

## Iterative design

Game design decisions with our project group loosely imitated an [iterative design](https://en.wikipedia.org/wiki/Iterative_design) approach. We never made a decision to work in this manner, this is just how events unfolded. We did not start the project with a clear image of the game we were hoping to build, we brainstormed as was necessary and fleshed out ideas as they were implemented. Once a component was in the game its status was always up for debate. 

<img align="right" width="55%" src="https://drive.google.com/uc?export=view&id=0B9MQaq0nXQvCOTZKNlhvbVdRd2M">

An example of this is the Turn System I designed for the game. The turn based nature of the game was present from early in development; however, the system was refined over time in response to feedback. We were lucky enough to get some visiting high school students to play the game (a one off user testing experience). Their feedback suggested it was not clear when it was the player's turn. To help with this, I made the fading, turn start notification as well as the scrolling turn order UI.

I liked the iterative design approach because thethought of having to plan meticulously every aspect before beginning work is intimidating. It feels flexible which is particularly helpful when learning the ropes, because its hard to plan things around a feature if you don't know how difficult it will be to implement (see my remarks on [mesh shattering](https://github.com/Clarksj4/RPGCampaign/wiki/Project-Processes-and-Tools#why-mesh-shattering-is-not-in-the-game)).

---

## Development Tools

<img src="https://assets-cdn.github.com/images/modules/logos_page/GitHub-Mark.png" width="20%">
<img src="https://support.toggl.com/wp-content/uploads/2015/06/toggl-icon-20121.png" width="20%">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/7a/Trello-logo-blue.svg/800px-Trello-logo-blue.svg.png" width="50%">

During the course of Project one and two I learned the use of various systems designed to help with the process of making a large program in a team environment. The three systems I'm refering to are: Trello, Toggl, and GitHub. Unfortunately, I chose to work alone during project one which in my opinion reduced the worth of these systems.

<img width="60%" align="left" src="https://drive.google.com/uc?export=view&id=0B9MQaq0nXQvCVUNqb2Y4blVvRGs">

I stopped using [Trello](https://trello.com/b/ItMavBjg/3d-games) and Toggl after a fair stint because their use didn't feel constructive; I wasn't communicating anything to anyone, and their maintenance took time away from the work I wanted to be doing. Another factor is that I wasn't perfect at remembering to maintain these systems, I would _always_ forget to start toggl until a couple hours of coding had passed. The net effect of this was always feeling guilty for not being stricter with their use, which was having a detrimental effect on my motivation. I feel this would not have been the case if I had had a peer using them concurrently; their use would have been a lot more constructive.

I used Git and GitHub throughout both semesters of project and worked towards following git best practices: small commits, branches for development, an always functional master branch, etc. However, learning git was made harder by not having another human working in the same repositories concurrently. Without a peer / mentor leading by example or critiquing my use of Git (and the other systems mentioned) the learning process was empty of the feedback vital to building confidence in my knowledge of these systems. GitHub usage, in a very blunt sense, boiled down to cloud storage for the code I wrote and the assets used.

I don't regret having to learn these systems, in fact I really like that I did, because these tools feel like the language of the software engineer's profession; however, I feel I could have learned a lot more with guidance from a mentor or collaboration from a peer.

---

## Why mesh shattering is not in the game...

<img align="left" width="40%" src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/54/Euclidean_Voronoi_diagram.svg/220px-Euclidean_Voronoi_diagram.svg.png">

For my time in project one I worked on a system which breaks meshes based on Voronoi tessellations. This was intended to be part of an much larger inventory simulator game; however, I never finished writting the system. The reason for this, is it is an incredibly complex task, which for the most part is OK; the complexity just increases the time and concentration required to complete the task. The issue is that it's only a single game mechanic, and I wanted to be making an entire game. During first semester, work on this system was a time thieving vortex, and 'shattered' every time based milestone I set. To continue working on it risked it doing the same to my time during semester two as well, when I really wanted to be making an entire game, not one piece of it. Work on shattering meshes is likely to continue for me, but in my own time, where it isn't able to 'steal' time meant for other endeavors.

The lesson learned from this endeavour is one of scale and time management. Prior to project, all time-constrained work was assignments, and these were ~two weeks in length. The shift to a year long project is an immense one, and more preparation for managing time and the scope of tasks would have been appreciated. I was able to learn a deal of this myself, but it came at the expense of self esteem from failing to meet the unrealistic milestones that I set. I originally budgeted two weeks to complete the mesh shattering system, when I was still working on it at the end of the semester I felt pretty crushed.

[<img width="100%" align="left" src="https://thumbs.gfycat.com/ElegantBlackJoey-size_restricted.gif">](https://gfycat.com/ElegantBlackJoey)
