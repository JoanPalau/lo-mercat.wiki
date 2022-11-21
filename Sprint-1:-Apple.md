# Roles
**Developers**
* Cristian
* Didac
* Joan
* Josep Mª

**Product Owners**
* Didac

**Scrum Master**
* Joan

# Sprint planning
The Sprint planning was held the 11/10/2022.

Some stories where estimated using the app PlantItPocker and sent to ready status. 
<img width="887" alt="image" src="https://user-images.githubusercontent.com/39682578/196493360-3022f8cd-f42b-4008-a60c-706f8f28a6f4.png">

The team agreed to work on the initial infrastructure to do automatic deployments, the different user log ins and sign ups, the landing page and the different user's home page.

<img width="955" alt="Sprint planning board" src="https://user-images.githubusercontent.com/39682578/196492949-f1c64c8f-944b-4bbe-be78-630485741a3c.png">


# Sprint review
Will be held from 18:00-19:00h the 31/10/2022.

# Sprint retrospective
The Sprint retrospective was held the 02/11/2022.

We used the following methodology in order to give our feedback in the retro:

<img width="207" alt="image" src="https://user-images.githubusercontent.com/39682578/199587014-c246f52d-1436-41d9-932c-b4ed27bcd67b.png">

The outcome of the retrospective was:

![image](https://user-images.githubusercontent.com/39682578/203128641-18dd21e3-679a-4234-ad54-81c1211d9878.png)

The key point for each category were:
**Wind in our sails**

The main conclusions extracted from this section are that we chose the correct base technologies and that the base tooling, wiki and handling of the Scrum framework have been excellent which aligns with the feedback received during the sprint review. 

**Beacons in the horizon **

All the team agreed that the goals where to focus in the implementation of key features for the application and deliver the best product increment possible. 

**Anchors holding us back**

The main issue described by all team members was the lack of time to provide the best work possible and the chaos that was held during the initial phases of the project in the git branching system. 

**Barriers ahead of us**

The team here doubled down that one barrier we will be facing is the lack of time. Additionally the team commented on other smaller topics which we needed to focus on, the most important topic mentioned there was the “technical debt” carried from Sprint 1 which proved to be a huge development impediment. 


# Daily meetings

<details>
<summary>

## 10/10/2022 - Confidence: High

</summary>

### Overall feeling
The team effort looks great.

Although no sprint planning has been held yet, we are aiming to do so on 11/10.

User stories are being refined.

Basic app data UML has been completed.

Paper prototypes of the screens are being produced.
### Tasks completed
* Selected a technology to develop the app.
* Joan: Initial project setup with Next.js
* Cristian, Didac and Josep Mº: Getting Started Rect.js
* Josep Mª shared information reagading React.js.
### Issues
* Warning related with plugin integration -> use next-compose-plugins
* No experience using react -> Joan has done a basic  React workshop after the daily meeting
* Joan will not assist the 19/10 as he's on a business travel that day -> Josep Mª will handle the daily meeting
* Cristian will not be in Spain from 26/10 to the 30/10 -> He will recieve the presentation via Whatsapp. All team will come earlier the 31st in order to practice the presentation

</details>

<details>
<summary>

## 11/10/2022 - Confidence: High
</summary>

### Overall feeling
The application overview is completed. Visual designs are still pending.

### Tasks completed
None
### Issues
* The team is a bit unfamiliar with the "frontend part". Joan will try to support more the team with his knowladge.
* Cristian's project is still not working. He has been given some instructions in order to start the project using npm.
* Some team members have used yarn insted of npm. Created issue [#84](https://github.com/JoanPalau/lo-mercat/issues/84)

</details>

<details>
<summary>

## 12/10/2022 - Confidence: Medium
</summary>

### Overall feeling
Minor progress with the landing page task.

Some visual designs have been presented to the team, more designs are being drawn.
### Tasks completed
None
### Issues
None

</details>

<details>
<summary>

## 17/10/2022 - Confidence: Medium
</summary>

### Overall feeling
There have been advancements regarding the AdminJS panel for the SuperAdmin and the Initial backend setup.

### Tasks completed
* [#75](https://github.com/JoanPalau/lo-mercat/issues/75)
* [#76](https://github.com/JoanPalau/lo-mercat/issues/76)
* [#78](https://github.com/JoanPalau/lo-mercat/issues/78)

### Issues
* The team is not using the project board. They have been warned about using it.
* Cristian cannot start the project. Didac will help him after the daily meeting.
* Dev branch is not working. New issue created [#81](https://github.com/JoanPalau/lo-mercat/issues/81)
* Dev branch is not the default branch. Joan will update the github repository setup.
* Didac experienced an issue regarding the CSS files. Created bug issue [#79](https://github.com/JoanPalau/lo-mercat/issues/79)

</details>

<details>
<summary>

## 18/10/2022- Confidence: Medium
</summary>

### Overall feeling
The project infrastructure is looking great.

We need to develop more visual designs and get more people to start implementing the actual application.

### Tasks completed
* [#69](https://github.com/JoanPalau/lo-mercat/issues/69)
* [#81](https://github.com/JoanPalau/lo-mercat/issues/81)
* [#79](https://github.com/JoanPalau/lo-mercat/issues/79)
* [#84](https://github.com/JoanPalau/lo-mercat/issues/84)
### Issues
* Cristian has not been able to start the project yet
* The Admin.js panel has been developed in a wrong folder structure. Joan will create a new bug to address that during the sprint.

</details>


<details>
<summary>

## 19/10/2022 - Confidence: Medium
</summary>

### Overall feeling
The project infrastructure is now ready for development!

We can now start working on oauth and the frontend work as well as start implementing the application.

### Tasks completed
* [#75](https://github.com/JoanPalau/lo-mercat/issues/75)
* [#76](https://github.com/JoanPalau/lo-mercat/issues/76)
* [#86](https://github.com/JoanPalau/lo-mercat/issues/86)
* [#87](https://github.com/JoanPalau/lo-mercat/issues/87)
### Issues
* Didac has been working on OAuth and has had problems with TypeScript
* Josep Maria has had a docker sprint and is drowning in docker knowledge
* Joan is in Madrid today, Josep Maria has taken over
* Cristian has been working on the frontend

</details>

<details>
<summary>

## 24/10/2022 - Confidence: Low
</summary>

### Overall feeling
Unless we finish the next-auth part, we won't be able to show anything SIGNIFICAT related to the app during the Sprint review, as the other parts are more back-end related and not of KEY interest to potential clients.

### Tasks completed
* [#X]()

### Issues
* Cristian has been working in tasks not included into the Sprint - No further action for now, we won't modify the Sprint scope
* next-auth still not working- Josep Maria and Joan will try to help Didac once they finish their tasks

</details>

<details>
<summary>

## 25/10/2022 - Confidence: Medium
</summary>

### Overall feeling
The next-auth plugin is now working, and we will be able to demonstrate user sing-in based on roles. This is great but, not optimal. The task has delayed further progress in other sections.

### Tasks completed
* [#X]()
* [#X]()

### Issues
* Merging the backend "feature" branch - Josep maria and Didac are working on it

</details>

<details>
<summary>

## 26/10/2022 - Confidence: Medium
</summary>

### Overall feeling
This was the last daily of the Sprint and although I don't feel we manage to acomplish all the goals we had set, we managed to successfully configure and finish the first user stories, therefore delivering value in the same Sprint we had to architect all the project.

### Tasks completed
* [#63](https://github.com/JoanPalau/lo-mercat/issues/63)

### Issues
* Cristian is away as he stated before.
* The team has "virtualy" stopped the sprint coding development as some tasks related with management needed to be fullfilled.

### To de done
* Joan will finish the project wiki documentation
* Joan will do some preparations for the next Scrum Master
* Josep Maria will prepare the costs
* Joan will do an estimation of the costs of running the infrastructure on GCP
* Joan will distribute the presentation to be done during the Sprint Review
* A rehersal will be done the 31/10/2022 arround 16:30-17:00h

</details>

