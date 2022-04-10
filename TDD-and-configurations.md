First thing, I'm always developing my side-projects with [gitpod](https://www.gitpod.io/), it's like a VSCode in the cloud. My personal laptop is a Chromebook, it has a weak setup, so cloud computing is the way to go.

I've used this [template](https://github.com/nestjs/typescript-starter) as a scaffolding of a NestJS project with typescript. 

I already created a data modeling of everything that is necessary to create a recipe (I choose to skip the User for now):
![image](https://user-images.githubusercontent.com/37179593/162601266-9a78a402-89a2-4f19-bd1a-f18b795f1389.png)

I updated the npm packages, I removed the e2e related files, I created a gitpod file and now I was ready to TDD. I don't have much experience with unit testing, let alone TDD. This project has a lot of things I don't know, but in the end, I'll be more familiar with them.

My first test would be to create a recipe (🥔 gnocchi). It fails, of course. Because I needed to have a recipe that depends on the author and category. I'm trying to follow the Clean Architecture structure, so I created the recipe, category and author model in the `domain/entity`, and the test alike.

After creating the entities and importing them into the test, it finally passed ✅ 